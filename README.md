> [!NOTE]
> **Moved to `genesis-suite`.** Keep your current installation. For updates and new issues, use the maintained project. This repository preserves the previous version and its history.
>
> **[Open genesis-suite](../../../../genesis-suite/tree/codex/initial-release/modules/genesis-release-integrity)** · [Download this component only](../../../../genesis-suite/releases/download/standalone-2026.12/genesis-release-integrity.zip)

![Release Integrity](docs/cover.svg)

# Release Integrity

Before you share a code sample, check that **the files people receive match the files you reviewed**. Release Integrity records each chosen text file’s name, size and digital fingerprint.

**Node.js 20+ · Built-in modules only · MIT · No daemon or model account required**

[Why use it](#why-use-it) · [Quickstart](#quickstart) · [API and examples](#api-and-examples) · [Limits](#limits)

## Why use it

### Does the download match the reviewed copy?

Approve `README.md` and `index.cjs`, then compare a fresh download with that record. Both identical files pass. A one-character edit in `index.cjs` or an extra file in the submitted list makes the comparison fail.

- **Publish a reusable template** — Check the selected text for a private project name or an email address before it appears in a public example.
- **Investigate a download mismatch** — Compare a reader’s copy with the retained file list. File fingerprints help distinguish a content change from a missing file.

> [!TIP]
> Run `node examples/demo.cjs`. Find both paths in `manifest` and check that `ok` is true. The [tests](test/index.test.cjs) show what happens when a file changes.

You supply the full file list. Check the rest of the folder, history, archives and images separately, and review the text yourself for sensitive details.

## Quickstart

```sh
# Open a terminal inside the extracted project folder.
npm test
npm run demo
```

No dependency installation is needed. Tests use temporary synthetic data and do not contact customers, charge payments or call model providers.

## API and examples

Exports: **inspectRelease, verifyRelease**. See [the implementation](index.cjs), [runnable demo](examples/demo.cjs) and [complete input fixtures](test/index.test.cjs).

```js
const {inspectRelease,verifyRelease}=require('..');
const request={root:require('node:path').resolve(__dirname,'..'),files:['README.md','index.cjs']};
const reviewed=inspectRelease(request);
console.log(JSON.stringify(verifyRelease({...request,manifest:reviewed.manifest}),null,2));
```

The tests document valid contracts, stale evidence, missing fields and failure behavior. Synthetic fixtures demonstrate mechanics; their values are not measured product-performance results. Use only authorized inputs in a real workflow.

## How it connects

1. **Inventory files.**
2. **Screen content.**
3. **Verify consumer.**

Use this module independently or find it in the **Genesis Suite**. The suite connects planning, bounded workers, adaptation and evidence. Operational orchestration remains the responsibility of the host application.

## Limits

Heuristic screening is not a complete secret detector. Review content and history separately. Archives and binary assets require other tools.

Workflow memory and recorded lessons do not train model weights. No claim of doubled quality or 59–90% cost savings has been established by these fixtures. Paired accepted-task measurements are required before making a savings claim.

## Verification and contribution

Run `npm test` before proposing changes. Include a reproducer for a defect and preserve negative tests. GitHub Actions runs the same suite on Linux and Windows. The [MIT license](LICENSE) permits reuse and white-label adaptation; keep its copyright notice.
