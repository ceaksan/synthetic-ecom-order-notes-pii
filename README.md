# Synthetic ecommerce notes with PII spans (Turkish and English)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24836986.svg)](https://doi.org/10.5281/zenodo.24836986)

A synthetic dataset for evaluating personal-information detection in ecommerce messages. It contains 500 Turkish and 500 English notes across nine scenarios. Each language has 400 short notes and 100 long notes.

A frame is a message template with slots for values such as names, addresses and order references.

## How it was made

- All notes are synthetic. Short frames and vocabulary were written with an AI assistant and spot-checked by sampling. No dataset, map database or package data was used.
- Administrative geography and numbering conventions supply the factual structure. Postal suffixes are generated and carry no guarantee of delivery.
- People, streets, buildings, sites and neighbourhoods are named by randomly combining authored word lists. A combination can coincide with a real name.
- Emails use reserved example domains. US and UK phones use fictional ranges. SSNs and NI numbers use excluded prefixes. Turkish phones, checksum-valid Turkish IDs and passport-shaped strings have no verified non-issuance guarantee.
- Character offsets are recorded during composition, including the final pass that introduces typing errors.
- Qwen 3.5 35B-A3B, an open-weights model licensed under Apache 2.0, ran locally to generate long-note frames with placeholders for personal values. Human review excluded 35 frames (21 Turkish and 14 English). After rule filtering and review, the final pool contained 85 Turkish and 82 English long frames. Each long frame appears in at most two notes.

## Record format and labels

Each line of `tr.jsonl` or `en.jsonl` contains one UTF-8 JSON object. The record includes an ID, language, region, scenario, stratum, frame, reference locality, address shape, applied noise, text and a list of entities. Offsets count Unicode code points, starting at zero and ending just after the last character. For every entity, `text[start:end]` is the annotated substring. A line break inside a note is escaped in JSON.

| Stratum | Turkish | English |
| --- | ---: | ---: |
| ADDRESS | 200 | 200 |
| PERSON | 120 | 120 |
| PHONE | 40 | 40 |
| EMAIL | 40 | 40 |
| ID_NUMBER | 30 | 30 |
| CLEAN | 70 | 70 |

English address, phone and ID strata each contain 60% US and 40% UK records. Other labels can occur alongside an address. The shape describes the underlying address construction. Whole-note noise can change its final appearance.

| Label | Span policy |
| --- | --- |
| PERSON | A person's name. Titles, apostrophe suffixes and possessives stay outside. An attached Turkish suffix without an apostrophe belongs to the word. |
| ADDRESS | A private address, with a separate span for each run when prose intervenes. Components carry absolute offsets and a protected flag for city, province, state or country. |
| EMAIL | A personal email address. Bare store domains remain unlabelled. |
| PHONE | A personal phone number, including its formatting. |
| ID_NUMBER | A national or passport number accompanied by an explicit identifying cue. |

Clean notes include shop names, standalone localities, courier roles, order references, prices, dates and other hard negatives. See the [exact value rules](RULES.md).

## Limits

The notes are composed from templates and cover Turkish as used in Türkiye and English as used in the United States and the United Kingdom. The label frequencies reflect the sampling design. A model evaluated on these notes may perform differently on messages written by real customers.

US and UK phone numbers and UK NI numbers come from fictional or never-issued ranges. Detectors that validate issuance (for example, that reject 555-01xx numbers or NI prefixes that are never issued) will treat them as invalid, so the set underestimates such tools on those labels. It suits span detection, not number validation.

Address forms follow common street patterns and standard US, UK and Turkish layouts. The set is not a hard-case test; scores on it can be much higher than on harder or real address text.

## Sources

These public references document the rules. The geographic and numbering tables were written from general knowledge and checked row by row against public references.

- Reserved example domains. [RFC 2606, section 3](https://www.rfc-editor.org/rfc/rfc2606#section-3).
- UK fictional mobile and geographic telephone ranges. [Ofcom drama numbers](https://www.ofcom.org.uk/phones-and-broadband/phone-numbers/numbers-for-drama).
- US fictional telephone numbers from 555-0100 through 555-0199. [NANPA 555 line numbers](https://www.nanpa.com/numbering/555-line-numbers).
- SSN area numbers 000, 666 and 900–999 are excluded. For ITINs, the fourth and fifth digits fall in the ranges 50–65, 70–88, 90–92 and 94–99. [SSA randomization FAQ](https://www.ssa.gov/employer/randomizationfaqs.html) and [IRS IRM 21.2.4.3.30(3)](https://www.irs.gov/irm/part21/irm_21-002-004r).
- UK NI prefixes exclude D, F, I, Q, U and V in both the first and second letter positions. [HMRC NIM39110](https://www.gov.uk/hmrc-internal-manuals/national-insurance-manual/nim39110).
- Turkish ID check digits. The python-stdnum module is cited only as a reference implementation of the check-digit rule. No code or data from it was used. [python-stdnum tr/tckimlik.py](https://github.com/arthurdejong/python-stdnum/blob/master/stdnum/tr/tckimlik.py).
- Turkish postcodes have five digits. [UPU Turkey addressing guide](https://www.upu.int/UPU/media/upu/PostalEntitiesFiles/addressingUnit/turEn.pdf) and [PTT postcode lookup](https://www.ptt.gov.tr/posta-kodu).
- The first two postcode digits give the province plate code. The source for this prefix is PTT, *Adres Standartı Uygulama Talimatı*, section 3.14 (in force 16.07.2018). [Province and plate numbering](https://en.wikipedia.org/wiki/Provinces_of_Turkey).
- Administrative place names and their geographic relationships. [Türkiye Ministry of Interior](https://www.icisleri.gov.tr/), [US Board on Geographic Names](https://www.usgs.gov/us-board-on-geographic-names) and [UK Office for National Statistics geography](https://www.ons.gov.uk/methodology/geography).
- Turkish landline area and mobile prefixes, US ZIP prefixes and UK postcode forms. [BTK numbering](https://www.btk.gov.tr/en/national-numbering-plan), [USPS ZIP lookup](https://tools.usps.com/zip-code-lookup.htm) and [Royal Mail postcode finder](https://www.royalmail.com/find-a-postcode).
- Passport design and number formats. The dataset covers a subset of passport formats. [UK basic passport checks](https://www.gov.uk/government/publications/basic-passport-checks/basic-passport-checks-accessible) and [European Council public register of travel document specimens](https://www.consilium.europa.eu/prado/en/prado-start-page.html).

## Files

| File | Contents |
| --- | --- |
| [tr.jsonl](tr.jsonl), [en.jsonl](en.jsonl) | Turkish and English notes |
| [labels.json](labels.json) | Fields, labels, address components and noise tags |
| [RULES.md](RULES.md) | Formatting and arithmetic rules for synthetic values |
| [LICENSE](LICENSE) | Licence and attribution |
| [CITATION.cff](CITATION.cff), [.zenodo.json](.zenodo.json) | Citation metadata |
| [SHA256SUMS](SHA256SUMS) | SHA-256 checksums for every other file |

## Licence

Ceyhun Aksan (ceaksan) licenses the dataset and its documentation under
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode).
When sharing or adapting the material, credit the author, link to the licence
and indicate any changes.

## Citation

Ceyhun Aksan (ceaksan). Synthetic ecommerce notes with PII spans (Turkish and English). Version 1.0.2 (2026). [Dataset (all versions)](https://doi.org/10.5281/zenodo.24836986).

Version-specific DOIs are listed on the Zenodo record; v1.0.0: [10.5281/zenodo.24836987](https://doi.org/10.5281/zenodo.24836987).
