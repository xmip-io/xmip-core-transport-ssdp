# xmip-core-transport-ssdp

SSDP transport: the Simple Service Discovery Protocol of Universal Plug and Play (UPnP), the Hypertext Transfer Protocol (HTTP) over the User Datagram Protocol (UDP). One notification or search response is one Stream, its whole text. A Receive Location joins the multicast group and takes what devices announce, `ssdp:alive` and `ssdp:byebye`, or sits at a unicast address and takes the answers to its own searches; a Send Location announces a device or searches for one. A technology of [xmip-core-transport](https://github.com/xmip-io/xmip-core-transport).

## Announcing and searching

A Receive Location's address is the group, `239.255.255.250:1900`, or a unicast address. An address in 224.0.0.0/4 is joined: the socket binds its port on every interface and joins the group. An arrival's origin carries what the headers said, `ssdp://peer?nt=upnp:rootdevice&usn=uuid:…::upnp:rootdevice&nts=ssdp:alive`; for a search response `nt` is its `ST` and `nts` is empty. A Location given `st`, `usn` and `location` announces that device: its Receive Location answers an `M-SEARCH` for that `st`, or for `ssdp:all`, unicast to the searcher, and passes every other search over.

A send goes to `ssdp://host:port` or a bare `host:port`. Bytes that open with `NOTIFY`, `M-SEARCH` or `HTTP/` go as they are; any other bytes are a location, sent as a `NOTIFY` `ssdp:alive` under the `st` and `usn` the Location announces, `upnp:rootdevice` and `uuid:xmip::upnp:rootdevice` where it announces none. A location is text: one that is not UTF-8 is refused, and so is one holding a carriage return, a line feed or a NUL, with nothing sent, as the head's writer refuses any field that would end its line. A message's head is written and read by `net::head` in [xmip-core-library-net](https://github.com/xmip-io/xmip-core-library-net), and a target by `net::Target`.

A Send Location sends from one socket per address family, bound on its first send and kept by the transport and its clones (`transport::sender::Sender`), so an IPv6 target is reached too. A Receive Location keeps the socket its open binds (`Configured::listening`, `transport::kept::Kept`), so an announcement made between two receives waits for the next. It listens over UDP, and says so (`Transport::listens_over`).

## Acknowledgement

Acceptance is at-most-once here. A notification or a search response is a
datagram nobody answers, so its device is never told how the receive cycle
ended, and a crash before the Stream is durable loses it. Each message arrives
whole.

## Security

- **The wire.** In the clear, both ways: UDP datagrams, multicast or unicast.
- **What it presents.** Nothing: the crate declares no frame (`Configured::FRAMES`), and an SSDP Location naming a `secret` is refused as its node starts. An arrival names its peer's address alone.
- **Not spoken yet.** Nothing: SSDP's standard defines no protection of its own (open problem 278).

## The declaration

`src/declaration.rs` declares `st`, `usn`, `location` and `timeout` and the scheme `ssdp`, which `Configured` reads; the crate builds with its `declaration` feature alone, as the capability's guide says: [The declaration](https://github.com/xmip-io/xmip-core-transport/blob/main/doc/adding-a-transport.md#the-declaration). `st`, `usn` and `location` are given together or not at all.

| setting | side | default | what it sets |
| --- | --- | --- | --- |
| `st` | both | optional | the search target this node announces and answers for |
| `usn` | both | optional | the unique service name this node announces |
| `location` | both | optional | the address of the description this node announces |
| `timeout` | receive | optional | the wait for a message; unbounded without it |

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
