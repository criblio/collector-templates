# NetAPI Compromised IPs REST Collector

This collector template pulls the NetAPI compromised IPs feed: the IPv4 addresses that attacked NetAPI's own honeypot sensors in the last 48 hours, one JSON object per address (JSON Lines). Each event carries `ip`, `category`, `top_threat`, `first_seen`, `last_seen`, `country`, `asn`, `as_name`, `sensors` and a `threats` array (attack type, name, family, CVE, MITRE ATT&CK technique IDs, first and last attack, days seen).

The feed is free, needs no key, is regenerated hourly and is published under CC BY 4.0. About the list: https://netapi.com/compromised-ips/

# Installation

1) Copy the contents of breaker.json
2) Navigate to Event Breaker Rules under Processing -> Knowledge
3) Create a new breaker ruleset
4) Edit as JSON and paste the previously copied JSON into place, then save
5) Copy the contents of collector.json
6) Navigate to Data -> Sources -> REST Collectors
7) Add Collector
8) Configure as JSON tab (at the top of the window)
9) Paste the JSON from collector into the screen and save
10) Commit and Deploy

## Configuring

The API needs no authentication, so there is nothing to replace in the collector.
The schedule (35 minutes past every hour, after the list is regenerated) is disabled, enable it on the Schedule tab. Each run returns the whole live list (about 36,000 events, about 21 MB), not only the changes since the last run.

### Event Breaker

Import the provided event breaker and configure the REST Collector to use the `netapi-compromised-ips` event breaker rule set. It makes one event per line, extracts all fields and sets `_time` from `last_seen`.

The events carry `threat_intel_source` = `netapi` and `threat_intel_feed` = `compromised-ips`, so they can be routed to a lookup or a threat intel pipeline.

## Sample

`samples/netapi_compromised_ips.ndjson` holds the first 15 lines of the feed as returned on 2026-12-16.

## Author

Slava Olesik (NetAPI) - https://github.com/slavaolesik
