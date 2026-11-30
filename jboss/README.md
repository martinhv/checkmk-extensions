# JBoss EAP / WildFly dashboards for Checkmk (OpenTelemetry)

Seven Checkmk dashboards for JBoss EAP and WildFly, fed through OpenTelemetry, and a how-to for
setting up JBoss, the OpenTelemetry Collector and Checkmk.

| File | What it is |
| --- | --- |
| [`jboss_dashboards-1.2.1.mkp`](jboss_dashboards-1.2.1.mkp) | The dashboards as Checkmk extension package (Checkmk 3.0.0 or newer) |
| [`otel-collector-config.yaml`](otel-collector-config.yaml) | Collector configuration for Step 2 |

## Overview

JBoss sends its server and JVM metrics over OpenTelemetry (OTLP) on its own: one `jboss-cli` script and
one start option switch them on. That alone fills four of the seven JBoss dashboards completely and most
of the rest. The optional **OpenTelemetry Java agent** adds request durations, traces and the server log:
it traces every request and the calls inside it (SQL statements, JMS messages, outgoing HTTP calls),
without code changes. An OpenTelemetry Collector sits between JBoss and Checkmk. It prepares the
metrics, turns traces into request metrics (span metrics) and sends everything to Checkmk.

This guide follows a tested setup on **WildFly 41.0.1** (`quay.io/wildfly/wildfly:41.0.1.Final-jdk21`),
the upstream of **JBoss EAP XP 6**, with the OpenTelemetry Java agent **2.33.1**. The same subsystems
ship with EAP XP 6, which needs a Red Hat subscription. The Red Hat blog post
[JBoss EAP XP 6.0: achieving observability with OpenTelemetry](https://www.redhat.com/en/blog/jboss-eap-xp-60-achieving-observability-opentelemetry)
uses WildFly's own MicroProfile Telemetry for traces instead. That only traces the request itself unless
the application adds its own spans, so this guide uses the agent.

| Signal | Source in JBoss | Protocol and port | Ends up in |
| --- | --- | --- | --- |
| Server and JVM metrics (Undertow, datasources, transactions, IO, EE, JCA, messaging, JVM): about 170 | Micrometer subsystem, OTLP registry | OTLP/HTTP, 4318 | Checkmk |
| HTTP request metrics (`http.server.request.duration`), OTel semantic-convention JVM metrics | OpenTelemetry Java agent (optional) | OTLP/HTTP, 4318 | Checkmk |
| Traces: every request and the SQL, JMS and HTTP calls inside it | OpenTelemetry Java agent (optional) | OTLP/HTTP, 4318 | Checkmk, as span metrics |
| Server logs | OpenTelemetry Java agent (optional) | OTLP/HTTP, 4318 | Checkmk |

What you need:

- JBoss EAP XP 6 or WildFly 41, run with the `standalone-full.xml` profile. The plain `standalone.xml`
  profile works too if you don't need the ActiveMQ broker and message-driven beans.
- Optional: the OpenTelemetry Java agent (tested with 2.33.1), a single jar file, for request durations,
  traces and logs.
- An OpenTelemetry Collector, contrib distribution (tested with `otel/opentelemetry-collector-contrib:0.163.2`).
- A Checkmk 3.0 site. Step 3 sets up OpenTelemetry on it with the OpenTelemetry Quick Setup.

## Mandatory steps

These four steps get the server and JVM metrics into Checkmk. They fill dashboards 3 to 6 completely
and most of 1 and 2. Request durations, Root cause and the server log need the Java agent from the
optional steps.

### Step 1: Configure JBoss

1. Save this script as `configure-telemetry.cli`. It turns on the server and JVM metrics (Micrometer
   subsystem, OTLP/HTTP, port 4318):

   ```
   embed-server --server-config=standalone-full.xml --std-out=echo
   /extension=org.wildfly.extension.micrometer:add
   /subsystem=micrometer:add(exposed-subsystems=["*"])
   /subsystem=micrometer/registry=otlp:add(endpoint="http://${env.OTEL_COLLECTOR_HOST:otel-collector}:4318/v1/metrics",step=10)
   stop-embedded-server
   ```

2. Run it once, with JBoss stopped:

   ```
   $JBOSS_HOME/bin/jboss-cli.sh --file=configure-telemetry.cli
   ```

3. Set three environment variables and start JBoss with statistics turned on:

   ```
   export OTEL_COLLECTOR_HOST=otel-collector.example.com
   export OTEL_SERVICE_NAME=jboss-prod-01
   export OTEL_RESOURCE_ATTRIBUTES=service.namespace=jboss
   $JBOSS_HOME/bin/standalone.sh -c standalone-full.xml -Dwildfly.statistics-enabled=true
   ```

   - `OTEL_COLLECTOR_HOST`: the machine that runs the collector from Step 2.
   - `OTEL_SERVICE_NAME`: a unique name per JBoss instance. It becomes the host name in Checkmk and the
     line name in the dashboards.
   - `OTEL_RESOURCE_ATTRIBUTES=service.namespace=jboss`: marks the instance as JBoss. The dashboards show
     every instance with this mark, and nothing else.
   - Without `-Dwildfly.statistics-enabled=true`, most Undertow, datasource and transaction metrics stay at 0.

### Step 2: Run the OpenTelemetry Collector

The collector receives the data from JBoss, prepares it for the dashboards and forwards it to Checkmk.
Use it as it is; only one value changes.

1. Take [`otel-collector-config.yaml`](otel-collector-config.yaml) from this folder and replace
   `<checkmk-host>` with your Checkmk server:

   ```yaml
   receivers:
     otlp:
       protocols:
         grpc:
           endpoint: 0.0.0.0:4317
         http:
           endpoint: 0.0.0.0:4318

   processors:
     batch: {}
     transform/wildfly_counters:
       metric_statements:
         - context: metric
           statements:
             - convert_gauge_to_sum("cumulative", true) where IsMatch(name, "^datasources[.](pool[.](wait[.]count|timed[.]out|blocking[.]failure[.]count|created[.]count|destroyed[.]count|xa[a-z]+[.]count)|jdbc[.]prepared[.]statement[.]cache[.](hit|miss|access|add|delete)[.]count)$")
             - convert_gauge_to_sum("cumulative", true) where IsMatch(name, "^(jca[.]local[.](dowork|schedulework|startwork)[.](accepted|rejected)|jca[.]local[.]work[.](successful|failed)|jca[.]rejected[.]count|ee[.](completed[.]task|task)[.]count)$")
     cumulativetodelta/wildfly_counters:
       include:
         match_type: regexp
         metrics:
           - "^datasources[.](pool[.](wait[.]count|timed[.]out|blocking[.]failure[.]count|created[.]count|destroyed[.]count|xa[a-z]+[.]count)|jdbc[.]prepared[.]statement[.]cache[.](hit|miss|access|add|delete)[.]count)$"
           - "^(jca[.]local[.](dowork|schedulework|startwork)[.](accepted|rejected)|jca[.]local[.]work[.](successful|failed)|jca[.]rejected[.]count|ee[.](completed[.]task|task)[.]count)$"
     transform/span_metrics:
       metric_statements:
         - context: datapoint
           statements:
             - delete_key(datapoint.attributes, "collector.instance.id") where IsMatch(metric.name, "^traces[.]span[.]metrics[.]")
     filter/background:
       error_mode: ignore
       traces:
         span:
           - kind == SPAN_KIND_CLIENT and IsRootSpan()
     transform/http_client_names:
       error_mode: ignore
       trace_statements:
         - context: span
           statements:
             - set(span.name, Concat([span.name, span.attributes["server.address"]], " ")) where span.kind == SPAN_KIND_CLIENT and span.attributes["http.request.method"] != nil and span.attributes["server.address"] != nil
     transform/units:
       metric_statements:
         - context: metric
           statements:
             - scale_metric(0.001, "s") where IsMatch(name, "^datasources[.]pool[.].*[.]time$")

   connectors:
     span_metrics:
       metrics_flush_interval: 15s
       histogram:
         unit: s
         explicit:
           buckets: [1ms, 2.5ms, 5ms, 10ms, 25ms, 50ms, 100ms, 250ms, 500ms, 1s, 2.5s, 5s, 10s, 30s]
       dimensions:
         - name: db.system
         - name: db.system.name
         - name: messaging.destination.name
         - name: http.response.status_code

   exporters:
     otlp_grpc/checkmk:
       endpoint: <checkmk-host>:4317
       tls:
         insecure: true

   service:
     pipelines:
       traces:
         receivers: [otlp]
         processors: [filter/background, transform/http_client_names, batch]
         exporters: [span_metrics]
       metrics:
         receivers: [otlp, span_metrics]
         processors: [transform/span_metrics, transform/wildfly_counters, cumulativetodelta/wildfly_counters, transform/units, batch]
         exporters: [otlp_grpc/checkmk]
       logs:
         receivers: [otlp]
         processors: [batch]
         exporters: [otlp_grpc/checkmk]
   ```

2. Start the collector on a machine that JBoss can reach on port 4318, for example with Docker:

   ```
   docker run -d --name otel-collector -p 4317:4317 -p 4318:4318 \
     -v $PWD/otel-collector-config.yaml:/etc/otelcol-contrib/config.yaml:ro \
     otel/opentelemetry-collector-contrib:0.163.2
   ```

   Don't run it on the Checkmk server: Checkmk's own collector already uses port 4317 there.

### Step 3: Set up Checkmk

Checkmk receives OTLP with its own built-in OpenTelemetry Collector. The **OpenTelemetry Quick Setup**
sets everything up in one go: it adds a receiver, turns on the collector and the storage for the
metrics, and creates one Checkmk host per JBoss instance automatically. No command line is needed.

1. Open **Setup → Telemetry → OpenTelemetry Quick Setup** and click **Add OpenTelemetry configuration**.
2. **General configuration properties**: enter a **Configuration name**, for example `jboss`, and pick
   your site under **Site selection**.
3. **Configure OpenTelemetry Collector**: keep the defaults.
   - On the **GRPC** tab, **Enable the GRPC-based OTLP receiver** is on, listening on `0.0.0.0:4317`.
     That is the port the collector from Step 2 sends to. The HTTP receiver isn't needed.
   - **Encryption** off and **Authentication method** set to **No authentication**, matching
     `tls: insecure: true` in the collector configuration from Step 2.
4. **Adjust your OpenTelemetry instrumentation**: this step only shows example settings. The collector
   configuration from Step 2 already has them, so just continue.
5. **Finalize configuration**: click **Save OpenTelemetry configuration**. A checklist shows what the
   Quick Setup does:
   - adds the GRPC receiver;
   - turns on the site's OpenTelemetry Collector;
   - stores the telemetry metrics in the site's data backend;
   - creates the host folder **Telemetry** and a dynamic host management connection. The connection
     creates one host per JBoss instance in that folder, named after the resource attribute
     `service.name` (your `OTEL_SERVICE_NAME`), and removes hosts that stop sending.
6. Click **Finish & go to Activate changes** and activate the changes.
7. Install the dashboards: **Setup → Extension packages** → upload
   [`jboss_dashboards-1.2.1.mkp`](jboss_dashboards-1.2.1.mkp) and enable it. It needs Checkmk 3.0.0 or newer.

The package holds seven dashboards in the Applications topic. Each graph draws one line per JBoss
instance. Every graph is built into its dashboard, so nothing else needs to be installed. Without the
Java agent (optional steps), 7 - Root cause stays empty, and so do request duration and failing
endpoints on 1 - Fleet overview and the two per-route graphs on 2 - HTTP.

| Dashboard | Answers |
| --- | --- |
| JBoss 1 - Fleet overview | Which instance needs attention: traffic, errors, request time, pools, heap, restarts |
| JBoss 2 - HTTP (Undertow) | Traffic, failures and timing per deployment and servlet; p95 latency per route |
| JBoss 3 - Datasources and connection pools | Pool exhaustion and connection leaks: usage, waits, get time, statement cache |
| JBoss 4 - Transactions and XA | Transaction outcomes and two-phase-commit health |
| JBoss 5 - Threads and capacity | Thread starvation and rejected work: IO, executors, JCA, ActiveMQ |
| JBoss 6 - JVM | Memory and GC pressure, threads, CPU, class loading, uptime |
| JBoss 7 - Root cause (traces) | Which endpoint is slow or failing, and which call inside it: SQL statement, JMS message or outgoing HTTP call |

### Step 4: Check that data arrives

1. Send a few requests to one of your applications, for example `curl http://<jboss-host>:8080/<your-app>/`.
2. In Checkmk, open **Setup → Hosts** and the folder **Telemetry**. After a minute it holds one host per
   JBoss instance, named after its `OTEL_SERVICE_NAME`.
3. Open **JBoss 1 - Fleet overview** in Checkmk (Monitor → Applications). After a few minutes it shows
   one line per JBoss instance, named after its `OTEL_SERVICE_NAME`.

| Symptom | Cause | Fix |
| --- | --- | --- |
| Hosts appear in the Telemetry folder, dashboards stay empty | The instance isn't marked as JBoss | Set `OTEL_RESOURCE_ATTRIBUTES=service.namespace=jboss` (Step 1.3) |
| Most server graphs stay at 0 | Statistics are off | Start JBoss with `-Dwildfly.statistics-enabled=true` |
| No request duration, Root cause stays empty | The Java agent isn't loaded | Add the agent (optional steps). If it is added: check the `-javaagent` line in `standalone.conf`. With the agent, the JBoss console shows `opentelemetry-javaagent - version: 2.33.1` at start |
| JBoss log shows OTLP export errors | JBoss can't reach the collector | Check `OTEL_COLLECTOR_HOST`, `OTEL_EXPORTER_OTLP_ENDPOINT` and port 4318 |
| Collector log shows export errors, no hosts in the Telemetry folder | Collector can't reach Checkmk | Check `<checkmk-host>` in the collector config and the receiver in Checkmk (Step 3) |
| Rate graphs for datasources, XA or JCA stay empty | Collector config was changed | Use the configuration from Step 2 unchanged |

## Optional steps

None of these is needed for the dashboards to work. Pick what you need.

### Add request durations, traces and logs: the OpenTelemetry Java agent

The agent traces every request and the SQL, JMS and HTTP calls inside it, without code changes. It fills:

- **JBoss 7 - Root cause** completely;
- request duration and failing endpoints on **JBoss 1 - Fleet overview**, and the per-route graphs on
  **JBoss 2 - HTTP**;
- the JBoss server log in Checkmk, for the Event Console.

1. Download the agent and load it into JBoss:

   ```
   mkdir -p /opt/otel
   curl -L -o /opt/otel/opentelemetry-javaagent.jar \
     https://repo1.maven.org/maven2/io/opentelemetry/javaagent/opentelemetry-javaagent/2.33.1/opentelemetry-javaagent-2.33.1.jar
   echo 'JAVA_OPTS="$JAVA_OPTS -javaagent:/opt/otel/opentelemetry-javaagent.jar"' >> $JBOSS_HOME/bin/standalone.conf
   ```

2. Point it to the collector from Step 2 and restart JBoss:

   ```
   export OTEL_EXPORTER_OTLP_ENDPOINT=http://$OTEL_COLLECTOR_HOST:4318
   $JBOSS_HOME/bin/standalone.sh -c standalone-full.xml -Dwildfly.statistics-enabled=true
   ```

3. If an application turns on WildFly's own OpenTelemetry tracing (`otel.sdk.disabled=false` in its
   `microprofile-config.properties`), remove that line. Otherwise its requests are traced by both.

The agent uses the same `OTEL_SERVICE_NAME` and `OTEL_RESOURCE_ATTRIBUTES` as the server metrics, so its
data lands on the same host. The collector from Step 2 already handles the agent's data.

### Send JBoss errors to the Event Console

With the Java agent, JBoss sends its server log to Checkmk. To turn log messages into events, turn on
**Send log messages to event console** in the receiver's connection options. Do this in the Quick Setup
(Step 3), or later: **Setup → Telemetry → OpenTelemetry Quick Setup** → edit your configuration →
**OpenTelemetry Collector**. Keep `service.name` as **Resource attribute for host name lookup**.

### Tune for production

| Setting | Default in this guide | When to change |
| --- | --- | --- |
| `OTEL_TRACES_SAMPLER` (Java agent) | `parentbased_always_on`: every request is traced | Busy servers: `parentbased_traceidratio` with `OTEL_TRACES_SAMPLER_ARG=0.1` cuts trace volume. Root cause then counts only the sampled requests |
| `exposed-subsystems` (Step 1 script) | `["*"]`: all subsystems | List only the subsystems you need, to cut metric volume |
| `step` of the Micrometer registry | 10 s | Raise it to send server metrics less often |
| `OTEL_METRIC_EXPORT_INTERVAL` | 60000 ms | Set `10000` so HTTP metrics arrive as often as the server metrics |
| `OTEL_RESOURCE_ATTRIBUTES` | `service.namespace=jboss` | Add more, comma-separated, e.g. `service.namespace=jboss,deployment.environment.name=prod`; keep `service.namespace=jboss` |
| `tls: insecure: true` (collector) | no TLS to Checkmk | Configure TLS between the collector and Checkmk |

The collector configuration assumes one collector. With several, remove the `transform/span_metrics`
processor, so each collector's span metrics stay apart.

### Understand the collector configuration

The collector fixes five things about the JBoss data that would otherwise break or clutter graphs in Checkmk:

| Problem | Fix in the collector |
| --- | --- |
| JBoss exports running totals (datasource waits, XA counts, JCA work, …) as gauges, so no rate can be computed | `transform/wildfly_counters` converts them to cumulative sums |
| Those totals restart at 0 when JBoss restarts, which shows as a negative rate | `cumulativetodelta/wildfly_counters` sends them as deltas; resets are dropped |
| Datasource times arrive as unit-less milliseconds | `transform/units` scales them to seconds with unit `s` |
| The agent also traces calls that belong to no request: JBoss's own metric uploads to the collector, XA recovery queries, schema setup at start | `filter/background` drops client calls without a parent span |
| The agent names outgoing HTTP calls after the method only (`POST`) | `transform/http_client_names` adds the target host (`POST inventory.example.com`) |

- The `span_metrics` connector turns every trace into request counts and duration histograms per span
  name: latency and errors per endpoint.
- Its histogram buckets are finer than the default (2, 4, 6, 8, 10, 50, 100 ms, …). Percentiles are
  interpolated inside a bucket, so with coarse buckets every fast endpoint shows about 1.9 ms or 48 ms.
- Its extra `dimensions` let Checkmk tell database calls (`db.system`), queues and status codes apart.

### Adjust the dashboards

The dashboards need no changes for a new system: every JBoss instance with `service.namespace=jboss`
shows up automatically. Two things you may want to adapt after installing the package:

- The **Checkmk service states** widget on Fleet overview counts hosts whose name contains `jboss` or
  `wildfly`. Name your instances that way (`OTEL_SERVICE_NAME`), or edit the widget's host filter.
- To split the dashboards, for example production and test, give each group its own `service.namespace`
  and clone the dashboards with a matching filter.
