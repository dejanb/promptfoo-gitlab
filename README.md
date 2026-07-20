# promptfoo-gitlab

GitLab CI template for running [promptfoo](https://github.com/promptfoo/promptfoo) evaluations in merge request pipelines. The GitLab counterpart of [promptfoo-action](https://github.com/promptfoo/promptfoo-action) for GitHub Actions.

No custom container required — uses `node:24-alpine` and installs promptfoo at runtime.

## Features

- **Reusable template** — `include` + `extends` in your `.gitlab-ci.yml`
- **MR comments** — posts pass/fail summary to the merge request
- **JUnit artifacts** — results appear in GitLab's test report tab
- **Share links** — optional upload to [promptfoo.app](https://app.promptfoo.dev) for detailed results
- **Cache** — promptfoo cache persists across pipeline runs

## Quick start

Add to your `.gitlab-ci.yml`:

```yaml
include:
  - remote: 'https://raw.githubusercontent.com/dejanb/promptfoo-gitlab/main/gitlab-ci.yml'

stages:
  - eval

eval-my-skill:
  extends: .promptfoo-eval
  stage: eval
  variables:
    PROMPTFOO_CONFIG: evals/promptfooconfig.yaml
    PROMPTFOO_PASS_RATE_THRESHOLD: "90"
  artifacts:
    reports:
      junit: evals/ci-results.junit.xml
    when: always
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
      changes:
        - evals/**/*
    - if: $CI_PIPELINE_SOURCE == "schedule"
```

Provider authentication and repeat count belong in your `promptfooconfig.yaml`:

```yaml
providers:
  - id: vertex:gemini-2.5-pro
    config:
      projectId: "{{env.GOOGLE_CLOUD_PROJECT}}"
      credentials: "{{env.GCP_SA_KEY}}"

evaluateOptions:
  repeat: 3
```

## CI/CD variables

Set these in **Settings > CI/CD > Variables**:

| Variable | Required | Description |
|---|---|---|
| `PROMPTFOO_CONFIG` | Yes | Path to your `promptfooconfig.yaml` |
| `PROMPTFOO_PASS_RATE_THRESHOLD` | No | Minimum pass rate % (default: 100) |
| `PROMPTFOO_VERSION` | No | promptfoo version to install (default: latest) |
| `PROMPTFOO_SHARE` | No | Set to `"true"` to upload results to promptfoo.app |
| `GITLAB_TOKEN` | No | Project access token for MR comment posting |
| `PROMPTFOO_CURL_INSECURE` | No | Set to `"true"` for self-signed/internal CA certificates |

Provider API keys (`GCP_SA_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, etc.) are set as CI/CD variables and referenced in `promptfooconfig.yaml` via `{{env.VAR}}`.

## How it works

The `.promptfoo-eval` hidden job:

1. Installs promptfoo on a lightweight `node:24-alpine` image
2. Runs `promptfoo eval` with your config
3. Outputs JUnit XML for GitLab's test report tab
4. Posts a summary comment to the MR (if `GITLAB_TOKEN` is set)
5. Optionally uploads results to promptfoo.app for a shareable link

## Related

- [promptfoo](https://github.com/promptfoo/promptfoo) — LLM evaluation framework
- [promptfoo-action](https://github.com/promptfoo/promptfoo-action) — GitHub Actions integration

## License

MIT
