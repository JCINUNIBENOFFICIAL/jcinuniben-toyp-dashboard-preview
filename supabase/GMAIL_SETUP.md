# Gmail API setup for JCIN UNIBEN TOYP

Outgoing platform email will use the official mailbox `jcinuniben@gmail.com`. OAuth credentials and refresh tokens must remain in Supabase Edge Function secrets and must never be placed in frontend code or committed to Git.

## Google Cloud configuration
1. Use an organization-owned Google Cloud project and enable Gmail API.
2. Configure OAuth consent and add authorized administrators as test users during development.
3. Create an OAuth 2.0 Web application client.
4. Request only `https://www.googleapis.com/auth/gmail.send` for outbound email.
5. Add the final Supabase OAuth callback URL as an authorized redirect URI.

## Supabase Edge Function secrets
Set these in Supabase Dashboard → Project Settings → Edge Functions → Secrets or with the Supabase CLI. Do not commit real values:
- `GMAIL_CLIENT_ID`
- `GMAIL_CLIENT_SECRET`
- `GMAIL_REFRESH_TOKEN` (after mailbox owner approves OAuth)
- `GMAIL_SENDER_EMAIL=jcinuniben@gmail.com`
- `GMAIL_TEST_RECIPIENTS` (comma-separated approved test recipients)
- Existing `SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `SUPABASE_SERVICE_ROLE_KEY`

## Functions
- `test-email`: fixed test message to an approved test recipient; requires admin authentication.
- `send-platform-email`: authenticated server-side email sender for platform workflows.

## Status and remaining work
Source is in this preview repository. These functions are not deployed. The OAuth authorization/callback, Supabase Auth invite/recovery link generation with Gmail delivery, the nominee campaign sender, and the migration of all Vercel API endpoints remain to be implemented and tested before production rollout.
