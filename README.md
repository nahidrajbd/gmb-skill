# Google Business Profile Manager (GBP / GMB) — AI Agent Skill

[![Version](https://img.shields.io/badge/version-1.0.1-blue.svg)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Compatibility](https://img.shields.io/badge/Agents-Antigravity%20%7C%20Claude%20%7C%20Cursor%20%7C%20Codex%20%7C%20Muse-brightgreen.svg)](#installation--setup)

An open-source skill that equips AI agents to audit, optimize, and manage **Google Business Profiles** (formerly **Google My Business** / **GMB**) for any business.

![Quick Audit demo: a physiotherapy clinic in Rajshahi improved from 55 to 66 out of 100 after approved fixes](assets/quick-audit-demo.svg)

*Real v1.0.1 Quick Audit result: a physiotherapy clinic in Rajshahi scored 55/100, then 66/100 after owner-approved fixes. Business name withheld.*

---

## ⚡ Quick Audit Preview

Give the agent just a **Business Name and City** — no lengthy questionnaire required. The agent inspects the public listing and generates an instant 100-point audit:

```markdown
# GBP Audit: Apex Physio Care — Seattle, WA
Overall Health Score: 54 / 100 (Grade C - Needs Work)

Pillar Breakdown:
- Core Profile & NAP:    16 / 25  (Hours conflict with website)
- Services & Catalog:    10 / 20  (Missing secondary categories)
- Media & Visuals:        6 / 15  (No uploads in last 90 days)
- Reviews & Reputation:  15 / 25  (3 recent reviews unanswered)
- Engagement & Posts:     7 / 15  (Stale post feed)

Top 5 High-Impact Fixes:
1. Add secondary categories: "Sports Medicine Clinic" & "Physical Therapy Clinic".
2. Fix weekend opening hours to match confirmed schedule.
3. Publish responses to 3 unanswered patient reviews.
4. Expand description from 90 to 650 characters using local neighborhood terms.
5. Upload 4 fresh on-site photos (exterior entrance + treatment rooms).
```

---

## 🛡️ Honest Expectations & Safety Up Front

- **No API Key Required**: Operates using publicly accessible listing details and information provided by the business owner.
- **Human in the Loop**: Read-only audits and content drafts are generated automatically; **no live public changes or posts are ever published without explicit owner approval**.
- **Zero Hallucination**: Never invents hours, pricing, staff names, or fake reviews.
- **Policy Compliant**: Follows Google Business Profile guidelines (no keyword stuffing, no fake locations).

---

## 📂 Repository Layout

```text
├── SKILL.md                          # Lean core skill router & operational guardrails
├── README.md                         # Documentation, visual preview & multi-agent setup
├── LICENSE                           # Open-source MIT license
├── CHANGELOG.md                      # Release notes and version history
├── .gitignore                        # Git ignore definitions
├── references/                       # Deep guidance loaded by the agent on demand
│   ├── audit-rubric.md               # 100-point scoring formula & grade tiers
│   ├── category-guide.md             # Primary vs. secondary category strategy
│   └── policy-guardrails.md          # Google content policies & approval safeguards
├── templates/                        # Ready-to-use business assets
│   ├── business-description.md       # 750-character fill-in template with character budget
│   ├── 30-day-posts-calendar.md      # 10-post monthly calendar with call-to-action buttons
│   ├── review-reply-bank.md          # Ready-to-use reply formulas (5-star, 4-star, 3-star, critical)
│   ├── photo-checklist.md            # Photo dimensions, shot list & upload frequency
│   └── categories-cheat-sheet.md     # Category pairings for clinics, shops, restaurants & trades
└── examples/
    └── sample-audit.md               # Complete sample 100-point audit report
```

---

## 🚀 Two-Tiered Flow

1. **Tier 1 — Quick Audit (Default Shortcut)**:
   - Provide just a **Name + City** (e.g., *"Audit Blue Harbor Bakery in Portland"*).
   - The agent finds the public listing, calculates the 100-point GBP Score, and surfaces the **Top 5 Fixes**.
2. **Tier 2 — Deep Management & Execution (On Demand)**:
   - Only when you ask to draft content or fix items does the agent ask for specific business details.
   - Generates optimized descriptions, monthly post schedules, and review response drafts from the `templates/` folder.

---

## 📦 Installation & Setup

### Google Antigravity
Clone or copy this repository into your user skills directory:
```bash
git clone https://github.com/nahidrajbd/gmb-skill.git ~/.gemini/antigravity/skills/google-business-profile-manager
```
*Antigravity automatically discovers the skill and activates it when you mention Google Business Profile, GMB, or Google My Business.*

### Claude / Claude Code
- **Claude Web / Desktop**: Zip this repository and upload it through the Skills/Instructions manager, or paste the content of `SKILL.md` into your Project Instructions.
- **Claude Code**: Clone into your project directory or reference `SKILL.md` in `.claude/skills/`.

### Muse

Muse (Meta's personal AI agent) discovers custom skills from the workspace skills folder. Install with one command:

```bash
git clone https://github.com/nahidrajbd/gmb-skill.git ~/workspace/custom-skills/google-business-profile-manager
```

Or copy this repository manually so that `SKILL.md` sits at `~/workspace/custom-skills/google-business-profile-manager/SKILL.md`, keeping the `references/` and `templates/` folders beside it.

No configuration or API key is needed. Once the folder is in place, just ask in chat:

- *"Audit [Business Name] in [City]"* and Muse runs the Tier 1 Quick Audit with the 100-point score.
- *"Draft a 30-day Google Posts calendar for [Business Name]"* and Muse loads the templates and prepares the content for your approval.

### Cursor & Codex
Add this repository to your project workspace or reference `SKILL.md` in your `.cursorrules` or system prompt.

---

## 💡 Example Prompts

- *"Audit [Business Name] in [City] and give me a 100-point health score with the top 5 fixes."*
- *"Suggest the best primary and secondary GMB categories for a dental clinic in Dallas."*
- *"Draft a 750-character Google Business Profile description for our boutique hotel."*
- *"Create a 30-day Google Posts calendar highlighting our seasonal spring promotion."*
- *"Draft professional responses for these two 2-star reviews without escalating publicly."*

---

## 🏷️ Suggested GitHub Topics

`google-business-profile`, `google-my-business`, `gmb`, `local-seo`, `ai-skill`, `claude-skill`, `antigravity-skill`, `seo-audit`

---

## License

This project is licensed under the [MIT License](LICENSE).
