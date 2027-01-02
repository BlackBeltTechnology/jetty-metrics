# AGENTS.md — `jetty-metrics-impl/src/main/java/hu/blackbelt/jetty/metrics/impl`

Implementation of the Jetty metrics handler, registered as a Jetty `Handler` service.

| File | Purpose |
| --- | --- |
| `JettyConfigurator.java` | OSGi component. `setMetricsService` binds `MetricRegistry` with target `(name=sling)`. `activate` registers an `InstrumentedHandler` named `JettyMetrics`. `deactivate` unregisters it. The `handler` field is never used. |
