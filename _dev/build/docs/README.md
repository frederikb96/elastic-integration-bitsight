<!-- Docs for Bitsight Vulnerabilities Integration -->
# Bitsight Vulnerabilities Integration

This integration collects vulnerability exposure data from the Bitsight Threats API.

## Data Streams

- **bitsight_vulnerabilities.vulnerability** — Pulls vulnerabilities, company exposures, and evidence items.

## Requirements

- Elasticsearch & Kibana ≥ 8.17.3
- Bitsight API Token

## Setup

1. Install the integration in Kibana.
2. Provide the Bitsight API Base URL and API Token.
3. Configure the polling interval, batch size, and lookback interval.

## Logs

### Vulnerability

This is the `vulnerability` dataset.

{{event "vulnerability"}}

{{fields "vulnerability"}}