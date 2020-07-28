# Functional Requirements
1. Allocation of nodes to applications based on a match-making algorithm.
1. Control applications events (start, stop, move, ..).
1. Control nodes events (start, stop) and resources (CPU, GPU, Memory).
1. Control network resources (bandwidth, latency, ..) both as infrastructure capabilities and events.
1. Control performance events (CPU load, GPU load, network traffic).
1. Set up and execute a series of events (application, node, network, performance) with guaranteed timing (don't just use Kubernetes for events).
1. Provide statistics about applications and nodes (E2EL, CPU utilization, ..).
# Non-functional Requirements
1. Compatible with other infrastructure managers and platforms (AdvantEDGE as a start).
1. Compatible with real hardware as well as virtualized hardware.
1. Easy-to-use GUI with live status and visualizations.
1. Template scenarios for common edge use cases (AR, automotive, drone, IoT).
1. Easy to extend (new events, performance parameters, match-making algorithms, ..).
1. Easy to modify an application to fully take advantage of it.
1. Supports applications that are not modified specifically for it (limited support).