# eider-http reference

Every module, compression, https and testing in short. [services.md](services.md) is the design: limits, defaults and security.

## Modules

| Module | What |
|---|---|
| `http` | `Request`, `Response`, headers, `Limits`, query strings, writing messages |
| `http/parse` | the incremental parser (requests and responses) |
| `http/server` | `listen`, `Server.serve(handler, token)`: a task per connection, deadlines, graceful shutdown |
| `http/client` | `connect`, `Conn.request`, `fetch`, `get`, `post` |
| `http/router` | method and path patterns with parameters, 404 and 405 |
| `http/middleware` | `request_id`, `access_log`, `access_log_with` (a `logging` Logger), `errors`, `problems`, `recover`, `body_limit`, `timeout`, `cors`, `bearer`, `basic`, `chain` |
| `http/compress` | `Content-Encoding`: response compression (gzip, deflate, opt-in zstd; `Accept-Encoding` q-values, allow-list, size floor, streamed bodies) and request decoding with hard limits (413 on a bomb, 415, 400) |
| `http/static` | static files from a directory (`static.mount`): media types, ETag, cache rules, index, SPA fallback, path-traversal checks, precompressed `.gz` siblings |
| `http/health` | liveness and readiness endpoints, the drain flag |
| `http/service` | production defaults in one call (probes, `/metrics`, request ids, rate limit, trusted proxies, traps as 500s) and a serve loop that drains on SIGTERM |
| `http/proxy` | the client address behind trusted proxies (`X-Forwarded-For`, `Forwarded`): an allow-list of proxy ranges, nothing trusted by default |
| `http/ratelimit` | rate limiting per client address (GCRA), 429 with `Retry-After`, bounded memory |
| `http/metrics` | counters, an in-flight gauge and a latency histogram (Prometheus text), optionally per route |
| `http/sse` | server-sent events |
| `http/ws` | WebSockets (RFC 6455) with limits, a codec and a client; permessage-deflate and WebSocket over HTTP/2 (RFC 8441) (docs/ws-extensions.md) |
| `http/h2`, `http/hpack`, `http/h2frame` | HTTP/2 (RFC 9113) and HPACK (RFC 7541): server and client over any connected duplex, streaming both ways, trailers, flow control, h2c and ALPN `h2`; for gRPC |
| `http/trace` | W3C traceparent propagation and a span per request (superseded by [eider-tracing](https://github.com/eider-lang/eider-tracing)'s `tracing.httpmw`; kept for compatibility) |
| `http/problem` | `ApiError`, written as RFC 9457 problem+json |
| `http/profiling` | profiler labels per route, `/debug/profile`, `/debug/heap` |
| `http/transport` | the bytes under a connection, plain or TLS (the server, the client and `ws` use only it; it imports no TLS) |
| `http/secure` | https: `server_from_files(...)`, `service.options().with_tls(tls.acceptor())`, `client_system()`, `connect_url("https://...")`, `dial_ws("wss://...")`, client certificates, certificate reload (eider-tls, TLS 1.3) |
| `http/sock` | sending before a deadline, lingering close |
| `http/extract` | Typed extractors: `json`, `query`, `form`, `path` into `@[derive(Deserialize)]` types, `Rejection` to problem+json (400/413/415/422), `respond_json` (docs/extract.md) |
| `http/cookie` | `Cookie`/`Set-Cookie` parsing and building (RFC 6265bis rules, prefixes, no header injection), signed (HMAC) and private (AES-GCM) jars with key rotation |
| `http/cookiejar` | a client cookie store: domain/path matching, expiry, Secure |
| `http/pool` | a high-level client: per-authority connection pool, h2 multiplexing, redirects, cookie jar, base URL, default headers, deadlines, gzip |
| `http/multipart` | `multipart/form-data` parser: streaming parts with limits, 400/413/415 problem+json, filename sanitising, and a body builder (docs/multipart.md) |
| `http/auth` | `Authorization` parsing (Basic, Bearer), verifiers, Basic/Bearer/JWT middleware with RFC 6750 challenges and scopes (docs/auth.md) |
| `http/jwt` | JWS/JWT verification and signing, key sets, JWKS, claim checks (docs/auth.md) |
| `http/csrf` | signed double-submit CSRF tokens, Origin/Sec-Fetch-Site checks, SameSite cookie helper (docs/auth.md) |
| `http/wsext` | permessage-deflate (RFC 7692): the `Sec-WebSocket-Extensions` negotiation and the per-message codec (docs/ws-extensions.md) |
| `http/proxyproto` | HAProxy PROXY protocol v1/v2: parser, writer, trusted-proxy allow-list, `server.Config.proxy_protocol` |
| `http/unixsock` | HTTP over Unix-domain sockets: listen (stale files, mode, abstract), connect/fetch with `Host: localhost`, h2c |
| `http/h3frame` | HTTP/3 frames and varints (RFC 9114, RFC 9000 section 16): an incremental decoder that streams DATA, skips reserved frames and refuses with the RFC's error codes; encoders; SETTINGS (docs/h3.md) |
| `http/qpack` | QPACK (RFC 9204): static and dynamic tables, encoder and decoder streams, blocked streams, limits; checked against libnghttp3 (docs/h3.md) |
| `http/h3` | HTTP/3 over any streams, sans-IO: control stream, SETTINGS, requests, responses, trailers, GOAWAY, errors; no QUIC transport yet (docs/h3.md) |
| `http/limit` | concurrency limits (queue or shed, per route or key, adaptive), handler timeout (504), client retry with budget (docs/limit.md) |

## Compression

Compression is [eider-compression](https://github.com/eider-lang/eider-compression) (a git
dependency, granted `io` and `clock` in this package's eider.toml). `compress.responses(compress.options(), h)`
compresses allow-listed responses (text, JSON, XML, JavaScript, SVG; at least 1 KiB) when the client
accepts gzip or deflate, `compress.requests(compression.limit_output(1048576), h)` decodes
`Content-Encoding` request bodies, and the server decodes `Transfer-Encoding: gzip, chunked` itself;
`http/service` has both on by default (docs/services.md "Compression"; read its BREACH note).
`client.Conn.with_decoding(limits)` asks for and decodes compressed responses.

## Grants

`eider add` grants what the whole package uses: `clock`, `fs`, `io`, `net` and `threads`. `eider fetch` asks for all five, whatever modules you import.
A program grants http what the modules it loads use (the compiler checks it: E0204).

## https

```eider,ignore
import http.secure
import http.service

let tls = secure.server_from_files(String.from("chain.pem"), String.from("key.pem")).unwrap()
let stats = service.run(net.ipv4(0, 0, 0, 0, 8443), r, service.options().with_tls(tls.acceptor())).unwrap()
```

TLS 1.3 only, ALPN `http/1.1`, optional client certificates, a deadline and a bound on handshakes, certificate reload without a restart;
the client verifies against the system CA bundle (`secure.client_system()`) or explicit roots, with host name checks and SNI
(docs/services.md "TLS"). **Capabilities**: a program that never imports `http.secure` loads no TLS or crypto code and needs no grant for
them, and none beyond what http needed before; `http.secure` itself uses `net, io, clock, fs`, which http's grant already covers
(`fs` for `http/service`). The package depends on eider-tls and on the toolchain's `crypto`
(`[deps.crypto] toolchain = true`), so even a plain-HTTP program fetches eider-tls and needs Eider 0.7.6 or later (eider-pkg
resolves per package, eider-lang#60); it links the crypto backend only when it imports `http.secure`.

## Testing handlers

`http/testing` calls a handler (a router, or a router in middleware) in-process, with no port:

```eider,ignore
import http.router
import http.testing

test "user by id" {
    let c = testing.client(router.handler(app()))
    let r = c.get("/users/42")
    assert(testing.is(r, 200, "application/json"))
}
```
