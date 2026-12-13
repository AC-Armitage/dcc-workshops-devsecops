# Group 6 — DevSecOps Assignment Report

**Authors:** Abderrahim Chabir, Soufian Mouaddine, Ahmed Hourri

**Instructor:** Kouissi Mohamed

**Programme:** Master DevOps and Cloud Computing, Université Abdelmalek Essaâdi

**Repository:** [Workshops-DevSecOps on GitLab](https://gitlab.com/fpl-m-devsecops/workshops-devsecops)

## 1. Project and assignment scope

This project applies source code analysis, dependency analysis, dynamic application testing, container security scanning and Wazuh monitoring to Broken Crystals, an intentionally vulnerable application. Its backend uses TypeScript, NestJS and Fastify; its frontend uses React and Vite. PostgreSQL stores application data, and Keycloak provides identity services. REST, GraphQL, gRPC and MCP endpoints provide several analysis surfaces.

The assignments require CI/CD integration, interpretation of findings, remediation and a short report supported by screenshots. This report documents the current GitLab project. Results from the previous repository are not reused.

### Technology choices

| Assignment reference | Technology used | Application to the assignment |
| --- | --- | --- |
| GitHub and pull requests | GitLab and merge requests | Source history, workshop branches, review and integration |
| GitHub Actions or Jenkins | GitLab CI/CD and GitLab Runners | Container-based analysis, builds, deployment and retained reports |
| Dependabot | Renovate | CI dry run plus a Kubernetes CronJob that creates dependency update merge requests |
| Maven dependency project | npm manifests and lockfiles | Backend and frontend dependency analysis |
| SonarQube and Semgrep | SonarQube and Semgrep, plus Gitleaks | Source analysis and complementary secret detection |
| OWASP Dependency-Check | OWASP Dependency-Check | Dependency vulnerability reports in HTML and JSON |
| OWASP ZAP | ZAP baseline and manual full scan | Passive testing after development deployment; optional active scan |
| Trivy | Trivy image, configuration, secret and gate jobs on `test` | Container and infrastructure security analysis |
| Wazuh or another SIEM | Wazuh 4.14.10 in Docker Compose | Three node agents, host-event monitoring and MITRE ATT&CK analysis |

Workshop work is grouped in one GitLab repository, using `workshop2-G6`, `workshop3-G6`, `workshop4-G6` and `workshop5-G6` branches rather than separate GitHub repositories.

### Evidence scope

Current execution evidence comes from [pipeline #31](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/pipelines/3114908765), run on **25 November 2026**, branch **`test`**, commit **`123149ea`**, after the Renovate update. Tests, image build, development deployment and image report generation succeeded. The Trivy gate failed with failure allowed. An initial manual active ZAP attempt was interrupted by a Kubernetes node disruption; a subsequent run completed and uploaded its reports, as shown in the supplied screenshots.

The dependency comparison uses [pipeline #29](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/pipelines/3034880765), commit `35a8aed4`, as the pre-update baseline from this same repository. Its report was inspected before expiry; it is now unavailable at the original artifact URL. No results from the old repository are reused.

The results describe the recorded pipeline commits and the monitoring tests performed on 25 November 2026. Pipeline links identify their exact execution context; screenshots preserve the report summaries. Security findings are retained deliberately for the workshop, with scanner findings distinguished from confirmed exploitation.

## 2. Infrastructure and deployment architecture

The infrastructure from the earlier project is retained, as confirmed by the project owner. Environment names, hostnames, registry paths and pipeline behaviour below follow the current repository configuration.

| Machine or service  | Role                                                                   | Network / hosting                                   |
| ------------------- | ---------------------------------------------------------------------- | --------------------------------------------------- |
| GitLab.com          | Repository, merge requests, CI/CD and container registry               | Hosted service                                      |
| `rain`              | GitLab Runner, SonarQube, Wazuh and the two local k3s VMs | Home server; LAN `192.168.1.200`, VPN `10.100.0.10`                    |
| `bastion`           | VPN entry point                                                        | Oracle Cloud; VPN `10.100.0.1`                      |
| `k3server`          | k3s control plane, amd64                                               | VM on `rain`; VPN `10.100.0.100` |
| `k3agent`           | k3s worker, amd64                                                      | VM on `rain`; VPN `10.100.0.101` |
| `k3s-agent-region2` | k3s worker, arm64                                                      | Oracle Cloud; `10.1.0.92`, VPN `10.100.0.103`       |

![Infrastructure flowchart](./icons/infrastructure-flowchart.png)

<details>
<summary>Editable Mermaid source</summary>

```mermaid
flowchart TB
  Laptop["Development laptop"]
  GitLab@{ img: "./icons/gitlab.svg", label: "GitLab repository and CI/CD", pos: "b", w: 48, h: 48, constraint: "on" }
  Registry["GitLab Container Registry"]
  subgraph Home["Home server · rain"]
    Runner["GitLab Runner"]
    Sonar@{ img: "./icons/sonarqube.svg", label: "SonarQube", pos: "b", w: 48, h: 48, constraint: "on" }
    Control@{ img: "./icons/k3s.svg", label: "k3server · amd64 control plane", pos: "b", w: 48, h: 48, constraint: "on" }
    Local["k3agent · amd64 worker"]
  end
  subgraph OCI["Oracle Cloud Infrastructure"]
    VPN@{ img: "./icons/oracle.svg", label: "VPN bastion", pos: "b", w: 48, h: 48, constraint: "on" }
    Cloud@{ img: "./icons/linux.svg", label: "Oracle Linux · arm64 worker", pos: "b", w: 48, h: 48, constraint: "on" }
  end
  Laptop -->|Git workflow| GitLab
  GitLab -->|CI jobs| Runner
  Runner -->|code analysis| Sonar
  Runner -->|publish image| Registry
  Laptop -->|private access| VPN
  VPN --- Control
  Control --- Local
  Control --- Cloud
  Registry -->|application image for amd64 nodes| Home
```

</details>

The pipeline's default runner tag is `g6`. Dependency-Check uses `g6-rain` and stores its vulnerability database in `/dc-data`. The retained infrastructure includes a runner inside the cluster for Kubernetes access. The YAML specifies tags rather than a complete runner inventory.

### Application environments

| Environment | Namespace | Application hostname | Keycloak hostname | Deployment policy |
| --- | --- | --- | --- | --- |
| Development | `g6-dev` | `g6-dev.lab` | `g6-kc-dev.lab` | Automatic on `test` |
| Production | `g6-prod` | `g6.lab` | `g6-kc.lab` | Manual on the default branch, currently `main` |

Browser access uses VPN connectivity and local hostname resolution to the control-plane VPN address. Traefik routes HTTP requests by hostname. The checked-in Ingress does not configure TLS.

Each environment contains the application Deployment, an application PostgreSQL StatefulSet, a Keycloak Deployment and a separate PostgreSQL StatefulSet for Keycloak. Database images are `postgres:17-alpine`; Keycloak uses `quay.io/keycloak/keycloak:26.1.2` with `start-dev --import-realm`. Kustomize pins these workloads to amd64 nodes, excluding the arm64 cloud worker.

![Application flowchart](./icons/application-flowchart.png)

<details>
<summary>Editable Mermaid source</summary>

```mermaid
flowchart LR
  Browser["Browser over VPN"]
  Ingress@{ img: "./icons/traefikproxy.svg", label: "Traefik hostname routing", pos: "b", w: 48, h: 48, constraint: "on" }
  Browser --> Ingress
  subgraph Env["Environment · g6-dev or g6-prod"]
    App@{ img: "./icons/react.svg", label: "React and Vite client with NestJS and Fastify API", pos: "b", w: 48, h: 48, constraint: "on" }
    DB@{ img: "./icons/postgresql.svg", label: "Application PostgreSQL", pos: "b", w: 48, h: 48, constraint: "on" }
    Identity@{ img: "./icons/keycloak.svg", label: "Keycloak identity service", pos: "b", w: 48, h: 48, constraint: "on" }
    IdentityDB@{ img: "./icons/postgresql.svg", label: "Keycloak PostgreSQL", pos: "b", w: 48, h: 48, constraint: "on" }
    App -->|application data| DB
    App -->|authentication| Identity
    Identity -->|identity data| IdentityDB
  end
  Ingress -->|application hostname| App
  Ingress -->|identity hostname| Identity
```

</details>

Kustomize generates configuration and secrets. Deployment jobs populate environment-specific secrets from CI variables, substitute Keycloak client secrets into the realm import, pin the application image to the commit tag, apply the overlay and wait for application and Keycloak rollouts. Development checks required variables before deployment. Databases use persistent volumes, and application startup waits for database and Keycloak connectivity.

The Kubernetes manifests do not deploy the Compose stack's Watchtower, gRPC-web proxy, Ollama or Mailcatcher services. References to some of these services remain in application configuration; their functionality is not demonstrated by a successful application rollout alone.

## 3. CI/CD and Git workflow

[`.gitlab-ci.yml`](.gitlab-ci.yml) includes `ci/*.yml`. The current remote `test` pipeline has the following stage order. Security jobs frequently allow failure, so arrows represent execution order rather than enforced security approval.

![Pipeline flowchart](./icons/pipeline-flowchart.png)

<details>
<summary>Editable Mermaid source</summary>

```mermaid
flowchart TB
  Tests@{ img: "./icons/jest.svg", label: "Jest unit tests", pos: "b", w: 48, h: 48, constraint: "on" }
  Static@{ img: "./icons/sonarqube.svg", label: "SonarQube, Semgrep and Gitleaks", pos: "b", w: 48, h: 48, constraint: "on" }
  Dependencies["OWASP Dependency-Check and Renovate dry run"]
  Build@{ img: "./icons/buildah.svg", label: "Buildah builds and pushes the commit image", pos: "b", w: 48, h: 48, constraint: "on" }
  Tests --> Static --> Dependencies --> Build
  Build --> Branch{"Pipeline branch"}
  Scan@{ img: "./icons/trivy.svg", label: "Trivy scans and advisory gate", pos: "b", w: 48, h: 48, constraint: "on" }
  Dev@{ img: "./icons/kubernetes.svg", label: "Automatic deploy to g6-dev", pos: "b", w: 48, h: 48, constraint: "on" }
  Branch -->|test| Scan --> Dev
  Dev --> Baseline["ZAP baseline"]
  Dev -->|manual| Full["ZAP full scan"]
  Branch -->|main| Prod["Manual deploy to g6-prod"]
  Review["Reviewed merge request from test"] -.->|starts a separate main pipeline| Tests
```

</details>

Production deployment runs in a separate default-branch pipeline. The dashed path represents promotion through review, not an automatic production deployment from the development pipeline.

### Test pipeline

Pipeline **#3114908765** for commit `123149ea` shows the development workflow through image scanning, deployment and ZAP, the individual scan results and completed active-scan evidence are discussed in their workshop sections.

![Test pipeline with source, dependency, image and dynamic scans](images/test-pipeline.png)

### Main pipeline and production deployment

The `main` pipeline for commit `ad8be914` shows all **eight jobs passed**, including unit tests, the three SAST jobs, Dependency-Check, Renovate dry run, image build and production deployment. Trivy and ZAP results are documented from the `test` pipeline separately.

![Main pipeline with eight successful jobs including production deployment](images/main-pipeline.png)

| Stage | Jobs and behaviour | Source |
| --- | --- | --- |
| `test` | `unit_tests`: `npm ci`, then Jest; failure allowed | [10-test.yml](ci/10-test.yml) |
| `sast` | SonarQube, Semgrep and Gitleaks; failure allowed | [20-sast.yml](ci/20-sast.yml) |
| `sca` | Dependency-Check and Renovate dry run; failure allowed | [30-sca.yml](ci/30-sca.yml) |
| `build` | Buildah builds and pushes `$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA` on `test` and `main` | [40-build.yml](ci/40-build.yml) |
| `image-scan` | Trivy image report, configuration/secret scan and gate on `test`; all allow failure | [Remote 50-image-scan.yml](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/blob/35a8aed4433910e9fd5814aa68ced9817fd924f8/ci/50-image-scan.yml) |
| `deploy-dev` | Development deployment on `test`; resource group `g6-dev` serialises deployments | [60-deploy-dev.yml](ci/60-deploy-dev.yml) |
| `zap` | Baseline scan after deployment; full scan is manual on `test` | [Remote 70-dast.yml](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/blob/35a8aed4433910e9fd5814aa68ced9817fd924f8/ci/70-dast.yml) |
| `deploy-prod` | Manual default-branch deployment; resource group `g6-prod` serialises deployments | [80-deploy-prod.yml](ci/80-deploy-prod.yml) |

The multi-stage [Dockerfile](Dockerfile) builds backend and frontend with Node 18 Alpine, prunes backend development dependencies and runs the final image as `node`. Buildah uses `vfs` storage and `chroot` isolation. Configuration is supplied at deployment rather than copied from a `.env` file into the image.

### Reviewed integration history

| Change | Merge request | Outcome |
| --- | --- | --- |
| Development secret-variable correction | [!1](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/merge_requests/1) | Merged into `test` |
| Buildah image build | [!2](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/merge_requests/2) | Merged into `test` |
| Unit test job | [!4](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/merge_requests/4) | Merged into `test` |
| Workshop 2: SAST | [!5](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/merge_requests/5) | Merged into `test` |
| Workshop 3: SCA | [!7](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/merge_requests/7) | Merged into `test` |
| Workshop 4: DAST | [!8](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/merge_requests/8), [!10](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/merge_requests/10) | Merged into `main` and `test`, respectively |
| Workshop 5: Trivy | [!12](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/merge_requests/12) | Merged into `test` |
| Automated Axios update | [!14](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/merge_requests/14) | Merged into `test`; follow-up pipeline #31 passed |

The November 6 pipeline followed failed `test` pipelines [#27](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/pipelines/3034806174) and [#28](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/pipelines/3034828292). Commit [`35a8aed4`](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/commit/35a8aed4433910e9fd5814aa68ced9817fd924f8) permits Trivy failures. That green pipeline demonstrated continued execution rather than resolution of those failures. The November 25 pipeline subsequently generated the image report successfully; its gate remains advisory.

## 4. Workshop 2 — Source code security

### Objective and implementation

The assignment requires SonarQube through Docker, CI integration, Semgrep analysis, comparison of the tools and correction of detected vulnerabilities. This project uses SonarQube on `rain`, accessed through `SONAR_HOST_URL` and `SONAR_TOKEN`, with project key `G6-DevSecOps`.

SonarQube excludes `node_modules`, `dist` and minified JavaScript. Semgrep uses `p/owasp-top-ten` and `p/javascript`, writing `semgrep.json`. Gitleaks adds working-tree secret detection with `--no-git`, writing `gitleaks.json`. Its `--exit-code 0` means findings do not fail the job. Reports are retained for one week.

### Current findings

The [SonarQube job](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18369573671) succeeded. The supplied dashboard shows a **passed quality gate**, **9 open security issues (rating E)**, 58 reliability issues, 183 maintainability issues, 0 accepted issues, 0.0% coverage and 4.4% duplication. The passing gate does not mean overall security issues are absent. The dashboard does not identify the commit in the screenshot.

![SonarQube quality gate and overall metrics](images/sonarqube-quality-gate-and-overall-metrics.png)

The issue-list screenshot shows Blocker findings for external XML entities in `src/app.controller.ts:122` and `src/users/users.controller.ts:609`, plus a hardcoded OAuth token finding at `src/app.controller.ts:283`. Its 222-issue list includes other issue types and should not be interpreted as 222 security vulnerabilities.

![SonarQube security issues: XXE and hardcoded token](images/sonarqube-security-issues-xxe-and-hardcoded-token.png)

The [Semgrep artifact](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18369449537/artifacts/browse) contains **5 findings**:

| Location | Findings | Rule / interpretation |
| --- | --- | --- |
| `client/public/nginx.conf:87–88` | 2 | Request host used in nginx configuration; review whether attacker-controlled host values affect routing or redirects |
| `client/src/pages/chat/ChatWidget.tsx:7` | 1 | `dangerouslySetInnerHTML`; inspect data flow and sanitisation before claiming a confirmed XSS exploit |
| `src/email/email.service.ts:130,168` | 2 | React insecure-request rule matched backend code; contextual review is needed |

The [Gitleaks artifact](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18369449538/artifacts/browse) contains **13 findings**: 7 generic API keys, 3 private keys, 1 Slack legacy token, 1 Facebook page access token and 1 GCP API key. These are scanner classifications, not proof that credentials are live. Secret values are omitted from this report.

![Semgrep scan summary showing five findings](images/semgrep-scan-summary-five-findings.png)

![Gitleaks scan summary showing thirteen findings](images/gitleaks-scan-summary-thirteen-findings.png)

### Comparison, limits and remediation

Semgrep provides rule-specific locations for review; React-labelled matches in the email backend illustrate why findings need context. Gitleaks complements application-code analysis by detecting credential patterns. Its `--no-git` scan does not establish that Git history is free of secrets.

The visible SonarQube XXE and hardcoded-token findings are absent from the five Semgrep matches inspected, while Semgrep flags nginx host handling, HTML rendering and email requests. This supports complementary coverage for the selected rules; a complete overlap count cannot be derived from the partial SonarQube issue-list screenshot. No before/after source vulnerability reduction is claimed. Proposed actions are to review unsafe HTML rendering, verify host handling, triage email matches and distinguish demonstration credentials from operational secrets. Real exposed credentials require rotation and removal from source and report artifacts.

The baseline already contains a non-root final Docker image and `allowPrivilegeEscalation: false` on main workload containers. These are existing controls, not demonstrated new fixes from this workshop's scans.

## 5. Workshop 3 — Dependency security

### Objective and implementation

The assignment requires Dependency-Check analysis, automated dependency update proposals and assessment of corrections. GitLab CI/CD provides orchestration, Renovate replaces Dependabot, and npm lockfiles replace the Maven dependency model.

Dependency-Check excludes `node_modules`, writes HTML and JSON reports, uses `/dc-data`, optionally receives `NVD_API_KEY`, and has a four-hour timeout. Resource group `dc-data` serialises database access. The current report identifies engine version **13.0.0**.

The Renovate CI job uses version `44.133.0` and `RENOVATE_DRY_RUN=full` on `test` and `main`. Separately, the Kubernetes CronJob `renovate` in namespace `renovate` runs version `44.133.0` weekly (`@weekly`), with concurrent runs forbidden. Its repository argument was changed from the old project to `fpl-m-devsecops/workshops-devsecops`. It mounts `renovate-config` at `/opt/renovate/`, uses temporary working storage and loads credentials from the `renovate-env` Secret.

[Repository configuration](renovate.json) targets `test`, limits concurrent proposals and disables major updates. The mounted [ConfigMap](renovate-configmap.yaml) enables real operation and restricts npm updates to `axios` and `nodemailer`. Other npm dependencies being logged as disabled is therefore expected.

### Pre-update baseline

The [Dependency-Check artifact](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/17793964397/artifacts/browse) reports **96 analysed dependency records**, including **76 with vulnerabilities**. It contains **255 vulnerability entries across dependency records**, representing **247 distinct vulnerability identifiers**. An identifier affecting multiple records contributes more than once to the entry total.

| Reported severity | Entries |
| --- | ---: |
| Critical | 12 |
| High | 113 |
| Moderate | 98 |
| Medium | 6 |
| Low | 26 |
| **Total** | **255** |

The report uses both `moderate` and `MEDIUM`; they are preserved separately here and total 104 entries together.

| Example dependency | Version in report | Vulnerability entries |
| --- | --- | ---: |
| `nodemailer` | 6.10.1 | 22 |
| `undici` | 5.28.4 | 18 |
| `@xmldom/xmldom` | 0.9.2 | 17 |
| `fast-uri` | 2.4.0 | 12 |
| `protobufjs` | 7.5.4 | 12 |
| `tar` | 6.2.1 | 12 |
| `vite` | 5.4.10 | 12 |

The pre-update `test` lockfiles resolved `axios` to **1.20.0** in backend and frontend, and backend `nodemailer` to **6.10.1**. Axios is absent from this report's dependency records, which is not proof of universal vulnerability absence. Nodemailer remains flagged with 22 entries.

The [Renovate CI dry-run job](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/17793964398) succeeded. A separate real Kubernetes run on 25 November 2026 created the update branch and merge request using a personal access token stored in the Kubernetes Secret.

GitLab confirms [merge request !14 — update Axios to v1.21.1](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/merge_requests/14), from `renovate/axios-1.x-lockfile` into `test`. The logs show Axios **1.20.0 → 1.21.1** lockfile updates for both `package-lock.json` and `client/package-lock.json`. The merge request was **merged into `test` on 25 November 2026 at 16:58 UTC**. The resulting pipeline #31 passed overall, including tests, image build and development deployment.

![Renovate MR 14 merged: Axios 1.20.0 to 1.21.1](images/renovate-axios-update-merged-mr-14.png)

### Follow-up dependency scan

The [post-update report](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18369449539/artifacts/browse) contains the following comparison:

| Metric | Before: pipeline #29 | After: pipeline #31 |
| --- | ---: | ---: |
| Analysed dependency records | 96 | 93 |
| Vulnerable dependency records | 76 | 73 |
| Vulnerability entries | 255 | 258 |
| Critical entries | 12 | 12 |
| High entries | 113 | 112 |
| Moderate entries | 98 | 102 |
| Medium entries | 6 | 6 |
| Low entries | 26 | 26 |

Vulnerable records decreased by three, but vulnerability entries increased by three. These scans were run on different dates with potentially different advisory data, so the overall count change cannot be attributed solely to Axios. Axios is absent from both reports’ dependency records; this comparison does not prove removal of Axios CVEs.

The screenshot below demonstrates successful analysis and report generation, not the numerical summary. It also records limitations: absent `node_modules`, skipped npm aliases and disabled OSS Index analysis due to missing credentials.

![Dependency-Check analysis and HTML/JSON report generation](images/dependency-check-analysis-and-report-generation.png)

### Interpretation and proposed corrections

Prioritisation should consider severity, runtime reachability, direct versus transitive dependencies, and fixed versions. Nodemailer demonstrates that a resolved version can still carry findings. Major-update restrictions should be reviewed where remediation needs a breaking upgrade, with functional validation before merging.

Automated proposal creation, merge and follow-up analysis are now demonstrated. The findings remain substantial because the application intentionally contains vulnerable dependencies; this report distinguishes the completed update workflow from a claim of complete remediation.

## 6. Workshop 4 — Dynamic application security testing

### Objective and implementation

The assignment requires a passive ZAP baseline scan, analysis of cookie and header findings, an optional active scan against pre-production, and discussion of CI/CD integration.

The baseline job runs `zap-baseline.py` in `ghcr.io/zaproxy/zaproxy:stable` after development deployment. It targets `http://app.g6-dev.svc.cluster.local:3000` and retains `zap.html` and `zap.json` for one week. Exit codes 1 and 2 are allowed failures; `-I` prevents warnings from producing a failing outcome. The full scan uses `zap-full-scan.py` and is manual on `test`.

### Passive scan results

The [baseline job](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/17793964404) succeeded. Its [reports](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/17793964404/artifacts/browse) contain **16 alert types**: **4 Medium**, **7 Low** and **5 Informational**. Instance counts below are per alert, not distinct vulnerabilities across the application.

| Alert | Risk | Instances |
| --- | --- | ---: |
| Content Security Policy header not set | Medium | 2 |
| Missing anti-clickjacking header | Medium | 2 |
| Subresource Integrity attribute missing | Medium | 2 |
| Vulnerable JavaScript library | Medium | 1 |
| Cookie without HttpOnly | Low | 5 |
| Cookie without SameSite | Low | 5 |
| Cross-Origin-Embedder-Policy missing or invalid | Low | 2 |
| Cross-Origin-Opener-Policy missing or invalid | Low | 2 |
| Cross-Origin-Resource-Policy missing or invalid | Low | 5 |
| Permissions-Policy header not set | Low | 5 |
| X-Content-Type-Options header missing | Low | 5 |
| Suspicious comments / information disclosure | Informational | 3 |
| Modern web application | Informational | 2 |
| Session management response identified | Informational | 4 |
| Storable and cacheable content | Informational | 1 |
| Storable but non-cacheable content | Informational | 5 |

There is no “cookie without Secure” alert in this report. Separately, the checked-in session configuration sets `secure: false` and `httpOnly: false`; the former is a code observation, not an additional ZAP finding.

### Risks, remediation and coverage

Cookies readable by JavaScript increase the impact of XSS. Missing SameSite attributes require review of cross-site session behaviour and CSRF protection. Missing CSP and anti-framing protection weaken browser defences, while missing `nosniff` permits more flexible content-type interpretation. Proposed corrections include appropriate cookie flags, HTTPS before enabling Secure cookies, a tested CSP, framing restrictions and explicit content-type protection. Cross-origin policies should reflect actual integration needs.

The internal Service target bypasses Traefik, so the scan does not assess external Ingress or TLS configuration. Crawling a React application does not establish full authenticated API or client-side route coverage.

### Active scan results

An initial run was interrupted by a Kubernetes node disruption. The completed [full-scan job #18371733945](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18371733945) passed and uploaded HTML and JSON reports. The HTML report, generated on **25 November 2026 at 18:20:14** with **ZAP 2.17.0**, targets the internal development Service and records 35 endpoints.

![ZAP full scan completed and reports uploaded](images/zap-full-scan-completed-and-reports-uploaded.png)

| Full-scan report risk | Alerts |
| --- | ---: |
| High | 0 |
| Medium | 5 |
| Low | 7 |
| Informational | 7 |
| False positives marked | 0 |

![ZAP full-scan HTML report alert summary](images/zap-full-scan-html-alert-summary.png)

The five Medium alert types are missing CSP, hidden files, missing anti-clickjacking protection, missing Subresource Integrity and a vulnerable JavaScript library. The report identifies `/.git/config` and `/.svn/wc.db` as accessible with HTTP 200. It also identifies **jQuery 3.4.1**, associated with **CVE-2020-11022** and **CVE-2020-11023**. Cookie findings concern `connect.sid` without HttpOnly or SameSite.

The report records 1% network failures, seven logged errors and ten warnings. It contains no confirmed XSS or SQL injection exploit; the absence of High findings does not establish full authenticated or API coverage. Remediation priorities are blocking version-control metadata, updating the affected library and applying the cookie/header protections above.

## 7. Workshop 5 — Container security with Trivy

### Objective and implementation

The assignment requires image CVE, configuration and secret analysis; HIGH/CRITICAL prioritisation; remediation proposals; and a severity-based blocking threshold.

Trivy was added on `workshop5-G6` and merged into `test` through [!12](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/merge_requests/12). Its remote configuration defines:

| Job | Scan and output | Latest outcome |
| --- | --- | --- |
| `trivy_image_report` | Commit-tagged image; vulnerability and secret scanners; HIGH/CRITICAL table and JSON | Succeeded; reports generated |
| `trivy_config` | Repository configuration at HIGH/CRITICAL, followed by filesystem secret scan | Succeeded with findings |
| `trivy_gate` | Commit-tagged image; CRITICAL severity, `--ignore-unfixed`, `--exit-code 10` | Failed; failure allowed |

Trivy authenticates to the GitLab registry using CI credentials and caches its database in `.trivycache`. The gate ignores unfixed vulnerabilities by configuration. **With `allow_failure: true`, the gate does not block deployment or fail the overall pipeline.** For this intentionally vulnerable training application, the gate is deliberately advisory so findings do not stop deployment. This is a documented deviation from the assignment’s enforced blocking-threshold requirement, not a claim that the image is clean.

### Verified configuration and secret findings

The [configuration artifact](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18369449543/artifacts/browse) contains **12 HIGH** and **0 CRITICAL** configuration findings at the selected filter:

| Manifest | HIGH findings | Rules |
| --- | ---: | --- |
| `k8s/base/app/deployment.yaml` | 4 | KSV-0014: writable root filesystem; KSV-0118: insufficient security context |
| `k8s/base/db/statefulset.yaml` | 2 | KSV-0014 and KSV-0118 |
| `k8s/base/keycloak-db/statefulset.yaml` | 2 | KSV-0014 and KSV-0118 |
| `k8s/base/keycloak/deployment.yaml` | 4 | KSV-0014 and KSV-0118, including the init container |

![Trivy Kubernetes misconfiguration summary](images/trivy-kubernetes-misconfiguration-summary.png)

The Dockerfile has no HIGH/CRITICAL configuration finding in this scan; this does not establish image CVE absence. Trivy scans raw repository configuration. Its references to the `default` namespace do not describe namespaces assigned by the rendered Kustomize overlays.

The filesystem secret report contains **9 HIGH matches** across three private-key files under `config/keys/` and the generated `gitleaks.json`. Some matches are credential copies in that earlier report, so this is not a count of nine unique credentials. Generated reports should be excluded from subsequent source scans or redacted appropriately.

### Image scan results and proposed remediation

The [image-report job](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18369449542) succeeded in pipeline #31 and produced table and JSON reports. The JSON, generated with **Trivy 0.76.2**, contains **164 HIGH** and **12 CRITICAL** vulnerability entries. Its metadata identifies **Alpine 3.21.3** with `EOSL: true`; the supplied gate log also warns that this distribution version is unsupported and detection may be incomplete. Ten CRITICAL entries include a fixed-version value. Counts are report entries, not unique CVE identifiers.

| Example package | Reported vulnerability | Severity | Fixed version in report |
| --- | --- | --- | --- |
| `libcrypto3` / `libssl3` | CVE-2026-31789 | CRITICAL | 3.3.7-r0 |
| `@fastify/http-proxy` | CVE-2026-33805 | CRITICAL | 11.4.4 |
| `@fastify/middie` | CVE-2026-6270 | CRITICAL | 9.3.2 |
| `@fastify/reply-from` | CVE-2026-33805 | CRITICAL | 12.6.2 |

These versions and classifications are copied from the scan artifact, not independent compatibility assessments. The supplied [gate job](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18369449544) log confirms **10 fixable CRITICAL entries**: two OS-package entries and eight Node.js entries. It ends with **exit code 10**, matching the configured severity policy. This is an expected findings-based failure, not a scanner crash. With `allow_failure: true`, the pipeline continues as intended for this lab. The gate count differs from the report’s 12 CRITICAL entries because it uses `--ignore-unfixed`. In this output, status `fixed` means a fixed version is available; the vulnerable installed version is still present in the scanned image.

Proposed remediation includes assessing a supported base-image update, reviewing framework-compatible dependency upgrades, removing operational secrets from build inputs and hardening Kubernetes security contexts. Read-only root filesystems need writable volumes for temporary files and database data. Non-root execution, capability restrictions and init-container settings require validation per workload. These are recommendations; intentionally vulnerable lab behaviour is retained.

## 8. Workshop 6 — Monitoring, logging and incident response

### Deployment and collection

Wazuh **4.14.10** was deployed on `rain` using the official single-node Docker Compose stack: manager, indexer and dashboard. For this resource-constrained lab, container memory limits were set to **2 GiB**, **1.5 GiB** and **768 MiB**, respectively; the indexer Java heap was limited to 512 MiB. The dashboard is bound to `127.0.0.1:8444` and accessed through an SSH tunnel. The indexer and manager API are not published externally; agent communication and enrolment use TCP 1514 and 1515.

Three agents were enrolled and verified Active through the manager:

| Agent | Platform | Manager connection |
| --- | --- | --- |
| `k3agent` | Debian 13, amd64 | `192.168.1.200:1514` |
| `k3server` | Debian 13, amd64 | `192.168.1.200:1514` |
| `k3s-agent-region2` | Oracle Linux 9.8, aarch64 | VPN `10.100.0.10:1514` |

![Monitoring flowchart](./icons/monitoring-flowchart.png)

<details>
<summary>Editable Mermaid source</summary>

```mermaid
flowchart LR
  Access@{ img: "./icons/traefikproxy.svg", label: "Traefik access logs on k3agent", pos: "b", w: 48, h: 48, constraint: "on" }
  Host@{ img: "./icons/linux.svg", label: "Linux authentication and audit logs", pos: "b", w: 48, h: 48, constraint: "on" }
  Agents["Wazuh agents on all three k3s nodes"]
  Access -->|local node agent| Agents
  Host --> Agents
  subgraph Rain["rain · Wazuh Docker Compose stack"]
    Manager["Wazuh manager"]
    Indexer["Wazuh indexer"]
    Dashboard["Dashboard and MITRE views"]
    Manager -->|decoded events and alerts| Indexer --> Dashboard
  end
  Agents -->|collected events| Manager
```

</details>

Traefik JSON access logs were enabled through a K3s `HelmChartConfig`. The agent on `k3agent`, which hosted Traefik during validation, collected `/var/log/containers/traefik-*_kube-system_traefik-*.log`. A decoder extracts JSON after the Kubernetes container-log prefix. Rule **110100**, level 3, records requests for `g6-dev.lab` as telemetry; it does not classify them as attacks. The path was verified end to end with a new HTTP 200 request appearing in the manager's alert file and dashboard.

Host security events use Wazuh's existing SSH, authentication and audit rules. Linux Audit collection was enabled for `/var/log/audit/audit.log`, with an execution watch on `/usr/bin/uname` using the built-in `audit-wazuh-x` key. This separates general request visibility from host detections and ATT&CK mappings.

### Normal traffic and host emulation

The [k6 browser scenario](test/traffic/normal-browser.js) used Chrome to load the React application and assets, read an FAQ item, visit login and registration, and pause between actions. The recorded one-user run completed **3 journeys**, passed **6/6 checks**, and generated **258 browser requests**, with **8 failed requests (3.10%)** and **9.2 MB received**. Browser request duration averaged 530 ms, with a 95th percentile of 1.55 s. This is a functional normal-traffic baseline, not a demonstrated hundreds-user capacity result.

Host tests included eight failed SSH logins with a nonexistent test username, visible in Wazuh, and Atomic Red Team execution through `Invoke-AtomicRedTeam`. The recorded **T1082 — List OS Information** test completed ten iterations with exit code 0 and completed its cleanup. The supplied post-test dashboards document the wider observed event activity; individual Atomic test success is not equivalent to detection of every technique.

### Observed security events

The Threat Hunting screenshot covers the selected **last two hours** and shows **911 alerts**, **203 at level 12 or above**, **80 authentication failures** and **165 authentication successes**. These are dashboard-window totals, including administrative activity and test traffic, not counts of unique successful attacks.

![Wazuh Threat Hunting alert summary](images/wazuh-threat-hunting-alert-summary.png)

The MITRE framework view contains these nonzero technique mappings:

| ATT&CK technique | Mapped alerts |
| --- | ---: |
| T1499 — Endpoint Denial of Service | 203 |
| T1078 — Valid Accounts | 170 |
| T1548.003 — Sudo and Sudo Caching | 110 |
| T1110.001 — Password Guessing | 83 |
| T1021.004 — SSH | 83 |
| T1021 — Remote Services | 16 |
| T1562.001 — Disable or Modify Tools | 4 |
| T1110 — Brute Force | 1 |
| T1053.003 — Cron | 1 |

![Wazuh MITRE ATT&CK technique counts](images/wazuh-mitre-technique-counts.png)

![Wazuh tactics, timeline and agent distribution](images/wazuh-mitre-tactics-and-agent-dashboard.png)

A single event can map to multiple tactics or techniques, so these counts must not be added as unique attacks. In particular, an Endpoint Denial of Service mapping is a rule classification rather than proof of a successful outage. The framework screenshot shows zero Discovery mappings; therefore the completed T1082 execution is not presented as a confirmed T1082 detection.

### Interpretation

The exercise demonstrates central collection across local and cloud nodes, host authentication detection, application-request visibility and ATT&CK-based triage. ZAP identifies web findings, while Wazuh provides host and log context. The manager's vulnerability-scanner module was observed starting; no Wazuh system-CVE count is asserted from the supplied screenshots. Application and image CVE results are reported separately under Dependency-Check and Trivy.

## 9. Build, deployment and assessment

The image build for commit `123149ea` completed and pushed the commit-tagged image to the GitLab registry, supporting the assignment's compilation requirement.

![Buildah image build and registry push](images/buildah-image-build-and-registry-push.png)

The development job completed application and Keycloak rollouts in `g6-dev`.

![Kubernetes development application and Keycloak rollouts](images/kubernetes-dev-app-and-keycloak-rollout.png)

The implementation combines GitLab CI/CD, complementary source scanners, dependency-update automation, passive and active web scans, image scanning and runtime monitoring. Broken Crystals remains intentionally vulnerable: scanner findings and advisory gate outcomes are part of the lab evidence. The report distinguishes executed controls and observed alerts from remediation proposals, unmeasured coverage and proven exploitation.

CI artifacts use one-week retention. Screenshots and the results recorded here preserve the submission evidence when artifact links expire.
