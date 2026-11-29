# x12-remittance

Summarize a synthetic X12 835 remittance with [`@cosyte/x12`](https://github.com/cosyte/x12): the
payment and its trace number; the payer and payee; each claim with its status, amounts, and
adjustments; and a check that recomputes the 835's three balance equations with exact decimal
arithmetic.

It prints no value that identifies the patient, synthetic as it is: a claim is named by its position,
its patient control number and payer claim number are read into variables with their synthetic
values in comments, and the 835 itself is shown only as its segment IDs. The payer and the payee are
organizations, so they are named.

Libraries: [`@cosyte/x12`](https://github.com/cosyte/x12),
[`@cosyte/dates`](https://github.com/cosyte/dates),
[`@cosyte/synth`](https://github.com/cosyte/synth).

## Run it

```bash
npm install
npm start
```

Node 22 or later.

## Expected output

```text
Synthetic 835 from @cosyte/synth (seed 42), segments:
  ISA GS ST BPR TRN N1 N3 N4 REF N1 N3 N4 LX CLP NM1 NM1 DTM DTM SVC DTM CAS AMT SE GE IEA

Payment (BPR, TRN):
  amount                 1733.00 (credit)
  method                 ACH
  date                   2024-03-21
  trace                  6727115, originator 1563348988

Payer: PLACEHOLDER BENEFIT ADMIN (REF 2U SYN99074)
Payee: MOCK CARE ASSOCIATES (XX 5462419363)

Claim 1 (patient control number and payer claim number present)
  status                 1 (no bundled description)
  charged                1803.00
  paid                   1733.00
  patient responsibility 70.00
  claim adjustments      none
  line 1                 HC:99214:25, charged 1803.00, paid 1733.00
    adjustment           PR 1 70.00: Patient Responsibility, (no bundled description)

Provider-level adjustments (PLB): none

Balance (exact decimal arithmetic):
  balanced        claim 1 line 1: 1803.00 charged = 1733.00 paid + 70.00 adjusted
  balanced        claim 1: 1803.00 charged = 1733.00 paid + 70.00 adjusted
  balanced        payment: 1733.00 paid = 1733.00 paid on claims - 0.00 provider adjustments

Warnings (parse and 835 reader): 0
```

The same seed gives the same output on every run. In an adjustment line the group code says who
carries the amount (`PR`: the patient) and the reason code, a Claim Adjustment Reason Code (CARC),
says why.

## Test

```bash
npm test
```

The test runs `src/main.js` and checks the payment, claim status, amounts, adjustments, and balance
lines it prints against a fresh reading of the same 835, and that the output holds no patient name,
member ID, patient control number, or payer claim number, and no segment of the 835. It then splits the 835 into segments by
hand, without the library, and checks the typed reading against the raw `BPR`, `TRN`, `CLP`, and
`CAS` segments. Two more tests change the 835 before reading it. Raising `BPR-02` by 1.00 must
report the payment out of balance, and `get835` must warn `X12_835_REMIT_BALANCE_MISMATCH`. Adding a
10.00 provider-level take-back (`PLB`) and lowering `BPR-02` to match must still balance, which pins
the sign: a positive `PLB` amount reduces the payment.

## Integration tests

`npm test` also runs the fast integration tests, `test/integration/*.fast.test.js`. `npm run test:full`
runs every test, the seed sweeps in `test/integration/*.full.test.js` included, and fails unless the
helpers in `test/integration/support.js` are fully covered. They call the libraries' public APIs only,
on synthetic data.

- Synthetic 835, 837P, 837I and 837D interchanges from `@cosyte/synth` parse with no warning and
  serialize back to the same text.
- `deidentifyX12` from `@cosyte/deid` de-identifies each one. The output parses and round-trips with
  the same segments; the patient's and the subscriber's names and member IDs (`NM1` IL and QC), every
  street line and city, the patient control number, and a Social Security number are gone from it,
  the manifest, and the residual list; a ZIP code keeps at most three digits. A provider's or a
  payer's name is kept by design.
- A de-identified 835 still reads as the same payment and the same claims, with the same warnings.
- The full suite runs the same checks over 250 seeds of each transaction set.

## How it works

1. `generate835({ seed: 42 })` from `@cosyte/synth/x12` builds the remittance through `@cosyte/x12`'s
   own `build835`, which refuses an out-of-balance remit, and `serializeX12` turns it into wire text.
2. `parseX12` reads the interchange, and `get835(interchange.delimiters, transaction)` returns the
   typed 835: the `BPR` payment, the `TRN` trace, the payer and payee, each `CLP` claim with its `CAS`
   adjustments and `SVC` service lines, and any `PLB` provider-level adjustments. Every amount is an
   `X12Decimal`, never a float, and an amount the sender left out reads `undefined`, not zero.
3. The claim status (`CLP-02`) and each adjustment reason (`CAS`, a CARC) are codes. `@cosyte/x12`
   bundles both code lists without their description text, so `claim.claimStatusDescription` and
   `adjustment.reasonDescription` read `undefined`, and the starter prints
   `(no bundled description)`. To show descriptions, pass a table you hold to the lookups, for
   example `lookupCarc(code, { descriptions: yourTable })`. The names of the four group codes come
   from a short table in `src/remittance.js`, taken from `@cosyte/x12`'s documentation of
   `CLAIM_ADJUSTMENT_GROUP_CODES`: the package exports the codes, not their names.
4. `balanceChecks` recomputes the three equations with `X12Decimal` arithmetic:
   - service line: `SVC-02` charge = `SVC-03` payment + the line's adjustments
   - claim: `CLP-03` charge = `CLP-04` payment + every adjustment on the claim and its lines
   - payment: `BPR-02` = the sum of `CLP-04` - the sum of the `PLB` amounts

   An amount that did not decode makes its equation "not evaluable" instead of counting as zero.
   `get835` runs the same three equations and reports a failure on its `warnings`.
5. `src/main.js` exits 1 when an equation does not balance: a check you can keep in front of posting.

The code is in [`src/remittance.js`](src/remittance.js) and [`src/main.js`](src/main.js).

## Limits

- On the 0.1 line of `@cosyte/synth`, the 835 carries one claim with one service line, one
  patient-responsibility adjustment, and no provider-level adjustment, so the `PLB` term here is
  0.00. The test adds a `PLB` to exercise it.
- The synthetic 835 is built to exercise the reader, not to pass a trading partner's edits. For
  example it names `ACH` as the payment method without the bank routing elements that go with it, and
  the payer and payee share one address.
- The claim status and CARC lists `@cosyte/x12` bundles carry no description text, so every claim
  status and CARC prints as the code with "(no bundled description)". Remark codes (`LQ`, `MOA`), supplemental
  amounts (`AMT`), and service dates are on the model and are not printed.
- The balance check says whether the 835 adds up. It does not check the amounts against your contract
  or against the claim you sent.
- The output shows the 835's segment IDs, not its segments, and no patient name, member ID, or
  claim number, synthetic as they are. A production service should not write PHI to its logs either.

## Synthetic data

The 835 comes from `@cosyte/synth`, which draws every name, identifier, date, and amount from
reserved or fictional ranges: the NPIs fail their check digit on purpose and the ZIPs are `00000`.
It is not real patient data. Two tests change that synthetic 835 in memory; no fixture is committed.

## Versions

The `@cosyte/*` versions are set in [`package.json`](package.json). After changing one, run
`npm install` to refresh `package-lock.json`, then `npm test`.

Need it built, or hosted and run for you? [Talk to us](https://cosyte.com/integration-services?utm_source=github&utm_medium=readme&utm_campaign=evergreen&utm_content=examples).
