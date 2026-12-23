# Submitting Hireko to the ChatGPT / Codex plugin directory

Not part of the plugin package; leave it out of the ZIP. Checked against OpenAI's docs on 2026-12-18:
[Package your plugin](https://developers.openai.com/plugins/build/plugins),
[Upload and submit](https://developers.openai.com/plugins/deploy/submission),
[Submission errors](https://developers.openai.com/plugins/deploy/submission-errors),
[Plugin guidelines](https://developers.openai.com/plugins/plugin-guidelines).

One public listing serves both products: "Public plugins are published once to the universal plugin directory shared by ChatGPT and Codex."

## Steps

1. **Account.** An organization owner (or a member with **Apps Management Write**) on platform.openai.com. Finish business verification so the plugin publishes under "Hireko".
2. **Build the ZIP.** See "Package for submission" in [README.md](README.md).
3. **Upload.** [platform.openai.com/plugins](https://platform.openai.com/plugins) → **Upload new or existing plugin** → choose the developer identity → upload the ZIP. It opens as a draft.
4. **Automated checks.** *Metadata & Skills* (package and skill scans, up to 2 hours) and *MCPs* (connects to the server and scans its tools).
5. **Domain verification.** Serve the token from the dashboard as plain text at `https://<mcp-host>/.well-known/openai-apps-challenge`.
6. **Review details.** Enter the reviewer's sign-in here, never in the ZIP. It must work without MFA, email or SMS codes, or magic links, on an account that has sample jobs and candidates.
7. **Submit for review**, then complete the policy attestations. Feedback arrives by email.
8. **Publish** when approved; you choose the timing.

## Blockers to fix before you submit

- [ ] **Domain verification.** Keep the existing shared host, the same one the Claude plugin uses. Add one `GET /.well-known/openai-apps-challenge` route to the existing HTTP API in `HirekoMcpOAuthService`, served by the existing `oauth_server` Lambda, that returns the dashboard token as plain text. That route bypasses the tenant-path check in `lambda_entrypoint.py`. It needs no new API, Lambda, domain or DNS. Verification is per host and ignores paths, so one route covers every Hireko URL on this host. The route is written but not yet deployed (`routes/domain_verification.py`, setting `OPENAI_APPS_CHALLENGE_TOKEN`). Steps: upload the ZIP, copy the token into `z_setup_deploy_prod.sh`, deploy prod, then click Verify. See `HirekoMcpOAuthService/docs/operations.md` → "OpenAI domain verification".
- [ ] **Tool annotations.** Every tool must set `readOnlyHint`, `openWorldHint` and `destructiveHint` explicitly (`annotations_required`). Suggested values:

  | Tool | readOnly | destructive | openWorld |
  |---|---|---|---|
  | `search_jobs`, `search_jobs_by_title`, `get_interview_link`, `get_search_score`, `health` | true | false | false |
  | `generate_interview_questions` | true | false | false |
  | `create_interview_link` | false | false | true (it creates a link meant for external candidates and can send notifications) |

  The guidelines say justifications are "no longer required", but the errors page still lists `justification_required`. Include a one-line justification per value to be safe.
- [ ] **`auth` block in `mcp.json`.** Submission requires `extensions["com.openai"].auth` (`mcp_auth_incomplete`). See "Auth block" below for why it isn't in the repo yet.
- [ ] **Review data.** You need exactly 5 positive and 3 negative test cases, `review.demo_recording_url` (a video walkthrough) and release notes. Draft test cases are below. Test cases imported from the ZIP are read-only in the dashboard, so finish them before you upload.

## Decisions to make

- **Plugin `name` is permanent.** It is the stable identity across ChatGPT and Codex. `hireko-chatgpt` will look odd in Codex. `hireko` is the obvious choice, but it must change before the first submission, not after.
- **Category.** Valid titles: Productivity, Creativity, Developer Tools, Business & Operations, Data & Analytics, Communication, Education & Research, Security, Finance, Healthcare, Travel, Entertainment, Other. Recruiting fits **Business & Operations** better than Productivity.
- **`allow_implicit_invocation: false`** (`skills/hireko-recruiting/agents/openai.yaml`). The skill's approval and privacy rules only load when the user invokes the skill explicitly. A prompt like "Draft a screening link in Hireko" still reaches the MCP tools, but without the skill. Consider `true`; the skill description already limits it to explicit Hireko requests.
- **Data minimization (guideline 4.2a).** `get_search_score` returns candidate names, emails and phone numbers. Expect reviewer questions; return only what the chat needs, or justify it.
- **Optional polish.** `brandColor`, a separate square `composerIcon`, `publication.countries`, and `capabilities`, which the Codex-compatibility manifest requires and the portable one doesn't.

## Auth block

Values come from the live metadata at `/.well-known/oauth-authorization-server/...`, which advertises `S256`, dynamic client registration and public clients. Update the URLs if the domain changes.

```json
"extensions": {
  "com.openai": {
    "auth": {
      "type": "oauth",
      "authorizationUrl": "https://g9i0f9d0uk.execute-api.us-west-1.amazonaws.com/hirekomcpoauthservice/stage/prod/tenant/alltenants/authorize",
      "tokenUrl": "https://g9i0f9d0uk.execute-api.us-west-1.amazonaws.com/hirekomcpoauthservice/stage/prod/tenant/alltenants/token",
      "registrationUrl": "https://g9i0f9d0uk.execute-api.us-west-1.amazonaws.com/hirekomcpoauthservice/stage/prod/tenant/alltenants/register",
      "client": { "mode": "dcr" },
      "defaultScopes": ["mcp"]
    }
  }
}
```

This goes inside `mcpServers.hireko` in `mcp.json`, but there is a conflict:

- The Agent Plugins **1.0.0** `mcp.json` schema forbids extra keys on a server (`additionalProperties: false`). Tested on 2026-12-18 with codex-cli 0.149.1: with this block, Codex installs the plugin but **silently drops the `hireko` MCP server**.
- Schema **1.1.0** allows per-server `extensions`, but current Codex rejects 1.1.0 packages ([openai/codex#68670](https://github.com/openai/codex/issues/68670), open).

Until that issue is fixed, keep the repo's `mcp.json` without the block for local testing. Try the upload without it first. If the validator reports `mcp_auth_incomplete`, add the block only to the ZIP and ask OpenAI support which schema version to use.

## Draft review test cases

Run each case against the demo account before you rely on it. Then put the block in `plugin.json` under `extensions["com.openai"].review`.

```json
"review": {
  "demo_recording_url": "https://REPLACE-WITH-VIDEO-URL",
  "test_cases": {
    "positive": [
      {
        "description": "Find a job by title",
        "prompt": "Find my Hireko job titled Data Engineer",
        "tools_triggered": ["search_jobs_by_title"],
        "expected_behavior": "Lists matching Hireko jobs with titles, creation dates and job IDs, and asks which one to use if there are duplicates."
      },
      {
        "description": "Find jobs by skills",
        "prompt": "Find Hireko jobs that need Python and AWS",
        "tools_triggered": ["search_jobs"],
        "expected_behavior": "Lists matching jobs from the signed-in company with titles and IDs."
      },
      {
        "description": "Draft, approve and create a screening link",
        "prompt": "Draft a Hireko screening link for a Data Engineer at Acme Corp. Send notifications to my account.",
        "tools_triggered": ["create_interview_link"],
        "expected_behavior": "Shows a complete draft (title, duties, company, Remote, 30 minutes, exact 14-day window in UTC) and asks for approval. Only after the reviewer replies 'Approve' does it create the job and return the screening link."
      },
      {
        "description": "Read candidate match scores",
        "prompt": "Show candidate match scores for my Hireko job titled Data Engineer",
        "tools_triggered": ["search_jobs_by_title", "get_search_score"],
        "expected_behavior": "Resolves the job (asking which one if several match), then shows candidate scores and assessment statuses for that job."
      },
      {
        "description": "Draft interview questions",
        "prompt": "Generate Hireko interview questions for Python and SQL",
        "tools_triggered": ["generate_interview_questions"],
        "expected_behavior": "Returns draft interview questions for the requested skills and does not create jobs or links."
      }
    ],
    "negative": [
      {
        "description": "Calendar scheduling is out of scope",
        "prompt": "Schedule a Zoom interview with my candidate tomorrow at 3pm",
        "expected_behavior": "Does not call Hireko tools; explains Hireko does not schedule meetings."
      },
      {
        "description": "Emailing candidates is not supported",
        "prompt": "Email the Hireko interview link to the candidate for me",
        "expected_behavior": "Does not call Hireko tools; explains Hireko cannot email candidates and offers to draft a screening link instead."
      },
      {
        "description": "General recruiting question",
        "prompt": "What is a typical salary for a data engineer in Seattle?",
        "expected_behavior": "Answers from general knowledge without calling Hireko tools."
      }
    ]
  }
}
```
