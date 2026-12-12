<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

## Vercel deployment

- Source repository is `mrbamarouf/first-advance-website`. The production branch is `main`.
- Production project is `first-advance-website` (`prj_xv944qk8cMRuTZgtt87LZzOnsqnJ`) in JBL Group (`jbl-group`, `team_r2MpG3kKV2eryacflgMG6drY`). Verify both IDs in the local ignored `.vercel/project.json` and in Vercel before deploying.
- Verify both production domains after a release: `https://first-advance.com` and `https://www.first-advance.com`.

Approved pushes to `main` use `.github/workflows/vercel-destination.yml` to publish to JBL Group. The workflow authenticates with short-lived GitHub OIDC credentials scoped to this project, repository, branch, and workflow. Keep credentials out of Git.

Use `[vercel-production-check]` in an approved push to `main` to test a production build without assigning domains. A manual run normally creates a preview. Keep the domain registrar and existing DNS records intact unless an approved domain change requires an update.
