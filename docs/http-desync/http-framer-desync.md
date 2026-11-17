---
sidebar_position: 1
title: "HTTP Framer Desync"
authors: [shubham]
---

# Building an HTTP Framer on Raw TCP — and How I Caused a Desync

I'm building an HTTP server from scratch on raw TCP in Node.js (no `node:http`), to learn backend internals and the bugs attackers find in them. This post covers the first piece: finding where one request ends and the next begins. Along the way I wrote a desync bug myself, and it turned out to be the same core idea behind HTTP request smuggling.

---

## 1. TCP has no messages

TCP is a pipe of bytes, not a mailbox of messages. When a client sends one HTTP request, the server can receive it in any number of pieces.

My first server just logged each `data` event:

```ts
socket.on("data", (chunk) => {
    console.log("got", chunk.length, "bytes");
});
```

Then I sent one request in two parts:

```bash
(printf 'GET / HT'; sleep 1; printf 'TP/1.1\r\n\r\n') | nc 127.0.0.1 3000
```

```
got 8 bytes
got 10 bytes
```

One request, two events, split in the middle of the word `HTTP`. So **one `data` event ≠ one request**. The server has to collect bytes itself and decide where a request ends.

---

## 2. Where does a request end?

The header block ends with a blank line: **`\r\n\r\n`**. (Every header line ends with `\r\n`; the *double* one marks the end.)

So the plan:

1. Keep a buffer **per connection**.
2. Append every chunk to it.
3. Search the **whole buffer** (not the chunk) for `\r\n\r\n`.

Searching the whole buffer matters. If the marker gets split across chunks (`...\r\n\r` then `\n`), neither chunk contains it, and a chunk-only search would wait forever on a valid request.

My first working version:

```ts
let buf = Buffer.alloc(0);

socket.on("data", (chunk: Buffer) => {
    buf = Buffer.concat([buf, chunk]);
    let idx = buf.indexOf('\r\n\r\n');
    if (idx !== -1) {
        console.log("headers complete\n", buf.toString());
    }
});
```

Split requests worked. Then I sent **two** requests on the same connection.

---

## 3. The desync

```bash
(printf 'GET /one HTTP/1.1\r\nHost: x\r\n\r\n'; sleep 1; \
 printf 'GET /two HTTP/1.1\r\nHost: x\r\n\r\n') | nc 127.0.0.1 3000
```

Output:

```
headers complete
 GET /one HTTP/1.1
Host: x

headers complete
 GET /one HTTP/1.1      <-- /one again?!
Host: x

GET /two HTTP/1.1
Host: x
```

`/one` appeared twice. Tracing the buffer explains it:

```
chunk 1:  buf = "GET /one ...\r\n\r\n"
          indexOf finds the marker → handle request ✓

chunk 2:  buf = "GET /one ...\r\n\r\n" + "GET /two ...\r\n\r\n"
                 ^ still here — never removed
          indexOf finds the FIRST marker → /one's, again
```

I handled `/one` but never **removed** it. So when chunk 2 arrived, the server believed the next request started at byte 0 — which was still `GET /one`.

**That is a desync:** the server's idea of where a request starts no longer matches where it really starts.

![Buggy vs fixed buffer handling](/img/desync-buffer.svg)

There was a second desync hiding in the `if`. If both requests arrive in **one** chunk, the `if` runs once, handles `/one`, and stops. `/two` sits in the buffer until some unrelated data shows up. If the server sent one response per request, responses would now be paired with the wrong requests (**response queue poisoning** — one user can receive another user's response).

---

## 4. The fix

Two changes:

- **Trim:** after handling a request, cut the buffer at `idx + 4` (the marker is 4 bytes). Keep only unhandled bytes.
- **Loop:** use `while` instead of `if`, so every complete request already in the buffer gets handled.

```ts
let buf = Buffer.alloc(0);

socket.on("data", (chunk: Buffer) => {
    buf = Buffer.concat([buf, chunk]);
    let idx = buf.indexOf('\r\n\r\n');
    while (idx !== -1) {
        console.log("headers complete\n", buf.subarray(0, idx + 4).toString());
        buf = buf.subarray(idx + 4);      // drop the handled request
        idx = buf.indexOf('\r\n\r\n');    // search again, or loop forever
    }
});
```

The last line matters: without re-searching, `idx` never changes and the loop spins at 100% CPU — a DoS on attacker input.

Both cases now work — two chunks, and both requests in a single chunk:

```bash
printf 'GET /one HTTP/1.1\r\nHost: x\r\n\r\nGET /two HTTP/1.1\r\nHost: x\r\n\r\n' | nc 127.0.0.1 3000
```

```
headers complete
 GET /one HTTP/1.1
Host: x

headers complete
 GET /two HTTP/1.1
Host: x
```

---

## 5. Why this works: HTTP/1.1 has no message boundaries

Every HTTP/1.1 request on a keep-alive connection is just bytes glued together. Nothing marks where one ends. The receiver works it out from the **headers**:

| Signal | Meaning |
|---|---|
| `Content-Length: N` | body is exactly N bytes |
| `Transfer-Encoding: chunked` | body is chunks, ends at `0\r\n\r\n` |
| neither | no body, request ends at `\r\n\r\n` |

The RFC says if both `Content-Length` and `Transfer-Encoding` are present, chunked wins. Not every server follows that. And a proxy and a backend are usually **different software** written by different people.

Smuggling needs three things:

1. **Two parsers** in a row (proxy, then backend) sharing one TCP connection.
2. **A disagreement** on where one request ends. Duplicate headers, `Transfer-Encoding: xchunked`, whitespace tricks, anything one side tolerates and the other rejects.
3. **A shared connection**, so leftover bytes from the attacker land in front of a victim's request.

Same idea as my bug. My server kept the wrong offset by accident. An attacker makes two servers keep different offsets on purpose.

![CL.TE smuggling](/img/desync-clte.svg)

The leftover is exactly what `buf.subarray(idx + 4)` holds in my code: bytes waiting to become the next request. Smuggling is an attacker choosing what those bytes are.

**What it gets you:**

- bypass front-end access control (`/admin` blocked at the proxy, reachable via the backend)
- steal other users' requests, cookies included
- response queue poisoning (my second bug, at scale)
- cache poisoning

**Variants** differ only in who uses which header. CL.TE: proxy uses `Content-Length`, backend uses `Transfer-Encoding`. TE.CL: reverse. TE.TE: both support chunked, but one can be tricked into ignoring it with an obfuscated header.

---

## Takeaways

- TCP delivers bytes in arbitrary pieces; the server must frame requests itself.
- Search the **accumulated** buffer, not the current chunk.
- After handling a request, **trim** it — otherwise the next request is read from the wrong offset.
- Use a **loop**, not an `if` — one chunk can contain several requests.
- **Hunting tip:** in someone else's parser, look for a buffer that is appended to but never sliced, or an `if` where a loop belongs. For smuggling, always ask: *do these two servers find the end of a request at the same byte?*

**Still open:** a request that *never* sends `\r\n\r\n` makes the buffer grow forever (header bomb). That's next.
