# Architecture
Proposed Android host: OnePlus 8T. Kotlin/Compose is the initial candidate, subject to device validation.

Pipeline: sources -> timestamped acquisition -> normalized telemetry/event bus -> diagnostics, coaching and perception -> local storage, replay and UI.

Sources: BLE OBD adapter, phone camera, UVC footwell camera, phone IMU/GNSS, USB CarPlay adapter. Keep CarPlay transport/rendering isolated from analytics. Use monotonic timestamps, units, source identity, validity and freshness for every sample. Bound queues and handle reconnects. Store raw data locally with opt-in export. Separate real-time deterministic warnings from optional offline AI summaries.

Reverse camera: separate OEM head unit path, not an Android dependency. No vehicle actuation. OpenPilot/FlowPilot reuse is a feasibility study, not an established integration.
