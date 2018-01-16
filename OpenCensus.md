Google Cloud client libraries provide stats and traces with the use of the [OpenCensus][opencensus] instrumentation framework. Stats and trace collection is available from the following packages:

* [spanner](https://godoc.org/cloud.google.com/go/spanner)

## Traces


In order to upload the collected traces, users need to register a trace exporter. OpenCensus provides support for various tracing backends including [Stackdriver Trace][st]. See the trace [exporters](https://godoc.org/go.opencensus.io/exporter/trace) listing to find an exporter for the backend of your choice.

For example, in order to upload traces to Stackdriver Trace, register a trace exporter in your main program. The Stackdriver exporter requires you to [enable](https://console.cloud.google.com/apis/dashboard) the Stackdriver Trace API on the Cloud Console and enable [ADC](https://developers.google.com/identity/protocols/application-default-credentials) for auth.

```
import (
	"go.opencensus.io/exporter/trace/stackdriver"
	"go.opencensus.io/trace"
)

exporter, err := stackdriver.NewExporter(stackdriver.Options{ProjectID: "google-cloud-project-id"})
if err != nil {
	log.Fatal(err)
}
trace.RegisterExporter(exporter)
```

## Stats

OpenCensus automatically collects stats about the gRPC clients (all package except for `bigquery` and `storage`). In order to collect the recorded stats from the instrumented packages, you need to subscribe to the provided stats views.

Each package can provide its own views and all available client views provided from gRPC are at the [grpcstats](https://godoc.org/go.opencensus.io/plugin/grpc/grpcstats) package. Users can also create views based on measures provided by using [NewView](https://godoc.org/go.opencensus.io/stats#NewView).

For example, subscribe to collect client request count:

```
if err := grpcstats.RPCClientRequestCountView.Subscribe(); err != nil {
	log.Fatal(err)
}
```

Then, you can use the [exporter of your choice](https://godoc.org/go.opencensus.io/exporter/stats) to upload the collected stats to a metric collection backend.

As an example, in order to upload data to Stackdriver Monitoring, register the Stackdriver Monitoring exporter in your main program. The Stackdriver exporter requires you to [enable](https://console.cloud.google.com/apis/dashboard) the Stackdriver Monitoring API on the Cloud Console and enable [ADC](https://developers.google.com/identity/protocols/application-default-credentials) for auth.

```
import (
	"go.opencensus.io/exporter/stats/stackdriver"
	"go.opencensus.io/stats"
)

exporter, err := stackdriver.NewExporter(stackdriver.Options{ProjectID: "google-cloud-project-id"})
if err != nil {
	log.Fatal(err)
}
stats.RegisterExporter(exporter)
```

An entire reference program is available as an [example](https://github.com/GoogleCloudPlatform/golang-samples/tree/master/opencensus/opencensus_spanner_quickstart).




[opencensus]: http://opencensus.io
[st]: https://cloud.google.com/trace/