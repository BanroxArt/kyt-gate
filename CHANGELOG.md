# Changelog

## 0.1.1 (2026-12-08)

- special-measures pinned to the registry update that records FinCEN's amended MEXC Global order (91 FR 80109): the effective date moved from 2026-12-10 to 2027-01-09. On 0.1.0 a MEXC transfer dated 2026-12-10 or later would have been rejected under the example policy; it is now `pending` and goes to review until 2027-01-09.
- Synthetic labels follow the new date, so `examples/transfers.jsonl` was regenerated and the policy comparison in the README updated (42 bad transfers instead of 57).

## 0.1.0 (2026-11-16)

- Gate with token, list, list freshness, exposure, special-measure, Travel Rule and amount rules; strictest finding wins.
- OFAC SDN.CSV and SDN_COMMENTS.CSV importer for digital currency addresses, with a truncation warning.
- Policy replay and comparison on labelled transfers; synthetic data generator.
- Example policies and made-up lists.
