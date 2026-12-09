# FairStay — A fairer way to rent

## Problem and audience
Rental deposit disputes may arise when tenants and landlords disagree over pre-existing defects. Initial audience: students and young professionals renting in Harare, and small landlords. Demand and willingness to pay remain unvalidated.

## Evidence and alternatives
- [PropZone Zimbabwe: 2026 tenant deposit protection guide](https://www.propzone.co.zw/en/knowledge-base/landlord-tenant/moving-into-a-zimbabwe-rental-without-losing-your-deposit/) recommends a joint condition inspection and dated records.
- [Zim Estates tenant guide](https://www.zimestates.co.zw/tenants-guide) recommends photographs and landlord confirmation.
- [DepositGuard](https://apps.apple.com/us/app/depositguard-rental-checklist/id6834606515) and [DepositGO](https://apps.apple.com/us/app/depositgo-move-in-inspection/id6832457343) already offer similar evidence workflows. Global originality is not established. Hypothesis: a simple localized experience for small Zimbabwean landlords and tenants, including low-bandwidth access.

## Try it
1. Open Inspect and save fictional evidence for the bedroom (two rooms are prefilled).
2. Open Review & agree, check the confirmation and approve as the tenant, then confirm again and approve as the landlord.
3. Inspect again: sample evidence is locked against edits through the UI.
4. Open Compare, select Bedroom and drag the comparison slider. Flag the illustrated wall change for discussion.
5. Open Report to print or save a PDF via browser printing. Reset demo restores sample state.

## Limits
All room visuals are original SVG illustrations; no real photographs, camera access, real AI, signing, authentication, durable storage or cryptography. Evidence IDs and joint approvals are simulated and client-side state resets on refresh. The demonstration is not tamper-proof and neither proves authenticity nor guarantees deposit recovery. A production system would need trusted capture, independent party identities, original file retention, audit trails, data protection and manual dispute procedures. No AWS resources or backend used. The UI makes no decision about liability or lawful deductions.

## Customer validation
1. Describe your last rental deposit experience. How did you document the condition?
2. Would both parties agree to a joint inspection? What might prevent that?
3. Would the guided capture prompts and independent confirmations be practical?
4. How would you handle a disagreement, normal wear or suspected manipulated evidence?
5. Would you pay a small one-off inspection fee? Who should pay?

## Testing
17 JavaScript logic/render smoke checks passed, including incomplete approval rejection, dual approval, edit lock, comparison review and report rendering. Full browser, responsive visual inspection, and device tests were not performed.
