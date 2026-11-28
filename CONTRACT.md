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
| `url` | Yes | Source URI of the item, canonicalized per §2.1 |
| `title` | No | Human-readable title when the source provides one |
| `content` | Yes | Extracted text content (UTF-8) |

Records MAY carry additional source-specific fields; consumers MUST
ignore unknown fields.

### 2.1 Canonical URI rule (normative; the silo contract references this rule)

URI identity for deduplication, coverage, and URL-master matching uses:
lowercase scheme and host; default port dropped (80/http, 443/https);
fragment removed; query preserved; trailing slash on the path removed
for non-empty paths. Consumers comparing URIs for identity MUST apply
this rule. The `url` field of §2 satisfies §5's provenance requirement. Records are stored one-per-file (`*.json`) or as
JSONL. The record is the interchange unit for every downstream consumer
(silo verification, ensemble ingestion). For JSONL, completion
granularity is the FILE: a JSONL file is complete only once atomically
renamed into place, and a partial trailing line is never treated as a
complete record.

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

Every record SHALL carry its source URI — the `url` field of §2 — so
coverage can be proven before anything is scraped twice (the silo URL
master is the authoritative index for that question), matched under the
canonical URI rule of §2.1.

## 6. Conformance

The key words MUST, MUST NOT, SHALL, and SHALL NOT are to be interpreted
as normative (RFC 2119). A realization conforms when it satisfies all
normative requirements above and its outputs verify under the silo
contract's integrity baselines.
