# Ferra Redis

A minimal Redis (RESP) client for [Ferra](https://github.com/ferra-lang/ferra).

Ferra Redis encodes commands in the RESP protocol, parses replies, and can send a single command over TCP using `std::net`.

## Features

- RESP command encoding from a list of arguments.
- Reply parsing for simple strings, errors, integers, bulk strings, nulls, and flat arrays.
- One-shot `command` helper over `std::net::TcpStream`.
- No external dependencies.

## Install

```sh
ferra add redis
```

The package is published through the [Ferra registry](https://github.com/ferra-lang/registry).

## Quick start

```ferra
fn main() {
    let mut args: Vec<String> = Vec::new();
    args.push(String::from("PING"));
    println!("{}", redis::encode_command(&args)); // *1\r\n$4\r\nPING\r\n

    match redis::parse_reply("+OK\r\n") {
        Ok(r) => println!("{} {}", r.kind.clone(), r.text.clone()), // simple OK
        Err(e) => println!("{}", e),
    }

    match redis::command("127.0.0.1:6379", &args) {
        Ok(r) => println!("{}", r.text),
        Err(e) => println!("{}", e),
    }
}
```

## API overview

| Item | Description |
| --- | --- |
| `encode_command(args: &Vec<String>) -> String` | Encode arguments as a RESP array of bulk strings |
| `parse_reply(s: &str) -> Result<Reply, String>` | Parse one RESP reply |
| `command(addr: &str, args: &Vec<String>) -> Result<Reply, String>` | Connect, send one command, parse one reply |
| `Reply` | Fields `kind`, `text`, `int_val: i64`, `items: Vec<String>` |

`Reply.kind` is one of `"simple"`, `"error"`, `"integer"`, `"bulk"`, `"null"`, or `"array"`. Strings go in `text`, integers in `int_val`, and array elements in `items`. Parse errors are `"empty reply"`, `"truncated array"`, or `"unknown reply type"`.

## Build and test

```sh
ferra build
ferra test
```

Run the example:

```sh
cd examples/demo
ferra run
```

## Current scope

- Not tested against a live Redis server: none was available on the build host. Tests use RESP fixtures (mock replies).
- Nested arrays and pub/sub are not supported; array elements are read as bulk strings.
- One reply per `command` call, from a single read of up to 64 KiB; each call opens a new connection.
- No connection pooling, pipelining, authentication, or TLS.

## License

See [LICENSE](LICENSE).
