# Value rules

These rules describe this dataset's values. They are unsuitable as authoritative validators for real data.

For UK postcodes, `<outward>` matches one of the four pipe-separated outward codes in the town row. London excludes SW1A. In an address, the street, building and neighbourhood each start with a different word after case and diacritic folding. A word may start at most six of the 200 streets in each language. Each language uses at least six split-address phrases, and each phrase appears in at most five notes.

Invoice, order, tracking and SKU references are unlabelled hard negatives. For each reference, remove its letters and separators and take the first six digits. Across both languages and all four categories, a prefix may appear in at most two notes.

Match the entire value using ASCII regular expressions. Angle brackets name a literal value from the selected geographic row. Phone matching removes spaces, parentheses, hyphens, dots and the leading plus. Email matching uses lowercase. Postcodes, NI numbers and passport prefixes use uppercase for validation. Case and Turkish diacritic transformations are recorded in the noise list. Component order matches space-separated component types, concatenated across both spans of a split address.

```text
TR_PHONE = (?:90|0)(?:5[0-9]{2}|<area>)[0-9]{7}
US_PHONE = <area>55501[0-9]{2}
UK_PHONE = (?:07700900|<drama_prefix>)[0-9]{3}
EMAIL = [a-z0-9]+\.[a-z0-9]+@(?:[a-z0-9-]+\.)*example\.(?:com|net|org)
TC = [1-9][0-9]{10}
SSN = 9[0-9]{2}-(?:0[1-9]|[1-4][0-9])-(?!0000)[0-9]{4}
NI = [DFIQUV]A(?: [0-9]{2}){3} [A-D]
TR_PASSPORT = U[0-9]{8}
US_PASSPORT = [1-9][0-9]{8}
UK_PASSPORT = [1-9][0-9]{8}
TR_POSTCODE = <plate>[0-9]{3}
US_POSTCODE = <zip_prefix>[0-9]{2}
UK_POSTCODE = <outward> [0-9][ABDEFGHJLNPQRSTUWXYZ]{2}
TR_ORDER = neighbourhood street house_number(?: building block floor unit)? district province(?: postcode)?
US_ORDER = (?:unit )?house_number street(?: unit)?(?: building block floor)? city state(?: postcode)?
UK_ORDER = (?:unit )?house_number street(?: unit)?(?: building block floor)? city(?: postcode)?
```

For T.C. kimlik, number digits from 1 to 11. Choose the first nine with a nonzero first digit. Compute d10 = (7 × (d1 + d3 + d5 + d7 + d9) − (d2 + d4 + d6 + d8)) modulo 10. Compute d11 = (d1 + ... + d10) modulo 10.

US SSNs start with 900 through 999. The middle group is 01 through 49, outside the ITIN ranges 50 through 65, 70 through 88, 90 through 92 and 94 through 99. The serial is 0001 through 9999. UK NI numbers start with one of D, F, I, Q, U or V, each excluded from issued prefixes. Every identifier has an explicit cue. Passport patterns cover selected numeric US/UK forms and the Turkish U series.

TR landlines use the province code. Mobiles use 505, 532 or 542. US phones use the city area code and a fictional 555 line. UK phones use the town's drama prefix, the national drama mobile block, or the generic drama range specified in the town row. Email handles combine folded given names and surnames with a sequence number.

TR postcodes start with the province's plate code. US ZIP codes use the city's three-digit prefix. UK outward codes are taken from the town row. Inward letters exclude C, I, K, M, O and V. A missing-postcode address omits the entire postcode. A US directional precedes the street name. Flat-first UK addresses have a line break before the town. Split addresses retain the component order with prose between the two spans.
