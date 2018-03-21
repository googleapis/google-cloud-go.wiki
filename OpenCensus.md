Google Cloud client libraries provide stats and traces with the use of the [OpenCensus][opencensus] instrumentation framework. Stats and trace collection is available from the following packages:

* [spanner](https://godoc.org/cloud.google.com/go/spanner)

In order to upload the collected data, users need to register a Stackdriver exporter. OpenCensus provides support for various tracing and metric collection backends including Stackdriver Trace and Monitoring. See the [exporters](https://godoc.org/go.opencensus.io/exporter) listing to find an exporter for the backend of your choice.


For example, in order to upload stats and traces to Stackdriver, register a trace exporter in your main program. The Stackdriver exporter requires you to [enable](https://console.cloud.google.com/apis/dashboard) the Stackdriver Trace and Monitoring API on the Cloud Console and enable [ADC](https://developers.google.com/identity/protocols/application-default-credentials) for auth.

```
import (
	"go.opencensus.io/exporter/stackdriver"
	"go.opencensus.io/trace"
	"go.opencensus.io/stats/view"
)

exporter, err := stackdriver.NewExporter(stackdriver.Options{ProjectID: "google-cloud-project-id"})
if err != nil {
	log.Fatal(err)
}
view.RegisterExporter(exporter)
trace.RegisterExporter(exporter)
```


## Traces

All outgoing RPCs will be traced based on the sampling rate.

## Stats

OpenCensus automatically collects stats about the gRPC clients (all package except for `bigquery` and `storage`). In order to collect the recorded stats from the instrumented packages, you need to subscribe to the provided stats views.

Each package can provide its own views and all available client views provided from gRPC are at the [grpcstats](https://godoc.org/go.opencensus.io/plugin/grpc/grpcstats) package. Users can also create views based on measures provided by using [NewView](https://godoc.org/go.opencensus.io/stats#NewView).

For example, subscribe to collect client request count:

```
import (
    "go.opencensus.io/plugin/ocgrpc"
    "go.opencensus.io/stats/view"
)

if err := view.Subscribe(ocgrpc.RPCClientRequestCountView); err != nil {
	log.Fatal(err)
}
```

Then, you can use the exporter of your to upload the collected stats to a metric collection backend.

An entire reference program is available as an [example](https://github.com/GoogleCloudPlatform/golang-samples/tree/master/opencensus/opencensus_spanner_quickstart).


[opencensus]: http://opencensus.io