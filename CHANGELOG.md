# Changelog

## 0.1.3 (2026-12-09)

- special-measures pinned to 0.1.3 (41f3604). A counterparty whose name contains a Pakistani place, such as `United Bank Limited Lahore Branch` or `United Bank Limited Lahore UAE`, no longer raises KG-SPECIAL-MEASURE, whatever the country. On 0.1.2 those names did when the country was `AE`, although Lahore is on the excluded Pakistan places list. The bare name `United Bank Limited` is unchanged: review with no country, `watch` (allowed by the example policy) with `AE`, no finding with `PK`.
- MEXC Global extension (91 FR 80109): checked against the Federal Register API on 2026-12-09, the record for 2026-24887 lists `effective_on` 2027-01-09, which agrees with the DATES text. The 0.1.1 notes said the API listed 2026-11-10.

## 0.1.2 (2026-12-08)

- special-measures pinned to 0.1.2. A counterparty named only `United Bank Limited` with no country now goes to review under the example policy (FinCEN's proposed measure covers the UAE branches only, and the bare name may be the Pakistan parent); with country `PK` or any country other than `AE` there is no finding. Names like `UBL Bur Dubai` or `United Bank Ltd Deira Dubai` match the UAE proposal, which is `watch`, and the example policy allows `watch`.

## 0.1.1 (2026-12-08)

- special-measures pinned to the registry update that records FinCEN's amended MEXC Global order, signed 2026-12-04 and published 2026-12-08 (91 FR 80109): the effective date moved from 2026-12-10 to 2027-01-09. At the time the Federal Register API's `effective_on` for that document (2026-11-10) did not match its DATES text; the registry uses the DATES text. On 2026-12-09 the API lists `effective_on` 2027-01-09; see 0.1.3. On 0.1.0 a MEXC transfer dated 2026-12-10 or later would have been rejected under the example policy; it is now `pending` and goes to review until 2027-01-09.
- Synthetic labels follow the new date, so `examples/transfers.jsonl` was regenerated and the policy comparison in the README updated (42 bad transfers instead of 57).

## 0.1.0 (2026-11-16)

- Gate with token, list, list freshness, exposure, special-measure, Travel Rule and amount rules; strictest finding wins.
- OFAC SDN.CSV and SDN_COMMENTS.CSV importer for digital currency addresses, with a truncation warning.
- Policy replay and comparison on labelled transfers; synthetic data generator.
- Example policies and made-up lists.
