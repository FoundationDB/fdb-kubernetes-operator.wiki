## Background

Replacing failed processes can be a major source of operational toil when running FoundationDB. This is especially true when using local disks, which expose the service to a wide variety of failure modes both of the disks themselves and the hosts they run on. FoundationDB generally aims to be self-healing, but it will eventually be necessary to replace failing processes to regain capacity. People running FoundationDB may want to define restrictions on other operations while a cluster is in a degraded state, such as having a pod disruption budget to prevent voluntary deletion of pods while another pod is failing to schedule.

## General Design Goals

* Ensure that the system is converging on a fully healthy state whenever possible
* Limit the need for people running FoundationDB to manually replace failed instances in common scenarios
* Protect the system from runaway behavior from the new automation

## Current Implementation

When the operator determines that a process is not reporting to the cluster, it records it in the `missingProcesses` field in the status. This includes a timestamp of the first time the operator noticed the process failing. Once the operator sees the process in the cluster again, it removes it from the missingProcesses field.

Users can manually replace an instance by adding it to the `instancesToRemove` field. The operator will also sometimes replace instances by its own logic, such as when changing volume sizes. The source of truth for what instances are going to be removed or replaced is the `pendingRemovals` field in the status.

The operator treats replacements and removals as closely related operations. The spec defines the desired process counts for every process class. If there are currently more processes than is desired, the operator will choose to remove them, by placing them in the `pendingRemovals` field. Processes in that field are not counted in the current process counts. Conversely, if a process is placed in that field and the result would reduce the process counts before the desired value, the operator will add a new process to compensate. That logic is what results in a replacement.

Replacements through the operator currently have a number of sharp edges that become sharper with more automation.

The only way to safely remove a process is to exclude it from the database, which requires an IP address. There are common failure scenarios where a process will not have an IP address, such as when it is failing to schedule because it is bound to a failed disk. In this scenario, the operator refuses to proceed with the exclusion until the IP address is available. The only way around this is to add the instance to the `instancesToRemoveWithoutExclusion` list, which deletes the pod and its volume without any safety checks. This is a dangerous operation that can lead to data loss.

In some failure scenarios, pods can get stuck in the Terminating state. For instance, this can happen when the kubelet is partitioned from the rest of the control plane. The operator does not consider the removal complete until the pod is gone, because when it is in a Terminating state we cannot determine if the process is still running, and if it will rejoin the cluster unexpectedly at a later date. While it is in this state, we leave the process excluded, and note the pending removals in the status, but consider reconciliation complete.

If the user tries to replace too many pods at once, it can exhaust their resource quota, or the total resources in their Kubernetes cluster. If this is happening across multiple FDB clusters, it can lead to a deadlock where no replacements are able to complete, because all of them have pods that are pending scheduling. 

## Proposed Design

Details of how your design works. TBD.

## Related Links

* [Problems related to removing processes](https://github.com/FoundationDB/fdb-kubernetes-operator/issues?q=is%3Aissue+is%3Aopen+label%3Aremoval-problems)