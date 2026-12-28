# eider-http

**An HTTP server, client and router for [Eider](https://github.com/eider-lang/eider-lang), with the parts a web service needs around them.**

[Reference](docs/reference.md) · [Design, limits and security](docs/services.md) · [Extractors](docs/extract.md) · [Client](docs/pool.md) · [Changelog](CHANGELOG.md)

> [!WARNING]
> **Alpha.** The API changes with Eider's minor versions. Nothing here has had an outside security audit, and that includes
> [eider-tls](https://github.com/eider-lang/eider-tls), which https uses. HTTP/3 has no QUIC transport yet, so it can't be used over a network.

- **Bad input is refused, not guessed at.** The parser answers conflicting lengths, stray line breaks and other request-smuggling tricks
  with 400 and closes the connection.
- **Every wait has a deadline and every body has a limit.** A slow or greedy client can't hold the server for long, and shutting down lets
  running requests finish.
- **Typed requests.** Read a JSON body, a query, a form or a path into your own type. What doesn't fit becomes a problem+json answer that
  names the field.
- **Service defaults in one call.** `service.run` adds health checks, metrics, access logs, request ids, compression and rate limiting, and
  drains on SIGTERM.
- **Tests without a port.** Call your router in the test process and check the answer.
- **HTTP/2, WebSockets and https** are here too, for the server and the client.

## Get started

```sh
eider new hello && cd hello
eider add http --git https://github.com/eider-lang/eider-http.git --version 0.11.1
```

It grants http what the package uses: `clock`, `fs`, `io`, `net` and `threads`. Then `import http` and the modules you need, such as
`import http.router`.

## Examples

### A service and its tests

```rust
import std.net
import http
import http.extract
import http.router
import http.service
import http.testing

@[derive(Serialize, Deserialize)]
type Todo = { @[check(min_len = 1, max_len = 80)] title: String, done: bool }

fn app() -> router.Router uses io, clock {
    let mut r = router.new()
    r.get("/users/:id", |q: http.Request| -> http.Response {
        http.respond(200, "text/plain", q.param("id").unwrap())
    })
    r.post("/todos", |q: http.Request| -> http.Response {
        match extract.json[Todo](q) {
            Ok(t) => extract.respond_json(201, t)
            Err(e) => e.response()    // 400, 413, 415 or 422 as problem+json
        }
    })
    r
}

fn main() uses io, net, clock, threads, fs {
    let stats = service.run(net.ipv4(127, 0, 0, 1, 8080), app(), service.options()).unwrap()
}

test "a user" {
    let c = testing.client(router.handler(app()))
    assert testing.is(c.get("/users/42"), 200, "text/plain")
}

test "a todo needs a title" {
    let c = testing.client(router.handler(app())).with_header("Content-Type", "application/json")
    let r = c.send("POST", "/todos", List[], r#"{"title": "", "done": false}"#.bytes())
    assert r.status == 422
}
```

`eider test` runs the tests and `eider run main.ei` starts the service:

```text
$ curl localhost:8080/todos -H 'Content-Type: application/json' -d '{"title": "", "done": false}'
{"type":"about:blank","title":"Unprocessable Content","status":422,"detail":"the request is not valid","errors":[{"in":"body","pointer":"#/title","detail":"must not be empty"}]}
```

### A request over https

```rust
import http
import http.pool

fn main() uses net, io, clock, threads, fs {
    let web = pool.system().unwrap()    // https is checked against the system's CA certificates
    match web.get("https://example.org/".bytes()) {
        Ok(r) => print("{r.status}, {r.body.len()} bytes")
        Err(e) => print("failed: {e}")
    }
}
```

The client keeps connections open, follows redirects and decodes compressed answers ([docs/pool.md](docs/pool.md)).

## What is in the box

| For | Modules |
|---|---|
| Serving | `http.server`, `http.router`, `http.service`, `http.health`, `http.static`, `http.testing` |
| Reading requests | [`http.extract`](docs/extract.md), [`http.multipart`](docs/multipart.md), [`http.cookie`](docs/cookie.md), `http.problem` |
| Around handlers | `http.middleware`, `http.compress`, `http.ratelimit`, [`http.limit`](docs/limit.md), `http.metrics`, `http.proxy`, `http.proxyproto` |
| Security | [`http.auth`, `http.jwt`, `http.csrf`](docs/auth.md), `http.secure` (https) |
| Calling services | [`http.pool`](docs/pool.md), `http.client`, `http.cookiejar`, `http.unixsock` |
| Streams and protocols | `http.sse`, [`http.ws`](docs/ws-extensions.md), `http.h2`, [`http.h3`](docs/h3.md) (no transport yet) |

[docs/reference.md](docs/reference.md) lists every module. [eider-openapi](https://github.com/eider-lang/eider-openapi) (REST services with
OpenAPI) and [eider-rpc](https://github.com/eider-lang/eider-rpc) (JSON-RPC and gRPC) build on this package.

## Limits

- https is TLS 1.3 only, with no session resumption, no OCSP or CRL checks and no certificate transparency
  ([TLS notes](docs/services.md#security-notes)).
- A handler that blocks forever holds a worker forever: a timeout bounds the answer, not the handler. A stack overflow in a handler ends the
  process; other traps become a 500.
- Compressing an answer that holds both a secret and text from the request can leak the secret (BREACH), and `http.service` compresses by
  default. Exempt such answers.
- Every program that uses this package also fetches eider-tls, even for plain HTTP.

The full lists are [Security posture](docs/services.md#security-posture) and [Needs](docs/services.md#needs-gaps-found-while-building-this).

## Development

```sh
sh scripts/build.sh    # fetch the dependencies, check every module
sh scripts/test.sh     # build, then run the tests
```

Toolchains, offline builds and versions: [docs/development.md](docs/development.md).

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
