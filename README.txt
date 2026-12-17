NEXORA — Supabase-connected build

1. Supabase Dashboard > SQL Editor > New query.
2. Open and copy all of supabase/nexora_setup.sql, paste it into SQL Editor, and click Run.
3. Supabase Authentication > URL Configuration:
   Site URL = your real Vercel URL (e.g. https://nexora-....vercel.app)
   Redirect URLs = same URL followed by /**
4. This static HTML app uses the Supabase project URL and publishable key configured in index.html.
5. Upload the CONTENTS of this folder (index.html, assets/, materials/, supabase/) to the GitHub repository root. Do not upload the ZIP file itself.
6. Vercel will redeploy automatically after the GitHub commit.

Features wired: email/password auth, cloud progress/profile sync, XP leaderboard, avatar upload to Supabase Storage.

Important:
- Never put a Supabase secret/service_role key in browser code or GitHub.
- The app retains its existing student email domain restriction (@student.humanities.mn).
- Student progress can be edited by its owner; public leaderboard rows are readable by authenticated users.
- Guest progress remains local to that browser and is not included in the shared leaderboard.
