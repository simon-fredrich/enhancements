# LogicalCluster rebalancing

## Overview

This proposal introduces a tool for rebalancing LogicalClusters (LCs) across
operator-managed kcp shards. The initial mode is a standalone CLI for cluster
administrators. A controller-operated mode should follow in future updates.

The tool should support multiple balancing policies, starting with workspace
count and extending toward resource-aware placement. The CLI should present
proposed moves for review, while controller mode should calculate and apply
plans automatically according to the selected policy. Migrations use kcp's
existing `LogicalClusterMigration` feature.

## Motivation

Poor distribution of LCs is not currently addressed, which
limits scalability. Newly added shards remain empty unless new LCs are created.
This proposal is related to the
[Balanced LogicalCluster Scheduling for Multi-Shard epic #333][epic-333].

### Goals

The tool should rebalance LCs across currently available shards to mitigate
overloaded or idle shards. It should support different balancing policies and
consider multiple deployment parameters to find balance, such as etcd database
allocation, CPU (number of connections) and memory utilization (e. g. objects & bindings), the number of LCs on each shard
and so on. For LCs these metrics are not available but will be in the future.
During migrations connections will be disrupted and network traffic will grow
(e. g. multi-zone setup), so migration cost should be factored in.

### Non-Goals

Scheduling new LCs onto shards in a balanced manner is out of scope.

## Proposal

![progam-flow][program-flow]

### Balancing policies

The count policy distributes LCs so shard counts differ by at most one. It
provides a simple baseline but does not account for workspace size or
resource use.

A second policy uses mixed-integer linear programming to balance shard load
while accounting for the cost of migrations. In the initial implementation,
each LC and each migration has equal weight. Future work can use LC- and
shard-specific metrics to better reflect resource use and migration impact.

### Workflow

The tool discovers Shard resources through kcp's `/services/admin` endpoint
and connects to each shard at its advertised `spec.baseURL`. It inventories
LogicalCluster resources from each shard through
`/clusters/*/apis/core.kcp.io/v1alpha1/logicalclusters`. This inventory of
eligible LCs and available shards is the input to the selected balancing
policy.

The policy's proposed moves are persisted as a JSON plan for administrators to
review. After review, that same file can be used to apply the plan to the kcp
deployment, preserving the reviewed moves rather than recalculating them.
Migrations use kcp's existing `LogicalClusterMigration` feature and the tool
checks the resulting placement against the plan and policy.

In controller mode, plans are calculated and applied automatically according
to the selected policy. Operators should be able to enable logs to track every
movement.

## Initial implementation

A CLI prototype is maintained in the
[kcp-rebalancer repository][kcp-rebalancer]. It supports count- and
MILP-based planning, with plans available for review before application.
Metric-based balancing and a deployable controller remain future work.

## TODO/Questions
- [Metrics][metrics] to base balance decisions on (LogicalCluster metrics not available, Shard metrics are though)
- Validate inventory consistency and scalability across shards
- Build deployable controller beyond manual cli usage
- Logical cluster migration in seperate workspace, not in root (e.g. :root:rebalancer)

[epic-333]: https://github.com/platform-mesh/backlog/issues/333
[program-flow]: https://github.com/simon-fredrich/kcp-rebalancer/blob/main/docs/program-flow.png?raw=true
[kcp-rebalancer]: https://github.com/simon-fredrich/kcp-rebalancer
[metrics]: https://docs.kcp.io/kcp/v0.33/setup/production/metrics/