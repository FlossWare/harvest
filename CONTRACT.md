# Harvest Contract v1

**Status:** Initial contract, extracted from the reference realization
(FlossWare/harvest-python). The contract repository is the architectural
authority; realizations are peers.

## 1. Purpose

Harvest turns docs sites, official APIs, bulk dumps, and git repositories
into one uniform JSON knowledge corpus, politely and resumably.

## 2. Uniform corpus record

Every harvested item SHALL be a JSON object with, at minimum:

| Field | Required | Meaning |
|---|---|---|
| `url` | Yes | Canonical source URI of the item |
| `title` | No | Human-readable title when the source provides one |
| `content` | Yes | Extracted text content (UTF-8) |

Records MAY carry additional source-specific fields; consumers MUST
ignore unknown fields. Records are stored one-per-file (`*.json`) or as
JSONL. The record is the interchange unit for every downstream consumer
(silo verification, ensemble ingestion).

## 3. Politeness contract

- A realization SHALL NOT exceed one request per second per domain.
- A realization SHALL target official surfaces only (public APIs,
  sitemaps, published dumps); it MUST NOT fight authentication walls or
  paywalls.
- A realization SHOULD honor robots and rate-limit responses by backing
  off.

## 4. Resumability contract

- A re-run of any harvest operation MUST be idempotent: already-complete
  items are skipped, never re-fetched or duplicated.
- Output writes MUST be atomic (temporary file + rename) so an
  interrupted run cannot leave truncated records that a later
  exists-skip treats as complete.
- Progress state MUST survive process death without special shutdown.

## 5. Provenance

Every record SHALL carry its source URI so coverage can be proven
before anything is scraped twice (the silo URL master is the
authoritative index for that question).

## 6. Conformance

A realization conforms when it satisfies all SHALL requirements above
and its outputs verify under the silo contract's integrity baselines.
