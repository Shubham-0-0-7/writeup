---
sidebar_position: 2
title: "HTTP Header Bomb & Backpressure"
authors: [shubham]
---

# How I DoS'd My Own Server With `cat /dev/zero`

Part 2 of building an HTTP server on raw TCP in Node.js (no `node:http`). [Part 1](./http-framer-desync) framed requests by splitting on `\r\n\r\n`. This one is the request that never sends `\r\n\r\n`. One terminal command took my server from idle to 90%+ CPU, and the obvious fix did nothing. Then I learned what `socket.end()` sends on the wire. At the end: how to catch all of this on a server you don't own, with `curl`.

---

## 1. The request that never ends

My framer assumed a request eventually sends `\r\n\r\n`. Watch what happens when one doesn't.

```bash
cat /dev/zero | nc 127.0.0.1 3000
```

`/dev/zero` is infinite null bytes. No `\r\n\r\n` is coming. My server:

```ts
socket.on("data", (chunk: Buffer) => {
    buf = Buffer.concat([buf, chunk]);   // grow the buffer
    let idx = buf.indexOf('\r\n\r\n');   // scan the WHOLE buffer
    while (idx !== -1) { /* ...never runs... */ }
});
```

`htop` in another terminal: `node` went from under 1% to over 90% and stayed. Fans spun up. Nobody sent a valid request. One pipe did it.

---

## 2. Why it hurts so much

Two problems stack.

**The buffer grows forever.** Every chunk gets appended, nothing removed, because the `while` only trims after it finds `\r\n\r\n`, which never comes. Memory climbs with no ceiling. Long enough and V8's heap dies.

**Work per chunk grows every time.** The two expensive lines:

- `Buffer.concat([buf, chunk])` copies the whole buffer. 10MB buffer, 10MB copy per chunk.
- `buf.indexOf('\r\n\r\n')` rescans from the start. 10MB buffer, 10MB scan per chunk.

A buffer growing to size N costs N + 2N + 3N + ... = N squared. **Quadratic.** Double their input, quadruple your CPU. Tiny input, huge work: that is an algorithmic complexity attack.

Node runs your JS on one thread. While it copies and scans garbage, nobody else gets served. One attacker, one connection, everyone frozen. That is the **header bomb**.

---

## 3. The fix that didn't work

Cap the header size. Too big and still no `\r\n\r\n`, give up.

```ts
const MAX_HEADER_SIZE = 2048;   // real servers use ~8KB (nginx) to ~16KB (Node default)

socket.on("data", (chunk: Buffer) => {
    buf = Buffer.concat([buf, chunk]);
    let idx = buf.indexOf('\r\n\r\n');
    while (idx !== -1) {
        console.log("headers complete\n", buf.subarray(0, idx + 4).toString());
        buf = buf.subarray(idx + 4);
        idx = buf.indexOf('\r\n\r\n');
    }
    if (buf.length > MAX_HEADER_SIZE) {
        socket.end(
            "HTTP/1.1 431 Request Header Fields Too Large\r\n" +
            "Connection: close\r\n" +
            "Content-Length: 0\r\n" +
            "\r\n"
        );
    }
});
```

The check sits after the `while` loop and tests `buf.length`, so it measures only the unfinished request, not pipelined requests already handled and trimmed. That part is correct.

`socket.end()` over `socket.destroy()` on purpose. `end()` writes the 431, then closes. `destroy()` rips the socket away and the client sees nothing. I wanted the client to get the 431.

Ran `cat /dev/zero | nc` again. `nc` printed the 431. CPU still climbing. The reject worked and the DoS continued.

---

## 4. What `socket.end()` actually does on the wire

`socket.end()` is not "close the connection." It sends a **TCP FIN**, and a FIN closes **one direction**.

TCP is full duplex: two one-way pipes. `end()` sends FIN on the me-to-client pipe, meaning "I am done sending." It says nothing about client-to-me. This is a **half-close**. Write side shut, read side wide open.

So `cat /dev/zero` keeps blasting down the client-to-me pipe, which was never closed. The kernel keeps accepting those bytes into my receive buffer. With a `data` listener attached, Node does this per chunk:

1. kernel sees the socket is readable
2. libuv wakes the event loop
3. `read()` copies bytes from kernel to a V8 Buffer
4. `'data'` fires
5. my callback runs

The callback can `return` instantly. Doesn't matter. Steps 1 to 4 already ran, thousands of times a second, because `/dev/zero` is a firehose. I stopped *processing* him, never stopped *reading* him. Still paying to haul his garbage in just to drop it.

One line: **rejecting at the app layer does nothing if you keep draining at the socket layer.**

---

## 5. The fix that worked: `pause()`

To stop the cost, stop pulling bytes. `socket.pause()`:

```ts
if (buf.length > MAX_HEADER_SIZE) {
    socket.pause();   // stop reading: stop pulling from the OS receive buffer
    socket.end(
        "HTTP/1.1 431 Request Header Fields Too Large\r\n" +
        "Connection: close\r\n" +
        "Content-Length: 0\r\n" +
        "\r\n"
    );
    return;
}
```

`pause()` stops reading. `'data'` stops firing. Chain reaction:

- Node stops calling `read()`, so the kernel receive buffer fills.
- Full buffer, so TCP advertises a **window size of zero**.
- Zero window is TCP for "shut up, I'm full." The sender's OS stops sending.

`pause()` reaches across the network and throttles the attacker, using TCP's own **backpressure**. And `pause()` only gates the read side, so the 431 still goes out first. Graceful reject, firehose choked.

Ran it again. `nc` printed the 431. CPU climbed once as the buffer filled, then went flat.

```
HTTP/1.1 431 Request Header Fields Too Large
Connection: close
Content-Length: 0
```

---

## 6. The gap I left open on purpose

`pause()` killed the CPU DoS. It also created a quieter problem, which is Part 3's topic.

A paused socket stops reading data. It also stops noticing the **client leaving**: the client's FIN arrives as a read event, the read side is paused, I never see it. I sent my FIN, muted the socket, and now I'm half-closed and deaf. The fd stays allocated.

I traded a CPU DoS for an **fd DoS**. One attacker can't melt my CPU now, but ten thousand half-dead sockets exhaust my file descriptors. I didn't close the connection, I muted it.

The real fix is a per-connection deadline that `destroy()`s the socket after a few seconds of no progress. That is the defense against **Slowloris**: one byte every 20 seconds, holding connections open. Part 3.

---

## 7. Finding this on a server you don't own

Everything above is me reading my own source. Real bug bounty: the server is a black box. A hostname, no source, no access. The skill is sending crafted input and reading how the server flinches. Here are the probes for the weaknesses above, with `curl`, safely, one request at a time.

**Probe 1: header limit, and its size?**

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://target.com \
  -H "X-Pad: $(python3 -c 'print("A"*100000)')"
```

A `431`/`400` means a limit. Bisect the size until the code flips: you've recovered their `MAX_HEADER_SIZE`. That number fingerprints the stack: Node ~16KB, nginx ~8KB, Apache 8190 bytes.

**Probe 2: graceful or forced reject?**

```bash
curl -s -o /dev/null -w "code=%{http_code} err=%{errormsg} exit=%{exitcode}\n" https://target.com \
  -H "X-Pad: $(python3 -c 'print("A"*100000)')"
```

Read against a normal baseline (`200`):

- Baseline `200`, oversized `431`: reads then replies politely. The `socket.end()` path.
- Baseline `200`, oversized `code=000 err=Failed sending data to the peer exit=55`: `000` means curl got no status; exit `55` (`CURLE_SEND_ERROR`) means it failed while uploading. The server reset the connection mid-send, before I finished the header. Aggressive `destroy()` reject, enforced early. A server that buffered first would let me finish, then answer `431`.

**Probe 3: smell the quadratic parser, no DoS.**

Three honest requests and a stopwatch. Header blocks of N, 2N, 4N, time each:

```bash
for n in 1000 2000 4000 8000; do
  curl -s -o /dev/null -w "$n -> %{time_total}s\n" https://target.com \
    -H "X-Pad: $(python3 -c "print('A'*$n)")"
done
```

Time grows with size: linear, healthy. `4000` takes ~16x `1000` instead of 4x: time grows with the square of the input, their parser does the `concat`-and-rescan mistake from Section 2. Algorithmic DoS primitive proven with three small requests, nobody taken down.

**One rule, in bold:** flooding and denial of service is out of scope in almost every bug bounty program, and illegal without authorization. Detect the primitive (missing limit, early RST, superlinear timing) with minimal single-request probes and report the weakness. Prove the lock is pickable. Don't rob the house.

---

## Takeaways

- A request with no `\r\n\r\n` grows your buffer forever. Cap the header size or die.
- `Buffer.concat` + `indexOf` per chunk is quadratic. Growing input, squared CPU. Header bomb.
- `socket.end()` sends a FIN, a **half-close**. It shuts your write side only. Read side stays open, the attacker keeps feeding it.
- Rejecting at the app layer is theatre if you keep reading at the socket layer. `socket.pause()` stops pulling bytes and lets TCP backpressure throttle the sender.
- `pause()` has a cost: a paused socket goes deaf to the client leaving, so the fd lingers. CPU DoS becomes fd DoS. A deadline fixes it (Part 3).
- **Hunting tip:** on a target you don't own, recover the header limit, the reject strategy (graceful 431 vs mid-send RST), and even a quadratic parser, from a handful of `curl` requests. Watch the status code, the curl exit code, and how response time scales with input.

**Still open:** the attacker who stays under the limit and trickles bytes slowly, forever, holding the connection open. Slowloris. Part 3.
