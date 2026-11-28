# LibreSignLocal

**Offline-first eIDAS `PAdES` / `XAdES` signature verifier and structural zero-leak PDF redaction toolkit.**

LibreSignLocal enables citizens, NGOs, journalists, and public-interest teams to verify European qualified electronic signatures (`PAdES` / `XAdES` / Polish Trusted Profile & mSzafir outputs) and irreversibly redact sensitive fields in PDF documents—100% offline, deterministically, and without uploading confidential files to external SaaS services.

---

## Problem Statement

1. **Online-only / proprietary signature verification:** Checking whether a PDF or XML administrative decision carries a valid qualified `eIDAS` signature often pushes users toward opaque web portals or closed desktop viewers.
2. **Broken "visual box" PDF redaction:** Many users draw black rectangles over sensitive fields in PDFs, leaving underlying text streams, XMP metadata, incremental update history, or hidden form fields intact—resulting in severe personal data leaks (GDPR / RODO incidents).

## Core Capabilities (Planned)

- **Offline eIDAS Trust Store:** Syncs and pins signed European Commission **LOTL** (List of Trusted Lists) and national **TSL** XML snapshots locally, verifying X.509 certificate chains, QCStatements, and timestamp authorities (`RFC 3161`) air-gapped.
- **Deterministic `PAdES` & `XAdES` Verification:** Inspects CMS/PKCS#7 `ByteRange` coverage (detecting post-signature PDF shadow attacks and hidden incremental updates) and XMLDSig/XAdES transforms without trusting unverified visual annotations.
- **Structural Zero-Leak PDF Redaction:** Rewrites affected PDF content streams, removes orphaned font/glyph references, strips hidden annotations, flattens form widgets/XMP packets, and outputs a linearized clean PDF followed by a **post-redaction leak audit**.
- **Public-Interest First:** Zero cloud telemetry, zero external document transmission, zero AI/LLM inference in verification or redaction code.

## Planned CLI Usage

```bash
# Update offline EU LOTL / PL TSL trust snapshot (optional online step, verifiable offline thereafter)
libresignlocal trust sync --lotl-bundle ./trust-snapshot-2026-11.cbor

# Verify PAdES signature on a PDF and check for ByteRange shadow modifications
libresignlocal verify ./decision-signed.pdf --trust ./trust-snapshot-2026-11.cbor --json

# Structurally redact regions or matched patterns and audit zero remaining tokens
libresignlocal redact ./document.pdf --rules ./redaction-spec.json --out ./document-redacted.pdf --audit-leaks
```

## Roadmap & Milestones (NLnet NGI0 Restack Proposal)

- **M1 — Specification & Offline LOTL/TSL Trust Anchor:** RFC-001 specification, EU LOTL + national TSL XML signature verifier, and reproducible trust-bundle serialization.
- **M2 — Deterministic `PAdES` & `XAdES` Verifier Engine:** ASN.1/CMS `ByteRange` analyzer, incremental-update/shadow-attack detector, XAdES-BES/T/LT validation, and structured JSON/CLI verifier.
- **M3 — Structural Zero-Leak PDF Redactor & Leak Auditor:** True PDF object/content-stream glyph removal, XMP/trailer/incremental-history scrubbing, and deterministic post-redaction verification suite.
- **M4 — Packaging, Hardening & Documentation:** Cross-platform static CLI binaries (Linux/Windows/macOS), fuzzing against malformed PDFs/CMS blobs, and user/NGO documentation.

## Governance & Steward

- **Steward:** EPS AI FOUNDATION (NGO, KRS `0001241600`)
- **Architecture:** Strictly deterministic local verification and structural PDF rewriting (0% AI/LLM dependency).
- **License:** [Apache-2.0](./LICENSE)
