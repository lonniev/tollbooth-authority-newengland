- tollbooth-dpyc 0.140.0 → 0.141.0, with the `telemetry` extra enabled
  (`tollbooth-dpyc[nostr,telemetry]`). `service_status` publishes
  `telemetry_version` 1 and a compact in-process `telemetry` snapshot
  (paid-tool calls, duration, sats, demand, Neon query duration, and
  process CPU/RSS). Hooks no-op without the extra. An OTLP push runs
  only when `OTEL_EXPORTER_OTLP_ENDPOINT` is set.
