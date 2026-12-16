# Solar Pulse
**Made by lipa91111**

A personal Industrial IoT project for solar energy monitoring and remote device management.

## Architecture

```text
PV inverter <-> RS485 / Modbus RTU <-> ESP32-S3
                                         |
                                   HTTPS / TLS
                                         |
                               Cloudflare Worker + D1
                                         |
                                  Web dashboard

Signed firmware repository -> ESP32-S3 OTA client
```

## Features

- Live power and energy monitoring, historical production charts and inverter telemetry.
- Local and cloud access; current sampling configuration: 20 s locally, 60 s cloud reporting.
- Separate administrator and read-only user roles.
- Remote device diagnostics, restart, Wi-Fi configuration and authenticated Modbus access.
- Signed firmware updates (ECDSA P-256 and SHA-256) with version checks and rollback support.
- Light and dark responsive dashboards.

## Repository purpose

This public repository distributes compiled firmware and signed update manifests. The application and firmware source repositories are private. Do not publish credentials, secret keys, private network details or full flash dumps here.

## V1.11

Cloud-acknowledged OTA health validation and a 15-minute rollback timeout are implemented in source and locally unit-tested; deployment and hardware validation are pending.
