# Beacon

Beacon is a native Kubernetes desktop client built with Rust and GPUI Kit. It uses your existing kubeconfig and cluster permissions. You can keep several clusters connected and split the workspace to compare resources across environments.

## Find the Pod that isn't ready

The cluster overview puts readiness counts next to CPU and memory trends. Here, all three nodes are healthy, yet only 16 of the 17 active Pods are ready.

![Cluster overview showing Pod readiness, resource capacity, one hour of usage trends, and three worker nodes](preview0.png)

The Pod list shows why. In the payments namespace, one worker is running and the other is still creating its container. The table updates as soon as the Pod changes state.

![Live Pod table showing a payments worker in ContainerCreating and another with one restart](preview1.png)

For a Pod that keeps restarting, inspect its events, search the container logs, or open a terminal. If the fix requires a configuration change, edit the YAML and compare the proposed change with the live resource before saving.

## Trace an Argo Workflow

The execution graph shows where tasks run in parallel and where they join. In this nightly analytics run, the APAC, EU, and US tasks must all finish before their results can be merged and published. Select a node to inspect its status and duration, or search by name in a larger run.

![Argo Workflows graph showing the APAC, EU, and US branches of a nightly analytics run converging at the merge step](preview2.png)
