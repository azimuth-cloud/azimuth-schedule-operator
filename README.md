# azimuth-schedule-operator

The schedule operator manages the lifetime of Azimuth platforms on the management cluster.
A platform's `Lease` can specify a start time and an end time.
When the end time approaches, the operator requests deletion of the platform that owns the lease.
The grace period gives the platform time to shut down before the lease ends.

On OpenStack, the operator can also reserve compute capacity through Blazar for a lease with an end time.
The default chart setting, `config.blazarEnabled: "auto"`, uses Blazar when the cloud advertises the reservation service.
Expiry still works on clouds without Blazar.

To see the start time, end time and phase for each lease, select the tenancy namespace on the management cluster and run the following command.

```sh
kubectl get leases.scheduling.azimuth.stackhpc.com
```

To enable lifetimes for platforms in Azimuth, see the [scheduling guide](https://github.com/azimuth-cloud/azimuth-config/blob/devel/docs/configuration/18-scheduling.md).
See the [Helm chart values](charts/operator/values.yaml) for the default grace period and Blazar settings.
The [functional test](tools/functional_test.sh) renders [this example lease](tools/lease.yaml) with a name, credentials Secret and dates for a test run.
