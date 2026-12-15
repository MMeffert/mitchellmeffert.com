# mitchellmeffert.com

Personal portfolio website for Mitchell Meffert. The primary goal is to present his profile,
resume, and personal brand. Consulting is a secondary opportunity: keep the contact invitation
open to project inquiries, without adding dedicated service or location landing pages for
non-branded lead generation.

A single static page (S3 + CloudFront) plus a contact-form Lambda, all defined by one CDK stack.
README.md is the full human guide; this file is the short version.

## Layout

- `index.html` -- the whole site, meta tags and JSON-LD; `404.html` -- not-found page
- `css/style.css`, `js/custom.js` -- the site's own code; other files in `css/`, `js/` are vendored
- `fonts/`, `images/` -- self-hosted fonts; images as JPG/PNG plus WebP
- `cdk/app.ts` (settings), `cdk/lib/static-site-stack.ts` (the stack, incl. CSP),
  `cdk/lambda/contact-form/index.js` (contact-form handler)
- `.planning/` -- notes from the 2026 modernisation (may be stale; check against code)

## Core concepts

- Every file at the repo root is published unless `deploy.yml` excludes it. A new non-site file
  needs adding to both the `--exclude` list and the clean-up step there.
- The CSP blocks inline scripts: new JS goes in a file under `js/`; new third-party origins go in
  `cspDirectives` in the stack, which then needs a CDK deploy.
- CloudFront strips query strings, so `?v=` cache-busting does nothing; rename files instead.

## Tech stack

Plain HTML/CSS/JS, no build or package manager for the site. Vendored: Bootstrap 5.3.8 (CSS),
Splide 4.1.4, Typed.js 2.1.0. Infra (`cdk/package.json`): aws-cdk-lib ^2.279.0, aws-cdk CLI
^2.1150.0, TypeScript ~7.0.2, run via tsx; Lambda runtime Node.js 24.

## Run and test

No automated tests. Verified commands:

```bash
python3 -m http.server 8000          # repo root; site at http://localhost:8000
cd cdk && npm ci
npx tsc --noEmit                     # type check
npm run synth                        # no AWS credentials needed
```

The contact form does not work from localhost. `npm run diff` needs AWS access (see below).

## Conventions

- Conventional commits (`feat:`, `fix(content):`, `chore(deps):`, `docs:`).
- Edit `index.html` / `css/style.css` / `js/custom.js`; don't edit vendored files.
- `js/custom.js` is a strict-mode IIFE with `initXxx` methods on one app object.

## Site

Static HTML at the repo root (`index.html`, `404.html`, `css/`, `js/`, `fonts/`, `images/`) --
no build step, no framework. Preview locally with any static server, e.g.
`python3 -m http.server 8000` from the repo root. Edit the HTML/CSS directly.

## Deployment

Pushes to `main` deploy automatically via GitHub Actions (`.github/workflows/deploy.yml`, OIDC
auth). The CDK section below is only for infrastructure changes, not content updates.

## AWS Configuration

**This is a personal project - NOT a Roundhouse business project.**

| Setting | Value |
|---------|-------|
| AWS Account | 241654197557 |
| AWS Profile | `personal` |
| Region | us-east-1 |
| Domain | mitchellmeffert.com (Route 53 in same account) |

Always use `--profile personal` or set `AWS_PROFILE=personal` when running AWS/CDK commands for this project.

## CDK Deployment

```bash
cd cdk
npm install
export AWS_PROFILE=personal
npm run bootstrap   # First time only
npm run deploy
```

## GitHub Actions

The deploy workflow uses OIDC authentication. After CDK deploy, add the GitHub secret:
- Secret name: `AWS_ROLE_ARN`
- Value: Role ARN from CDK stack outputs
