# networking

Small Linux socket programs in C++26. They are examples, not a feed handler.

| Program | What it does |
|---------|--------------|
| `mcast-send` | Sends text to one or more UDP multicast groups (`ip:port`), optionally on a named interface. |
| `mcast-recv` | Joins one or more UDP multicast groups and reports the size of each datagram received. |
| `tcp-echo-server` | TCP echo server, listening on port 42483. |
| `unix-server`, `unix-client` | Server and client over a Unix-domain socket in the abstract namespace. |
| `interfaces` | Lists network interfaces with their flags, address families, addresses and packet counters. |

## Build

Needs GNU Make and a g++ with C++26 support. The build system
([nrmake](https://github.com/btmcg/nrmake)) is vendored in `nrmake/`.

    make -j

The binaries land in `bin/`. Run `mcast-send -h` or `mcast-recv -h` for usage.

## Licence

BSD 2-Clause; see `LICENSE`.
