# Signed Outside App (12/16/26) — LIVE

Admins can finalize a Held note whose caregiver signed outside the app (paper/email).

- Script **SessionNote: Finalize Signed Outside** (live id 231): guards, stores the signed copy in `OutsideSignature`, sets `SessionNote::signedOutside{TS,By,Reason}`, then calls Seal If Complete.
- **SessionNote: Seal If Complete** (161): a `signedOutsideTS` value counts as the caregiver signature.
- **Manage: SessionNote** (9): sends an `outsideSignature` object to the page.
- **Manage: Document** (12): adds "Signed outside the app M/D/YYYY - signed copy attached" in the caregiver box and appends the signed copy (PDF pages, or an image fitted onto a US Letter page) before the VOID watermark.
- Page: `deployed/sessionNote_20261216_signed_outside.html` (HTML table row `sessionNote`, SHA256 d18d1f10…, 97500 chars, CR line endings).
