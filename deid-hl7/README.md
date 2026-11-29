# deid-hl7

Run a synthetic HL7 v2 admit message through the Safe Harbor policy of
[`@cosyte/deid`](https://github.com/cosyte/deid) and print the value-free manifest: which identifier
categories it acted on, at which locus, and how, without a single value. It also lists the positions
the policy passed through without a rule, so you can see what it did not examine. Like every starter
here, it prints no value from the message: segment names, counts, the precision of each date and
codes, never a name, a number or a whole segment.

Libraries: [`@cosyte/deid`](https://github.com/cosyte/deid),
[`@cosyte/hl7`](https://github.com/cosyte/hl7), [`@cosyte/synth`](https://github.com/cosyte/synth).

## Run it

```bash
npm install
npm start
```

Node 22 or later. The Safe Harbor policy uses no key, so every run prints the same output.

## Expected output

```text
Synthetic ADT^A01 from @cosyte/synth (seed 12345), 4 segments.

Fields holding a value, per segment, before and after (Safe Harbor policy):
  MSH  10 -> 10
  EVN   2 -> 2
  PID   8 -> 5
  PV1   3 -> 3

Date precision, before and after:
  PID-7  day -> year
  MSH-7  time -> year
  EVN-2  time -> year

Manifest (value-free: locus, category, transform, disposition, code):
  MSH-7[0]     DATES        generalize   transformed  DEID_RESIDUAL_RETAINED
  EVN-2[0]     DATES        generalize   transformed  DEID_RESIDUAL_RETAINED
  PID-3[0]     MRN          redact       removed      DEID_CATEGORY_REMOVED
  PID-5        NAMES        redact       removed      DEID_CATEGORY_REMOVED
  PID-7        DATES        generalize   transformed  DEID_RESIDUAL_RETAINED
  PID-11[0]    GEOGRAPHIC   generalize   transformed  DEID_RESIDUAL_RETAINED
  PID-13       PHONE        redact       removed      DEID_CATEGORY_REMOVED
  PID-19       SSN          redact       removed      DEID_CATEGORY_REMOVED

Unexamined residuals (value-free: 20 positions passed through without a rule):
  MSH-1 MSH-2 MSH-3 MSH-4 MSH-5 MSH-6 MSH-9.1 MSH-9.2 MSH-10 MSH-11 MSH-12
  EVN-1
  PID-1 PID-3.4 PID-8
  PV1-1 PV1-2 PV1-3.1 PV1-3.2 PV1-3.3

Input identifiers checked: 7
Found in the de-identified message: 0
Found in the manifest: 0
Found in the residual list: 0
```

The five fields that still hold something in `PID` are its set ID, the year of birth, sex, and what
is left of the record number and the address. The medical record number in `PID-3` is removed, and its assigning authority
and type code stay. The
name, phone, and national identifier are removed too. The date of birth and the message and event
timestamps (`MSH-7`, `EVN-2`) keep only their year, and the address keeps only the Safe Harbor
three-digit ZIP (`000` for a restricted prefix). The unexamined residuals are the positions no rule
named, from the message control ID in `MSH-10` to the patient location in `PV1-3`: the policy passed
them through unchanged, and the list says where they are, never what they hold.

## Test

```bash
npm test
```

The test runs `src/main.js` and checks the manifest rows for the medical record number, name, date
of birth, phone, national identifier, and the two timestamps, and that the output holds no
identifier from the input and no segment of the message. It then de-identifies the message
again in process and checks that no identifier read from the input `PID` segment appears in the
output message, the manifest, or the residual list, and that each of the three dates keeps its year
and nothing finer.

## Integration tests

`npm test` also runs the fast integration tests, `test/integration/*.fast.test.js`. `npm run test:full`
runs every test, the seed sweeps in `test/integration/*.full.test.js` included, and fails unless the
helpers in `test/integration/support.js` are fully covered. They call the libraries' public APIs only,
on synthetic data.

- Every HL7 v2 message kind `@cosyte/synth` generates (ADT^A01, ADT^A04, ADT^A08, ORU^R01,
  ORM^O01, SIU^S12, VXU^V04) is de-identified under the Safe Harbor policy. The output parses back
  to itself with the same segments and the same `MSH-10`, and no PID identifier or order number
  (`ORC-2`, `ORC-3`, `OBR-2`, `OBR-3`) is left in it, in the manifest, or in the residual list.
- The policy blocks the placer and filler order numbers. Each blocked field is empty in the output.
- `MSH-7` and `PID-7` keep only their year, and `PID-7` is emptied when its year shows an age over
  89.
- The full suite runs the same checks over 250 seeds of every kind.

## How it works

1. `generateAdt({ seed: 12345, trigger: "A01" })` from `@cosyte/synth/hl7` builds the admit message
   through `@cosyte/hl7`'s own builder. The same seed gives the same bytes everywhere.
2. `parseHL7` from `@cosyte/hl7` parses it. `@cosyte/deid` locates identifiers structurally in that
   model (PID-5 is the patient name because the standard says so), not by pattern matching the text.
3. `deidentifyHl7(message)` from `@cosyte/deid/hl7` applies the built-in Safe Harbor policy and
   returns a new message, the manifest, and `unexaminedResiduals`: every value-bearing position the
   pass handed through without a rule, counted by locus. The input message is never changed.
4. The Safe Harbor policy needs no key. A surrogate computed from the medical record number would be
   derived from the patient's own identifier, which 45 CFR 164.514(c) does not allow as a
   re-identification code, so the policy removes the number. For surrogates that stay consistent
   across documents, pass these options from `@cosyte/deid` instead:
   `profileOptions(LIMITED_DATA_SET_PROFILE, createDeidContext({ key, patientId }))`. That profile
   also shifts dates by a keyed per-patient offset, and it does not claim Safe Harbor.
5. `src/main.js` ends with a check you can keep in your own pipeline: every identifier read from the
   input is searched for in the output, the manifest, and the residual list, and the process exits 1
   if one is found.

The code is in [`src/deid.js`](src/deid.js) and [`src/main.js`](src/main.js).

## Limits

- The output is transformed per the configured Safe Harbor policy. It is not certified as
  de-identified, and `@cosyte/deid` renders no Expert Determination.
- Free text in `OBX-5` and `NTE-3` and any Z-segment are blocked by default, not scrubbed.
- The manifest lists what the policy acted on, and the residual list what it passed through without
  a rule. Neither says whether a passed-through value identifies someone: here that covers the
  message control ID (`MSH-10`) and the patient location (`PV1-3`). Review the residual list against
  the positions your own policy must cover.

## Synthetic data

The message comes from `@cosyte/synth`, which draws every name, identifier, date, phone, and
address from reserved or fictional ranges. It is not real patient data.

## Versions

The `@cosyte/*` versions are set in [`package.json`](package.json). After changing one, run
`npm install` to refresh `package-lock.json`, then `npm test`.

Need it built, or hosted and run for you? [Talk to us](https://cosyte.com/integration-services?utm_source=github&utm_medium=readme&utm_campaign=evergreen&utm_content=examples).
