# IP Assist intake form

Springboard Atlantic's online intake and award form for the NRC IRAP IP Assist program (Level 1 and Level 2).
It replaces the Jotform forms.

- Level 1: `https://springboard-atlantic.github.io/ip-assist-intake-form/?level=L1`
- Level 2 (also for Level 1 + 2): `https://springboard-atlantic.github.io/ip-assist-intake-form/?level=L2`

The IP Assist tracker adds `&ref=<company file id>` to the link in each intake email, so a submission is filed on the right company.

Submissions go to the `ip_assist_intake` table in Supabase. The page only holds a publishable key, and that key can add a submission but can't read, change or delete one. The tracker reads new submissions through the Supabase connector.

This page is generated from `ip-assist-tracker/intake-form/src` in the project files (`build.py`).
