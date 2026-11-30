# Google Business Profile Manager — AI Agent Skill

An open-source skill specification that equips AI agents to manage, audit, and optimize Google Business Profiles (GBP) for any business with local SEO best practices and strict policy safeguards.

Compatible with **Google Antigravity**, **Claude Code**, **Cursor**, **Codex**, and other modern AI agent environments.

---

## Highlights

- **Universal & Business-Neutral**: Operates without pre-baked business assumptions. Dynamically adapts to any business name, category, or locale provided by the user.
- **Accuracy First**: Strictly prohibits inventing business facts, pricing, opening hours, fake reviews, or competitor data.
- **Explicit Approval Gates**: Enforces a read-only default. All public profile edits, posts, media updates, and review responses require explicit user confirmation.
- **Local SEO & Category Intelligence**: Researches local search intent, identifies proper primary and secondary categories, and optimizes business descriptions without keyword stuffing.
- **Actionable Audit Framework**: Formats audit results into prioritized matrices (High, Medium, Low impact) for clear client reporting.

---

## Repository Structure

```text
├── SKILL.md             # Core agent skill instructions and operational rules
├── README.md            # Documentation and multi-agent setup guide
├── .gitignore           # Standard repository ignore definitions
└── examples/            # Reference workflows and output templates
    └── sample-audit.md  # Example audit output report
```

---

## Installation & Setup

### 1. Google Antigravity

Clone or copy this repository into your user skills directory:

```bash
# Clone directly into Antigravity's skill path
git clone https://github.com/nahidrajbd/gmb-skill.git ~/.gemini/antigravity/skills/google-business-profile-manager
```

The skill will be auto-discovered by Antigravity and invoked whenever you ask to manage, audit, or optimize a Google Business Profile.

### 2. Claude & Claude Code

- **Claude Desktop / Web**: Zip this folder and upload it through the Skills/Custom instructions manager, or paste the content of `SKILL.md` into your Project / Agent system instructions.
- **Claude Code**: Reference this directory in your project rules or copy `SKILL.md` into your project's `.claude/skills/` directory.

### 3. Cursor & Codex

Add a reference to `SKILL.md` within `.cursorrules`, `.agent/skills/`, or your workspace system prompt.

---

## Core Operational Workflow

1. **Identification**: Identify the business, address/service area, primary offering, and target audience before suggesting actions.
2. **Inspection / Read-Only Audit**: Check the existing listing and compare it against local category standards and competitors.
3. **Prioritized Recommendations**:
   - **High Priority**: Incorrect NAP (Name, Address, Phone), wrong primary category, suspension risk.
   - **Medium Priority**: Incomplete service menus, weak description, missing attributes, unanswered reviews.
   - **Low Priority**: Google Posts planning, additional photos, minor copy enhancements.
4. **Approval Gate**: Review all proposed modifications with the user before applying or publishing.

---

## Example Prompts

- *"Run a complete audit for [Business Name] in [City] and recommend high-impact local SEO improvements."*
- *"Suggest the best primary and secondary Google Business Profile categories for a residential plumbing contractor in Austin, TX."*
- *"Draft a 14-day Google Posts content calendar highlighting our seasonal spring promotion."*
- *"Review these 3 customer reviews and prepare professional response drafts for my approval."*
- *"Rewrite my business description to improve local relevance without keyword stuffing."*

---

## License

This project is open-source under the MIT License. See [LICENSE](LICENSE) for details.
