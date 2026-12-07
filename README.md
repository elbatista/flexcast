# FlexCast

FlexCast is a genuine overlay-based atomic multicast protocol for
geographically distributed systems. Atomic multicast delivers a request to
its destination groups and orders overlapping requests consistently.
Genuineness means that only the sender and destination groups participate in
ordering a request. FlexCast uses a complete directed acyclic graph (C-DAG)
to order the groups and exploit geographic locality.

## Original protocol

The original study asked whether a genuine atomic multicast protocol could
use an overlay to reduce delivery latency. It compared FlexCast with Skeen,
a timestamp-based genuine protocol, and ByzCast, a tree-based protocol, using
gTPC-C, a geo-aware workload inspired by TPC-C.

FlexCast achieved lower 90th-percentile latency at the first destination than
both baselines at the two tested locality rates. Latency distributions crossed
at other percentiles, and later destinations could incur additional
coordination delays while waiting for ordering dependencies.

## Online reconfiguration

This branch (`master`) contains the original prototype from the Middleware
2023 paper. The [`reconfig` branch](https://github.com/elbatista/flexcast/tree/reconfig) extends that protocol
with online overlay reconfiguration. Its coordinator uses observed destination
frequencies and network delays to choose a new group order. In the evaluated
three- and six-group scenarios, reconfiguration increased throughput and
reduced latency for frequently addressed destination sets.

The [reconfiguration README](https://github.com/elbatista/flexcast/blob/reconfig/README.md) describes the
gTPC-C clients, the experimental results, and how to adapt the configurations
and launch scripts to your cluster. The branch also contains the archived
experiment data and plot scripts.

## Build

Build the original Java prototype from the repository root using a JDK and
Apache Ant:

```sh
ant
```

The build uses the dependencies in `lib/` and writes `bin/FlexCast.jar`.
The prototype is intended for research and experimentation.

## Publication

Eliã Batista, Paulo Coelho, Eduardo Alchieri, Fernando Dotti, and Fernando
Pedone. *FlexCast: Genuine Overlay-based Atomic Multicast*. Proceedings of
the 24th International Middleware Conference (Middleware ’23), 2023.
[DOI: 10.1145/3590140.3629122](https://doi.org/10.1145/3590140.3629122).

## License

This project is licensed under the GNU General Public License, version 3.
See [LICENSE](LICENSE) for details.
