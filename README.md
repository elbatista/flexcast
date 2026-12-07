# FlexCast

FlexCast is a genuine atomic multicast protocol for geographically distributed
systems. Atomic multicast delivers a request to its destination groups and
orders overlapping requests consistently. Genuineness means that only the
sender and destination groups participate in ordering a request. FlexCast uses
a complete directed acyclic graph (C-DAG) to order the groups. The lowest-ranked
destination can deliver early, while later destinations may wait for ordering
dependencies and acknowledgments to propagate.

## Research goals and baseline results

The original study, *FlexCast: Genuine Overlay-based Atomic Multicast*
(Middleware 2023, DOI `10.1145/3590140.3629122`), asked whether a genuine
protocol could use an overlay to exploit geographic locality and reduce delivery
latency. We evaluated three protocols with gTPC-C, a geo-aware workload
inspired by TPC-C:

- **FlexCast** orders requests over a C-DAG using the request's destinations.
- **Skeen** is a genuine baseline in which destination groups exchange
  timestamps to order requests.
- **ByzCast** is a tree-based baseline that can route requests through groups
  outside the destination set.

FlexCast had lower 90th-percentile latency at the first destination than both
baselines at the two tested locality rates (90% and 99%). The FlexCast and
ByzCast latency distributions crossed. At 90% locality, for example, FlexCast
had lower first-destination latency at the 80th percentile (49 vs. 119 ms),
while ByzCast had lower latency at the 99th percentile (303 vs. 785 ms).
Later destinations in FlexCast can incur additional coordination costs,
especially for requests spanning several groups.

## Overlay reconfiguration

The journal extension studies how FlexCast can adapt when the groups commonly
addressed together change. A coordinator uses observed destination frequencies
and inter-group delays to select a new group order, then switches the overlay
while preserving request ordering. The extension also formalizes *quiescence*,
the property that a group eventually stops communicating after it ceases to be
a sender or destination.

In the three-group experiment, mean throughput rose from about 530 to 1,800
requests per second across the pre-transition and post-transition measurement
windows (seconds 1–7 and 15–60, respectively). The new overlay also lowered
90th-percentile latency for the destination sets `[0,2]` and `[0,1,2]`.
In the six-group experiment, throughput increased and auxiliary messages
decreased after the switch. Latency gains varied across destination sets,
with an improvement for `[0,2]`, the most frequently addressed pair. These
measurements compare FlexCast before and after an overlay change.

## Repository branches

- [`master`](https://github.com/elbatista/flexcast/tree/master) contains the
  original FlexCast prototype associated with the Middleware 2023 paper.
- [`reconfig`](https://github.com/elbatista/flexcast/tree/reconfig) extends
  the original protocol with online overlay reconfiguration. This branch also
  contains the gTPC-C clients, experiment scripts, configurations, and archived
  data for the follow-up study. The instructions below apply to this branch.

## Build

Use a Java JDK and Apache Ant. The experiments used Java 11. The build reads
the dependencies from `lib/` and writes `bin/FlexCast.jar`.

```sh
ant
```

## Adapt the experiments to your cluster

We ran the overlay reconfiguration experiments on our private cluster. The
configuration files and launch scripts describe that environment. To run the
experiments on another cluster, use the versioned files as templates and
adapt the deployment as follows.

1. **Map servers and clients to hosts.** Choose a scenario under `config/`,
   such as `config/6nodes2/` for the six-group deployment. Copy the scenario
   files into the top-level `config/` directory of a dedicated experiment
   checkout. In `config/servers.conf`, replace the SSH hostnames and server
   IP addresses with those of your cluster. The order of the server entries
   determines the group IDs, starting at zero. In `config/clients.conf`,
   set each client hostname and the hostname of its home warehouse's server.
   Keep the region labels and group IDs consistent with `config/locality.conf`.
2. **Configure WAN emulation.** Copy the matching `ips.csv` and `latencies.csv`
   from the scenario under `wan/` into the top-level `wan/` directory. Update
   the IP mappings and check the interfaces in `wan/ifaces.csv`. Review the
   rules with `bash wan/set.sh`, then apply them with `bash wan/set.sh -x` if
   your Linux hosts have `tc` and the required privileges. The coordinator
   reads a separate, headerless group-to-group matrix from
   `config/latencies.csv`. Keep its rows and columns in server-group order
   and use the same directional delays as the emulator.
3. **Adapt the launcher.** Use `scripts/runDSLabCluster.sh` as the starting
   point for the reconfiguration experiments. Set `basedir`, the starting
   port, and the host range used by `scripts/killAll.sh` for your cluster.
   Set `rc` to the desired reconfiguration interval in seconds, or leave it
   empty for a run without the coordinator. The launcher starts processes
   over SSH. Make the same run directory, built binaries, dependencies,
   scripts, and configuration available to all participating hosts, with
   shared access to the run output and completion files. Use dedicated
   experiment hosts and directories because the launcher clears prior
   run outputs and stops matching Java processes on the configured hosts.

## Run an experiment

Run the adapted launcher from the repository root. The arguments are:

```text
bash scripts/runDSLabCluster.sh <duration-s> <algorithm> <clients> <servers> <hosts> <locality-percent> <message-limit> <gc-interval-ms> <clients-per-host> <tpcc> <payload> <think-time> <local-requests> <dag-tree>
```

Algorithm IDs are `0` for FlexCast, `1` for Skeen, and `2` for ByzCast.
Set the message limit to `0` for a duration-based run. Set the gTPC-C argument
to `-t` to select the transaction benchmark, or `null` to use the default
workload client. The reconfiguration runs use the default FlexCast workload
client and a separate coordinator. The following example uses the six-group
run's client count, locality, and duration. Set `rc=20` in the adapted
launcher before running it.

```sh
bash scripts/runDSLabCluster.sh 180 0 150 6 12 98 0 1000 25 null -payload -tt null 1
```

The launcher saves logs, results, and the run configuration under
`experiments/`. See `logs/execution.log` within the saved run for the
effective parameters and `logs/reconfigoracle.txt` for the coordinator's
output when reconfiguration is enabled.