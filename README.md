# mitchellmeffert.com

Mitchell Meffert's personal portfolio site, live at <https://mitchellmeffert.com>. It is a single page
that presents his profile, experience, certifications, recommendations and a contact form; visitors are
employers, peers and the occasional consulting inquiry. It is a personal project, not a Roundhouse one.

**Status:** active. Content changes are occasional; Dependabot keeps the infrastructure dependencies
current every week.

**Where it runs:** AWS account `241654197557`, region `us-east-1`. Files are served from a private S3
bucket through CloudFront; the contact form is an AWS Lambda function that sends mail through Amazon SES.

## How it works

The website itself is plain static HTML, CSS and JavaScript at the repo root. There is no build step, no
framework and no package manager for the site. Third-party libraries are vendored (copied into the repo)
rather than loaded from a CDN:

- Bootstrap 5.3.8 (CSS only) in `css/bootstrap.min.css`
- Splide 4.1.4 (the recommendations carousel) in `js/splide-4.1.4.min.js` and `css/splide-4.1.4.min.css`
- Typed.js 2.1.0 (the typing effect in the header) in `js/typed-2.1.0.umd.js`
- Montserrat and Nunito web fonts in `fonts/`

The only outside script is Google reCAPTCHA Enterprise, which protects the contact form.

The AWS infrastructure is defined with the AWS CDK in TypeScript under `cdk/` (versions in
`cdk/package.json`). The CDK app is run with `tsc --noEmit` followed by `tsx` (see `cdk/cdk.json`).

```mermaid
flowchart LR
    V[Visitor] -->|https| CF[CloudFront<br/>+ URL-normalising function<br/>+ security headers]
    CF --> S3[(Private S3 bucket<br/>site files)]
    V -->|contact form POST| L[Lambda function URL<br/>contact-form]
    L -->|verify token| R[Google reCAPTCHA Enterprise]
    L -->|read API key| SM[Secrets Manager]
    L -->|send| SES[Amazon SES] --> M[Mitchell's inbox]
    GH[GitHub Actions<br/>push to main] -->|OIDC role| S3
    GH -->|invalidate| CF
```

### Main files and folders

| Path | What it is |
|------|------------|
| `index.html` | The whole site: every section, the meta tags and the JSON-LD structured data. |
| `404.html` | The branded "page not found" page CloudFront returns for missing paths. |
| `css/style.css` | The site's own styles. The other files in `css/` are vendored libraries. |
| `js/custom.js` | The site's own script: preloader, smooth scrolling, carousel and typing setup, and the contact form submit (it holds the Lambda function URL). |
| `fonts/` | Self-hosted web fonts and the Mobirise icon font. |
| `images/` | Photos, certification badges and recommendation portraits, each as JPG/PNG plus WebP. |
| `robots.txt`, `sitemap.xml` | Search-engine files. The deploy stamps the sitemap's `lastmod` date. |
| `cdk/app.ts` | Entry point of the CDK app: domain, GitHub repo, contact-form settings, AWS account and tags. |
| `cdk/lib/static-site-stack.ts` | The whole stack: S3 bucket, CloudFront distribution and function, security headers, certificate, DNS records, GitHub Actions role and the contact-form Lambda. |
| `cdk/lambda/contact-form/index.js` | The contact-form Lambda: validates input, checks reCAPTCHA, sends the email. |
| `cdk/cdk.context.json` | Cached Route 53 hosted-zone lookup, so `cdk synth` works without AWS access. |
| `.github/workflows/` | CI workflows (see Tests and CI). |
| `.planning/` | Planning notes and audits from the January 2026 modernisation (see Where to read more). |
| `CLAUDE.md` | Instructions for AI coding agents working in this repo. |
| `SECURITY.md` | How to report a vulnerability. |

## Setup

Prerequisites:

- For the site: any static web server. Python 3 is enough.
- For infrastructure work: Node.js (a current LTS release; the Lambda runs on Node.js 24), the AWS CLI,
  and an AWS profile named `personal` with access to account `241654197557`.

Run the site locally from the repo root:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

The contact form will not work from localhost: the Lambda only accepts requests from
`https://mitchellmeffert.com` and `https://www.mitchellmeffert.com`, and reCAPTCHA is registered for
the live domain.

Prepare the CDK project:

```bash
cd cdk
npm install
npm run synth     # builds the CloudFormation template; needs no AWS credentials
```

## Config and secrets

There is no `.env` file. Settings live in code, in GitHub, and in AWS:

| Setting | Where it lives |
|---------|----------------|
| Domain, subdomains, AWS account and region, GitHub repo name | `cdk/app.ts` |
| Contact-form sender and receiver address, reCAPTCHA project id, site key and score threshold | `cdk/app.ts`, passed to the Lambda as environment variables by the stack |
| reCAPTCHA Enterprise API key | AWS Secrets Manager, secret name `mitchellmeffert-website/recaptcha-api-key` (created by hand; the stack only reads it) |
| reCAPTCHA site key used by the browser | `index.html` (the `enterprise.js?render=` script tag) and `js/custom.js`. Site keys are public by design. |
| Contact-form Lambda URL used by the browser | `js/custom.js` (`endpoint`). Update it if the function is ever recreated; the current value is the `ContactFormUrl` stack output. |
| `AWS_ROLE_ARN` | GitHub Actions repository secret. Value: the `GitHubActionsRoleArn` stack output. Used by the deploy workflow. |
| `ADD_TO_PROJECT_PAT` | GitHub Actions repository secret: a personal access token used by the add-to-project workflow. |
| Content Security Policy and other security headers | `cdk/lib/static-site-stack.ts` (`cspDirectives` and the response headers policy) |

SES must have the `mitchellmeffert.com` domain identity verified in `us-east-1` for the form to send mail.

## Tests and CI

There is no automated test suite. Checks before shipping:

- Infrastructure: `cd cdk && npx tsc --noEmit` (type check) and `npm run diff` (with `AWS_PROFILE=personal`)
  to see what a deploy would change.
- Site: open it locally and look at it; for visual changes, compare screenshots before and after.

Workflows in `.github/workflows/`:

| Workflow | When it runs | What it does |
|----------|--------------|--------------|
| `deploy.yml` (Deploy to AWS) | Every push to `main`, or by hand | Signs in to AWS through OIDC, reads the bucket name and distribution id from the `mitchellmeffert-website-stack` outputs, stamps `sitemap.xml` with the date `index.html` last changed, syncs the repo root to S3 (skipping `.git`, `.github`, `.claude`, `.planning`, `cdk`, `CLAUDE.md`, `SECURITY.md`, `README.md` and the git config files), sets short cache times on HTML, CSS, JS and SEO files, removes any of those skipped paths from the bucket, and invalidates the CloudFront cache. |
| `dependabot-auto-merge.yml` | Pull requests opened by Dependabot | Turns on squash auto-merge for minor and patch updates. Major updates wait for a person. |
| `add-to-project.yml` | Issues opened, reopened or transferred | Adds the issue to Mitchell's GitHub project board. |

`.github/dependabot.yml` checks the `cdk/` npm packages every Monday and the GitHub Actions weekly.

## Deploy

- **Site content:** merge to `main`. The deploy workflow publishes it in a few minutes. There is no
  staging site.
- **Infrastructure** (anything in `cdk/`): deploy by hand from a machine with the `personal` profile:

  ```bash
  cd cdk
  npm install
  export AWS_PROFILE=personal
  npm run diff
  npm run deploy
  ```

  `npm run bootstrap` was needed once per account and region and has already been done. Merging CDK
  changes to `main` alone does not change the infrastructure.

## Gotchas and history

- **Every file at the repo root is published** unless `deploy.yml` excludes it. A new top-level file
  becomes a public URL on the site after the next deploy, unless it is added to the `--exclude` list and
  the clean-up step in `deploy.yml`, as `CLAUDE.md`, `SECURITY.md` and this README are.
- **Query strings are stripped** by the CloudFront function (it redirects `?anything` to the bare URL),
  so `?v=` cache-busting does nothing. That is why `css/style.css`, `js/custom.js`, `robots.txt` and
  `sitemap.xml` get a one-hour cache, and other files a one-year cache. Rename a file to bust its cache
  for good.
- **Redirects:** `www.mitchellmeffert.com` and `/index.html` both 301 to `https://mitchellmeffert.com/`
  (added 2026-01-25 and 2026-02-02 to fix Google Search Console indexing).
- **Missing pages return a real 404**: S3 answers 403 for unknown keys, and CloudFront maps both 403 and
  404 to `404.html` with status 404 (2026-06-11).
- **The deploy role only works from `main`**: the GitHub OIDC role trusts `refs/heads/main` alone, so the
  deploy workflow fails on any other branch by design.
- **Inline scripts are blocked** by the Content Security Policy. Put new JavaScript in a file under `js/`,
  and add any new third-party origin to `cspDirectives` in the stack, then deploy the CDK stack.
- **The contact-form Lambda is capped at 5 concurrent runs** to limit abuse of its public URL; it rejects
  over-long fields and low reCAPTCHA scores (below 0.5) before sending mail.
- **The S3 bucket keeps old versions for 90 days** and is retained if the stack is deleted.
- `images/blog/` is no longer used: the blog section was removed on 2026-11-15 because its links were dead.
- History in brief: the site started in June 2021 from the "Elvish" Bootstrap 4 template with a reCAPTCHA
  contact form. On 2025-12-26 the hosting moved to the self-contained CDK stack in `cdk/`. In January 2026 it was modernised: Bootstrap 5, jQuery removed, Splide carousel, accessibility
  and SEO work, and security headers. In July and August 2026 all fonts and scripts were self-hosted and the
  icon font was replaced with inline SVGs. In October 2026 the CDK app moved to TypeScript 7 run by `tsx`.
  On 2026-11-15 the copy was refocused on Mitchell's personal profile with a light consulting invitation.

## Where to read more

- `.planning/PROJECT.md` and `.planning/MILESTONES.md`: goals and the milestone history of the 2026
  modernisation.
- `.planning/codebase/`: notes on the architecture, structure, conventions, integrations and known
  concerns (written in January 2026; check them against the code).
- `.planning/milestones/` and `.planning/phases/`: the plans, research and verification for each phase.
- `SECURITY.md`: reporting a vulnerability.
- `CLAUDE.md`: the short version of this file for AI agents.
