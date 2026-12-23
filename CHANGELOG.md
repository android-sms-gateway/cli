# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### New Features

- **`message:*` webhook events** — `smsgate webhooks register` accepts `message:sent`, `message:delivered`, `message:failed`, and `message:cancelled` (via client-go v1.20.0)

## [1.7.0] - 2026-10-02

### New Features

- **MMS message support** — send MMS messages via the `send` command with media attachments

## [1.6.0] - 2026-06-24

### New Features

- **Table output format** — `--format table` renders tab-aligned columnar output for lists (`smsgate --format table webhooks list`)

## [1.5.1] - 2026-06-01

### New Features

- **Scheduled messages** — `--schedule-at` (RFC3339) schedules `send` and `batch send` deliveries for a future time

## [1.5.0] - 2026-03-28

### New Features

- **Batch sending** — `smsgate batch send` sends messages in bulk from CSV and XLSX files with column mapping, `--dry-run`/`--validate-only`, and inherited `send` delivery options

## [1.4.0] - 2026-03-19

### New Features

- **`logs` command** — retrieve logs for a specific time range with `--from`/`--to`

## [1.3.0] - 2025-08-10

### New Features

- **Data messages** — `--data` sends base64 payloads, `--data-port` sets the destination port (default `53739`)
- **Device, validation, and filtering options** — `--device-id` for explicit device selection, `--skip-phone-validation`, and `--device-active-within` for filtering by recent device activity

### Changes

- **`send` flags use kebab-case** — `--delivery-report`, `--valid-until`, `--sim-number`, `--device-id`, `--data-port` are now canonical; camelCase forms (`--validUntil`, `--simNumber`, …) remain accepted as aliases

## [1.2.2] - 2025-06-26

### New Features

- **`--priority` and delivery report on `send`** — set message priority (range -128 to 127; `>=100` bypasses limits) and `--delivery-report=false` to disable delivery reports

## [1.2.1] - 2025-03-11

### New Features

- **`smsgate-ca private`** — issue certificates for private server deployments (private/RFC 1918 IP addresses)

## [1.2.0] - 2025-02-04

### New Features

- **`smsgate-ca webhook` certificate generation** — issue certificates for webhook endpoints

## [1.1.0] - 2025-01-31

### New Features

- **Webhook management commands** — `smsgate webhooks register`, `list`, and `delete` for managing webhook endpoints (implemented commands replace earlier scaffolding)

## [1.0.1] - 2024-12-24

### New Features

- **`--simNumber` alias** — the `send` SIM slot flag is also accepted as `--simNumber`

## [1.0.0] - 2024-10-30

### Changes

- **RFC3339 date format** — timestamps in output and time-related flags use RFC3339

## [0.0.1] - 2024-10-28

### New Features

- **Initial `smsgate` CLI** — `send` and `status` message commands, plus webhook command scaffolding and `text`/`json`/`raw` output formats
