```md
# SoftwareSeva Templates

Reusable project templates for starting SoftwareSeva applications quickly and consistently.

## Templates

```text
templates/
  cloudflare-hono-api/
  react-shadcn-dashboard/
  flutter-cupertino-app/
  fullstack-cloudflare-react/
  fullstack-flutter-cloudflare/
```

## Goals

- Start projects with good defaults
- Avoid repeating setup work
- Keep architecture consistent
- Include Codex instructions from day one
- Include package policy and design guidance

## Each template should include

```text
AGENTS.md
DESIGN_SYSTEM.md
PACKAGE_POLICY.md
README.md
.env.example
.github/workflows/check.yml
```

## Usage

Clone the repository:

```bash
git clone https://github.com/softwareseva/templates.git
```

Copy a template:

```bash
cp -R templates/cloudflare-hono-api ../my-new-api
```

Then initialize your new repo:

```bash
cd ../my-new-api
git init
npm install
```

## Template principles

- Latest stable dependencies
- TypeScript strict mode where applicable
- Small, readable folder structure
- Clear scripts for `dev`, `check`, `test`, and `build`
- Codex-ready instructions

## License

MIT