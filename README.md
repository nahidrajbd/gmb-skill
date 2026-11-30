# Google Business Profile Manager

A reusable skill for managing Google Business Profiles for **any business the user specifies**. It does not contain fixed business identity details.

## Install
- **Claude:** Upload the ZIP through Claude's Skills/customization interface, if supported, and enable it.
- **Muse or another agent:** Upload the ZIP or add the folder through its custom skills/instructions feature. If it only accepts text, paste `SKILL.md` into its agent instructions.

The exact menu names and supported formats may vary by product and version.

## Important
This is an instruction package, not a Google account connection. To inspect or edit a live listing, the agent also needs an authorized Google Business Profile integration or API connection with the required permissions. Without that connection, the agent can draft content and provide manual instructions, but must not claim to have changed a listing.

## Example first command
“Use the Google Business Profile Manager skill. I want to manage [Business Name] in [City]. Find my listing, run a read-only audit, and recommend improvements. Do not make changes yet.”
