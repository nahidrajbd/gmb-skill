# Policy Guardrails & Compliance Rules

These operating guardrails protect the business listing from suspension, penalties, and reputational risk.

---

## 1. Zero Hallucination Standard
- Never guess business hours, suite numbers, prices, or staff names.
- If data is unconfirmed, present it as a recommendation or flag it as unverified.
- Clearly separate observed public listing data from recommendations.

## 2. Mandatory Human Approval Gate
- **Read-Only Inspection**: Free to perform without prior approval (analyzing public listings, rating scores, competitor data).
- **Drafting Content**: Free to perform without prior approval (preparing posts, descriptions, reply drafts).
- **Public Edits**: Require explicit confirmation before any data is published to live profiles.

## 3. Google Content Guidelines
- **No Keyword Stuffing**: The business name must match the legal business name and exterior signage. Do not append keywords or city names.
- **Review Integrity**: Never generate fake reviews, offer incentives for reviews, or impersonate clients.
- **Privacy First**: Never disclose private customer details, phone numbers, or order issues in public replies.
- **Image Standards**: Use original, authentic media. Avoid stock photography or heavily edited mockups that disguise the actual premises.

## 4. Integration Transparency
- If connected through an authorized integration or API, verify tool success responses before claiming an update succeeded.
- If running without an API connection, provide copy-paste ready text and clear navigation instructions for the owner to paste into Google Business Profile Manager.
