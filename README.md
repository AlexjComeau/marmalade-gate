# Marmalade AI visibility gate

A pull request check that fails when a change makes your site worse for AI bots: robots.txt that now turns GPTBot
away, a CDN rule that blocks ClaudeBot, an llms.txt or sitemap that went missing, a home page that lost its text
without JavaScript, structured data that disappeared. It holds each run against a baseline file in your repo, so it
stops only on what got worse, never on what was already missing.

It runs [Marmalade](https://github.com/AlexjComeau/marmalade)'s free site audit. No key, no account, nothing paid.

## Use it

1. Write the baseline once, from your project folder, and commit it:

   ```bash
   pipx install marmalade-ai
   marmalade gate yoursite.com --save      # writes .marmalade-gate.json
   ```

2. Add `.github/workflows/ai-gate.yml`:

   ```yaml
   name: AI visibility gate
   on: pull_request
   permissions:
     contents: read
     pull-requests: write          # for the comment
   jobs:
     gate:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - uses: AlexjComeau/marmalade-gate@v1
           with:
             site: yoursite.com    # or the pull request's preview address
   ```

Each run posts one comment on the pull request and updates it after that, writes the same table to the run summary,
and fails the job when a check that passed in the baseline fails now.

## Check the preview, not production

The gate is most useful on the pull request's own preview deployment. Pass its address as `site`. A preview behind a
login (Vercel Deployment Protection, Netlify password protection) cannot be read by an AI bot either, so the gate
stops and says so; open the preview to the public, or check a staging address that is.

If your deploy step outputs the preview address, pass that output as `site`.

## In a Marmalade project

When the repo holds a Marmalade project with its answers (a [scheduled scan](https://github.com/AlexjComeau/marmalade/blob/main/docs/schedule.md)
commits them), the gate reads the last 30 days as well and also stops when visibility fell by more than the noise
band, or when more answers contradict `facts.md`. Point `directory` at the project folder if it is not the repo root.

## Inputs

| Input | Default | What it does |
| - | - | - |
| `site` | the site in `marmalade.toml` | the site to check |
| `directory` | `.` | the folder with `marmalade.toml` and the baseline |
| `baseline` | `.marmalade-gate.json` | the baseline file, relative to `directory` |
| `comment` | `true` | post the result on the pull request, one comment kept up to date |
| `fail` | `true` | fail the job when something got worse |
| `version` | latest | the `marmalade-ai` version to install |
| `github-token` | `github.token` | the token for the comment |

Outputs: `passed` (`true` or `false`) and `markdown` (the path of the result).

A pull request from a fork gets a read-only token, so the comment is skipped with a warning; the run summary and the
pass or fail still work.

## Updating the baseline

When a change is meant to stay (you dropped `llms.txt` on purpose), run `marmalade gate --save` in the pull request and
commit the new baseline with it. The diff shows the reviewer exactly what changed.

MIT licensed.
