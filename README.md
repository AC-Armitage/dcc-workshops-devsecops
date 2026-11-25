# Group 6 — DevSecOps Assignment Report

**Authors:** Abderrahim Chabir, Soufian Mouaddine, Ahmed Hourri

**Instructor:** Kouissi Mohamed

**Programme:** Master DevOps and Cloud Computing, Université Abdelmalek Essaâdi

**Repository:** [Workshops-DevSecOps on GitLab](https://gitlab.com/fpl-m-devsecops/workshops-devsecops)

## 1. Project and assignment scope

This project applies source code analysis, dependency analysis, dynamic application testing and container security scanning to Broken Crystals, an intentionally vulnerable application. Its backend uses TypeScript, NestJS and Fastify; its frontend uses React and Vite. PostgreSQL stores application data, and Keycloak provides identity services. REST, GraphQL, gRPC and MCP endpoints provide several analysis surfaces.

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
| Wazuh or another SIEM | Not implemented | Monitoring and threat detection remain outstanding |

Workshop work is grouped in one GitLab repository, using `workshop2-G6`, `workshop3-G6`, `workshop4-G6` and `workshop5-G6` branches rather than separate GitHub repositories.

### Evidence scope

Current execution evidence comes from [pipeline #31](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/pipelines/3114908765), run on **25 November 2026**, branch **`test`**, commit **`123149ea`**, after the Renovate update. Tests, image build, development deployment and image report generation succeeded. The Trivy gate failed with failure allowed. An initial manual active ZAP attempt was interrupted by a Kubernetes node disruption; a subsequent run completed and uploaded its reports, as shown in the supplied screenshots.

The dependency comparison uses [pipeline #29](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/pipelines/3034880765), commit `35a8aed4`, as the pre-update baseline from this same repository. Its report was inspected before expiry; it is now unavailable at the original artifact URL. No results from the old repository are reused.

The local checkout is at `6b7bfbf`, corresponding to `main` after the Workshop 4 merge. GitLab's `test` branch contains additional Trivy jobs and renames the DAST stage to `zap`. Those additions are documented through remote source links and have not been pulled into this checkout. [Merge request !13](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/merge_requests/13), promoting `test` to `main`, is still open at the time of review.

Evidence consists of GitLab job metadata, downloaded JSON reports, the screenshots embedded below and the supplied active ZAP failure log. Job trace API requests returned HTTP 401; the subsequently supplied Trivy gate log confirms exit code 10 after detecting fixable CRITICAL vulnerabilities. Pipeline and production deployment screenshots will be added after publication.

## 2. Infrastructure and deployment architecture

The infrastructure from the earlier project is retained, as confirmed by the project owner. Environment names, hostnames, registry paths and pipeline behaviour below follow the current repository configuration.

| Machine or service  | Role                                                                   | Network / hosting                                   |
| ------------------- | ---------------------------------------------------------------------- | --------------------------------------------------- |
| GitLab.com          | Repository, merge requests, CI/CD and container registry               | Hosted service                                      |
| `rain`              | GitLab Runner, SonarQube with PostgreSQL 16, and the two local k3s VMs | Home server; LAN `192.168.1.200`                    |
| `bastion`           | VPN entry point                                                        | Oracle Cloud; VPN `10.100.0.1`                      |
| `k3server`          | k3s control plane, amd64                                               | VM on `rain`; `192.168.122.140`, VPN `10.100.0.100` |
| `k3agent`           | k3s worker, amd64                                                      | VM on `rain`; `192.168.122.214`, VPN `10.100.0.101` |
| `k3s-agent-region2` | k3s worker, arm64                                                      | Oracle Cloud; `10.1.0.92`, VPN `10.100.0.103`       |

```mermaid
flowchart TB
    Earth[earth: development laptop] --> GitLab[GitLab.com: repository and CI/CD]
    Earth --> VPN[bastion: Oracle Cloud VPN]
    VPN --> Server[k3server: amd64 control plane]
    VPN --> Worker[k3agent: amd64 worker]
    VPN --> Cloud[k3s-agent-region2: arm64 worker]
    subgraph RainHost[rain: home server]
        Runner[GitLab Runner]
        Sonar[SonarQube and PostgreSQL 16]
        Server
        Worker
    end
    GitLab --> Runner
    Runner --> Sonar
    Server --- Worker
    Server --- Cloud
    GitLab --> Registry[GitLab Container Registry]
    Registry --> Server
    Registry --> Worker
```

The pipeline's default runner tag is `g6`. Dependency-Check uses `g6-rain` and stores its vulnerability database in `/dc-data`. The retained infrastructure includes a runner inside the cluster for Kubernetes access. The YAML specifies tags rather than a complete runner inventory.

### Application environments

| Environment | Namespace | Application hostname | Keycloak hostname | Deployment policy |
| --- | --- | --- | --- | --- |
| Development | `g6-dev` | `g6-dev.lab` | `g6-kc-dev.lab` | Automatic on `test` |
| Production | `g6-prod` | `g6.lab` | `g6-kc.lab` | Manual on the default branch, currently `main` |

Browser access uses VPN connectivity and local hostname resolution to the control-plane VPN address. Traefik routes HTTP requests by hostname. The checked-in Ingress does not configure TLS.

Each environment contains the application Deployment, an application PostgreSQL StatefulSet, a Keycloak Deployment and a separate PostgreSQL StatefulSet for Keycloak. Database images are `postgres:17-alpine`; Keycloak uses `quay.io/keycloak/keycloak:26.1.2` with `start-dev --import-realm`. Kustomize pins these workloads to amd64 nodes, excluding the arm64 cloud worker.

```mermaid
flowchart LR
    Browser[Browser over VPN] --> Traefik[Traefik: hostname routing]
    subgraph Environment[g6-dev or g6-prod]
        App[NestJS and built React client: port 3000]
        DB[(Application PostgreSQL: port 5432)]
        KC[Keycloak: port 8080]
        KCDB[(Keycloak PostgreSQL: port 5432)]
        Config[ConfigMaps and Kubernetes Secrets]
        App --> DB
        App --> KC
        KC --> KCDB
        Config --> App
        Config --> KC
    end
    Traefik --> App
    Traefik --> KC
    ZAP[ZAP CI job] -->|Internal development Service| App
```

Kustomize generates configuration and secrets. Deployment jobs populate environment-specific secrets from CI variables, substitute Keycloak client secrets into the realm import, pin the application image to the commit tag, apply the overlay and wait for application and Keycloak rollouts. Development checks required variables before deployment. Databases use persistent volumes, and application startup waits for database and Keycloak connectivity.

The Kubernetes manifests do not deploy the Compose stack's Watchtower, gRPC-web proxy, Ollama or Mailcatcher services. References to some of these services remain in application configuration; their functionality is not demonstrated by a successful application rollout alone.

## 3. CI/CD and Git workflow

[`.gitlab-ci.yml`](.gitlab-ci.yml) includes `ci/*.yml`. The current remote `test` pipeline has the following stage order. Security jobs frequently allow failure, so arrows represent execution order rather than enforced security approval.

```mermaid
flowchart LR
    Tests[Unit tests] --> SAST[SonarQube / Semgrep / Gitleaks]
    SAST --> SCA[Dependency-Check / Renovate dry run]
    SCA --> Build[Buildah: build and push commit image]
    Build --> Image[Trivy: image / configuration / gate]
    Image --> Dev[Deploy development on test]
    Dev --> ZAP[ZAP baseline / manual full scan]
    ZAP -.-> Review[Merge request: test to main]
    Review -.-> Prod[Manual production deployment]
```

Production deployment runs in a separate default-branch pipeline. The dashed path represents promotion through review, not an automatic production deployment from the development pipeline.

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
| Promote development work | [!13](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/merge_requests/13) | Open; production promotion is not established |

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

The [Semgrep artifact](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/17793964395/artifacts/browse) contains **5 findings**:

| Location | Findings | Rule / interpretation |
| --- | --- | --- |
| `client/public/nginx.conf:87–88` | 2 | Request host used in nginx configuration; review whether attacker-controlled host values affect routing or redirects |
| `client/src/pages/chat/ChatWidget.tsx:7` | 1 | `dangerouslySetInnerHTML`; inspect data flow and sanitisation before claiming a confirmed XSS exploit |
| `src/email/email.service.ts:130,168` | 2 | React insecure-request rule matched backend code; contextual review is needed |

The [Gitleaks artifact](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/17793964396/artifacts/browse) contains **13 findings**: 7 generic API keys, 3 private keys, 1 Slack legacy token, 1 Facebook page access token and 1 GCP API key. These are scanner classifications, not proof that credentials are live. Secret values are omitted from this report.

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

The [Renovate CI dry-run job](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/17793964398) succeeded. On 25 November 2026, a real Kubernetes run initially failed to push with GitLab HTTP 403. After replacing its credential with a personal access token authorised for this project, the manually triggered job `renovate-g6-retry` created the update branch and merge request, created an issue and finished repository processing, as recorded in the supplied logs.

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

### Manual active scan: interruption and completed retry

The full scan was manually started with `zap-full-scan.py -t "$TARGET" -r zap-full.html -J zap-full.json -I`. The supplied log reports **Node is not ready**, a Kubernetes API-to-kubelet connection failure on port 10250 with HTTP 502, and runner pod eviction by `DeletionByTaintManager` due to a `NoExecute` taint. The job ended as a **system failure**.

The node disruption also prevented the after-script from completing report collection. Cluster events subsequently recorded a system OOM on `k3agent`, with a Java process killed. Those events do not identify that process conclusively as ZAP or prove the cause of the earlier node outage.

A later [full-scan job #18371733945](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18371733945) **passed** and uploaded both `zap-full.html` and `zap-full.json`. The screenshot confirms completed execution and artifact collection. The HTML report was generated on **25 November 2026 at 18:20:14**, using **ZAP 2.17.0**, against the internal development Service.

![ZAP full scan completed and reports uploaded](images/zap-full-scan-completed-and-reports-uploaded.png)

| Full-scan report risk | Alerts |
| --- | ---: |
| High | 0 |
| Medium | 5 |
| Low | 7 |
| Informational | 7 |
| False positives marked | 0 |

![ZAP full-scan HTML report alert summary](images/zap-full-scan-html-alert-summary.png)

The log screenshot includes exposed version-control files (`/.git/config` and `/.svn/wc.db`), missing Permissions-Policy, missing Subresource Integrity and missing/invalid Cross-Origin-Resource-Policy. The report also records 1% network failures, seven logged errors and ten logged warnings, which warrant review rather than interpreting a passed job as complete coverage. The supplied screenshots do not establish an XSS or injection exploit. Proposed remediation includes preventing access to version-control metadata and applying the browser protections discussed above. No memory-limit change is claimed as the cause of the successful retry without its applied configuration.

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

The [configuration artifact](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/17793964401/artifacts/browse) contains **12 HIGH** and **0 CRITICAL** configuration findings at the selected filter:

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

The assignment covers Docker-based Wazuh deployment or an alternative SIEM, agent enrolment, security-event monitoring, intrusion detection such as SSH brute force or privilege escalation, and system CVE analysis.

**Wazuh has not been implemented.** No alternative SIEM deployment, agent inventory, detection test or vulnerability dashboard is claimed. This workshop remains outstanding.

## 9. Execution evidence and remaining deliverables

### Pipeline screenshot

<!-- Intentionally empty until the README has been pushed to main. -->

### Image build and development deployment

The successful image build for commit `123149ea` supports the compilation requirement. The screenshot shows the non-root production stage and image push to the GitLab registry.

![Buildah image build and registry push](images/buildah-image-build-and-registry-push.png)

The development deployment screenshot confirms successful rollouts of both `app` and `keycloak` in `g6-dev`.

![Kubernetes development application and Keycloak rollouts](images/kubernetes-dev-app-and-keycloak-rollout.png)

### Production deployment screenshot

<!-- Evidence will be added after the production deployment. -->

### Verified execution summary

| Evidence | Outcome | Link |
| --- | --- | --- |
| Unit tests | Success | [Job](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18369449535) |
| Image build and registry push | Success | [Job](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18369449541) |
| Development deployment | Success | [Job](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18369449545) |
| SonarQube | Scanner success; screenshot shows passed quality gate and 9 security issues | [Job](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18369573671) |
| Semgrep | 5 findings | [Artifacts](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18369449537/artifacts/browse) |
| Gitleaks | 13 findings | [Artifacts](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18369449538/artifacts/browse) |
| Dependency-Check | 73 vulnerable dependency records; 258 entries | [Artifacts](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18369449539/artifacts/browse) |
| Renovate | Axios update merged into test; follow-up pipeline passed | [MR !14](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/merge_requests/14) |
| Trivy image report | Success; 164 HIGH and 12 CRITICAL entries | [Artifacts](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18369449542/artifacts/browse) |
| Trivy gate | Exit code 10 after 10 fixable CRITICAL entries; advisory | [Job](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18369449544) |
| ZAP baseline | Success; 16 alert types | [Artifacts](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18369449546/artifacts/browse) |
| ZAP active scan | Retry passed; 0 High, 5 Medium, 7 Low, 7 Informational alerts | [Job and reports](https://gitlab.com/fpl-m-devsecops/workshops-devsecops/-/jobs/18371733945) |

### Evidence to add later

- Pipeline screenshot after the README is published to `main`.
- Production deployment screenshot after deployment.
- Optional additional Trivy image-report screenshot; the JSON results and gate outcome are already verified. ZAP full-scan and Trivy configuration screenshots are embedded above.
- Wazuh or alternative SIEM evidence when Workshop 6 is implemented.

Artifacts have a configured one-week retention, so their links are not permanent archives. The pre-update Dependency-Check artifact now returns HTTP 404; its baseline counts were recorded during the earlier review. Screenshots are embedded only where the corresponding file exists.
