# Caregiver picker (12/17/26, Help Scout #128395) — in EISKids_Sandbox for 1.7.8

Request (Stephanie Wilson via Kelley): pick the Parent/Caregiver name from the client's family members instead of typing hard-to-spell names; still allow typing (daycare teacher).

- **Manage: SessionNote** (9), load branch, new lines 134-135: adds `familyMembers` (Client::familyMembers JSON array, looked up by `clientId`) to the page payload.
- Page: `deployed/sessionNote_20261217_caregiver_picker.html` = the 12/16 Signed Outside page + one add-on `<script>` that wraps populateForm, plus markup/CSS. Chips under the caregiver name fields; tap fills First (first word) / Last (the rest). Hidden on locked notes and when no familyMembers are sent (1.7.7 file).
- Loaded into Sandbox HTML row `sessionNote` 12/17/26 (101132 chars). Previous: 12/16 page, SHA256 d18d1f10…

No schema change: Family Members keep one Name field, so emails are untouched.

**Warning:** `src/` does NOT contain the 12/16 Signed Outside code (it was patched into the deployed file). `npm run build` from src drops that feature. Patch the latest `deployed/` file until src is caught up.
