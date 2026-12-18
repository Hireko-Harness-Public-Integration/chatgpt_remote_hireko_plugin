# Hireko: listing

**Name:** Hireko
**Category:** Productivity (must be one of the directory's categories; it matches `extensions.com.openai.interface.category` in `plugin.json`)
**Short description:** Create AI interview links, check interview links, search jobs and read candidate match scores in Hireko, as your signed-in recruiter account.

## Tools

| Tool | What it does |
|---|---|
| `create_interview_link` | Creates a job and an AI screening/interview link, after the recruiter approves the draft. |
| `get_interview_link` | Looks up an existing interview link by its job group ID. |
| `search_jobs` | Finds jobs in your company's Hireko account by skills. |
| `search_jobs_by_title` | Finds jobs in your company's Hireko account by job title. |
| `get_search_score` | Reads candidate match scores and assessment results for a job. |
| `generate_interview_questions` | Drafts interview questions for skills or a role, without creating anything. |
| `health` | Checks that Hireko is reachable. |

Every call runs as the signed-in recruiter, inside that recruiter's company only.

**Privacy policy:** https://hireko.ai/privacy
