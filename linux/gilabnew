
# GitLab DevOps Interview Guide
## Comprehensive Interview Questions, Answers, and Real-World Production Scenarios

---

## Table of Contents

1. GitLab Fundamentals
2. Git Fundamentals
3. GitLab Architecture
4. GitLab Installation and Configuration
5. GitLab Users, Groups, and Permissions
6. GitLab Repositories and Branching Strategies
7. Merge Requests and Code Review
8. GitLab CI/CD Fundamentals
9. GitLab Runners
10. `.gitlab-ci.yml` Configuration
11. Pipelines, Jobs, Stages, and Artifacts
12. Variables and Secrets Management
13. Docker Integration
14. Kubernetes Integration
15. Deployment Strategies
16. GitLab Security and DevSecOps
17. GitLab Backup and Restore
18. Monitoring and Troubleshooting
19. Advanced and Senior-Level Questions
20. Real-World Production Scenarios
21. Best Practices
22. Troubleshooting Commands
23. Quick Reference

---

# 1. GitLab Fundamentals

## Q1. What is GitLab?

GitLab is a DevOps platform that provides an integrated environment for managing the software development lifecycle.

It supports:

- Source code management.
- Git repository hosting.
- Branch management.
- Merge requests and code reviews.
- Continuous Integration (CI).
- Continuous Delivery and Deployment (CD).
- Container registry.
- Package registry.
- Security scanning.
- Infrastructure as Code workflows.
- Monitoring and project management.

GitLab provides a centralized platform where development, operations, and security teams can collaborate.

## Q2. What is the difference between Git and GitLab?

| Git | GitLab |
|---|---|
| Distributed version control system | DevOps platform |
| Manages source code history | Hosts Git repositories |
| Works locally | Provides centralized collaboration |
| Supports branching and merging | Provides merge requests |
| Does not include built-in CI/CD | Provides integrated CI/CD |
| Does not manage users centrally | Provides user and group management |

Git is the version control system. GitLab is a platform built around Git and additional DevOps capabilities.

## Q3. What is GitLab CE and EE?

GitLab historically provided two major editions:

- Community Edition (CE): Open-source edition.
- Enterprise Edition (EE): Includes additional enterprise capabilities and features associated with paid subscription tiers.

Modern GitLab releases use a single GitLab codebase. Available functionality depends on the subscription tier and licensing.

## Q4. What is GitLab Self-Managed?

GitLab Self-Managed allows organizations to install and operate GitLab on their own infrastructure.

Common deployment environments include:

- Physical servers.
- Virtual machines.
- Docker.
- Kubernetes.
- Private cloud.
- On-premises data centers.

Advantages:

- Control over infrastructure.
- Internal network integration.
- Custom security policies.
- Control over data location.
- Integration with internal LDAP, Active Directory, SMTP, and storage systems.

## Q5. What is GitLab SaaS?

GitLab SaaS is the cloud-hosted GitLab service operated by GitLab.

Organizations do not need to maintain the underlying GitLab application infrastructure.

The main difference is infrastructure ownership and operational responsibility.

---

# 2. Git Fundamentals

## Q6. What is a Git repository?

A Git repository stores source code and its complete version history.

A repository contains:

- Files.
- Commits.
- Branches.
- Tags.
- References.
- Git configuration.

A repository can be local or hosted on a remote platform such as GitLab.

## Q7. What is the difference between clone, fetch, pull, and push?

| Command | Description |
|---|---|
| `git clone` | Downloads a remote repository |
| `git fetch` | Downloads remote changes without modifying the current branch |
| `git pull` | Fetches and integrates remote changes |
| `git push` | Uploads local commits to a remote repository |

Examples:

```bash
git clone https://gitlab.example.com/group/project.git

git fetch origin

git pull origin main

git push origin main
```

`git pull` generally performs a fetch followed by a merge or rebase, depending on configuration and command options.

## Q8. What is the difference between merge and rebase?

### Merge

Merge combines two development histories and may create a merge commit.

```bash
git checkout main
git merge feature-branch
```

Advantages:

- Preserves the original branch history.
- Clearly records integration points.
- Suitable for team collaboration.

### Rebase

Rebase moves commits onto another base commit.

```bash
git checkout feature-branch
git rebase main
```

Advantages:

- Creates a more linear history.
- Makes commit history easier to follow.

Important:

Avoid rebasing shared branches unless the team has agreed on the workflow. Rebasing rewrites commit history.

## Q9. What is a Git conflict?

A conflict occurs when Git cannot automatically combine changes.

Common causes:

- Different changes to the same lines.
- One branch deletes a file while another modifies it.
- Conflicting file renames.

Resolution:

```bash
git status

# Edit the conflicted files

git add <resolved-file>

git commit
```

For a rebase:

```bash
git add <resolved-file>
git rebase --continue
```

To cancel:

```bash
git merge --abort
```

Or:

```bash
git rebase --abort
```

## Q10. What is the difference between reset and revert?

### Git Reset

Moves the current branch reference to another commit.

```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
```

- `--soft`: Keeps changes staged.
- `--mixed`: Keeps changes in the working directory but unstaged.
- `--hard`: Discards changes in the working directory and index.

### Git Revert

Creates a new commit that reverses an earlier commit.

```bash
git revert <commit-id>
```

For production branches, `git revert` is usually safer because it preserves history.

## Q11. What is a Git tag?

A tag identifies a specific commit, commonly used for release versions.

Create a tag:

```bash
git tag v1.0.0
```

Create an annotated tag:

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
```

Push a tag:

```bash
git push origin v1.0.0
```

Push all tags:

```bash
git push origin --tags
```

List tags:

```bash
git tag -l
```

## Q12. What is `.gitignore`?

`.gitignore` defines files and directories that Git should not track when they are untracked.

Example:

```gitignore
.env
*.log
node_modules/
target/
dist/
.idea/
.vscode/
```

Important:

Adding a file to `.gitignore` does not automatically remove it from Git tracking.

To stop tracking an existing file:

```bash
git rm --cached .env
git commit -m "Stop tracking environment file"
```

---

# 3. GitLab Architecture

## Q13. Explain GitLab architecture.

A typical GitLab Self-Managed deployment contains several components.

### Main components

| Component | Responsibility |
|---|---|
| NGINX | HTTP/HTTPS traffic handling |
| GitLab Rails | Main application and business logic |
| Puma | Rails application server |
| Sidekiq | Background job processing |
| PostgreSQL | Application metadata and relational data |
| Redis | Caching, queues, and supporting application data |
| Gitaly | Git repository storage and operations |
| GitLab Workhorse | Handles certain large HTTP requests and Git operations |
| Object Storage | Stores supported objects such as artifacts and uploads |
| GitLab Runner | Executes CI/CD jobs |
| Container Registry | Stores Docker and OCI images |

The exact topology depends on the GitLab installation type and scale.

## Q14. What is Gitaly?

Gitaly is the service responsible for Git repository access and operations.

It provides a dedicated interface between GitLab application components and repository storage.

Responsibilities include:

- Repository access.
- Git operations.
- Repository maintenance.
- Storage coordination.

In a distributed GitLab architecture, Gitaly nodes can be separated from application nodes.

## Q15. What is Sidekiq?

Sidekiq processes background jobs asynchronously.

Examples include:

- Sending notifications.
- Processing background tasks.
- Updating project information.
- Processing certain repository-related operations.
- Handling scheduled background work.

If Sidekiq stops working, some GitLab operations may become delayed even when the web interface is accessible.

## Q16. What is GitLab Workhorse?

GitLab Workhorse is a reverse proxy designed to handle specific GitLab HTTP requests efficiently.

It works with the GitLab application and helps process requests such as:

- Git HTTP operations.
- Large file uploads.
- Artifact transfers.
- Certain API requests.

It reduces the amount of heavy request processing handled directly by Rails.

## Q17. What is the difference between GitLab application nodes and GitLab Runner nodes?

| GitLab Server | GitLab Runner |
|---|---|
| Hosts the GitLab platform | Executes CI/CD jobs |
| Manages repositories | Checks out source code |
| Manages users and permissions | Runs scripts and commands |
| Stores pipeline definitions and results | Builds, tests, and deploys applications |
| Provides web and API interfaces | Connects to GitLab to receive jobs |

Runners can run on separate virtual machines, physical servers, Docker hosts, or Kubernetes clusters.

---

# 4. GitLab Installation and Configuration

## Q18. What are the common GitLab installation methods?

Common methods include:

1. Linux package installation using Omnibus GitLab.
2. Docker deployment.
3. Helm chart deployment on Kubernetes.

For many traditional enterprise environments, Omnibus installation on Linux virtual machines is a common choice.

## Q19. What is Omnibus GitLab?

Omnibus GitLab is an installation package that bundles GitLab and many of its required components.

It simplifies installation and configuration.

Typical installation package:

```bash
gitlab-ee
```

Or:

```bash
gitlab-ce
```

The available package depends on the chosen edition and installation method.

## Q20. Where is the main GitLab configuration file?

For Omnibus GitLab:

```bash
/etc/gitlab/gitlab.rb
```

After changing the configuration:

```bash
sudo gitlab-ctl reconfigure
```

This command applies the configuration and manages the required services.

## Q21. How do you check GitLab service status?

```bash
sudo gitlab-ctl status
```

Restart GitLab services:

```bash
sudo gitlab-ctl restart
```

Restart one service:

```bash
sudo gitlab-ctl restart nginx
```

View logs:

```bash
sudo gitlab-ctl tail
```

View a specific service log:

```bash
sudo gitlab-ctl tail puma
sudo gitlab-ctl tail sidekiq
sudo gitlab-ctl tail postgresql
sudo gitlab-ctl tail gitaly
```

## Q22. How do you configure the external URL?

In:

```bash
/etc/gitlab/gitlab.rb
```

Example:

```ruby
external_url 'https://gitlab.example.com'
```

Apply:

```bash
sudo gitlab-ctl reconfigure
```

The external URL is important for generating correct links, redirects, and application URLs.

## Q23. How do you configure HTTPS?

A simplified Omnibus configuration:

```ruby
external_url 'https://gitlab.example.com'

nginx['ssl_certificate'] = "/etc/gitlab/ssl/gitlab.example.com.crt"
nginx['ssl_certificate_key'] = "/etc/gitlab/ssl/gitlab.example.com.key"
```

Apply:

```bash
sudo gitlab-ctl reconfigure
```

Verify the certificate:

```bash
openssl s_client \
  -connect gitlab.example.com:443 \
  -servername gitlab.example.com
```

For production, use certificates issued by the organization's trusted CA or a trusted public CA.

## Q24. How do you configure SMTP?

Example:

```ruby
gitlab_rails['smtp_enable'] = true
gitlab_rails['smtp_address'] = "smtp.example.com"
gitlab_rails['smtp_port'] = 587
gitlab_rails['smtp_user_name'] = "gitlab@example.com"
gitlab_rails['smtp_password'] = "SMTP_PASSWORD"
gitlab_rails['smtp_domain'] = "example.com"
gitlab_rails['smtp_authentication'] = "login"
gitlab_rails['smtp_enable_starttls_auto'] = true
```

Apply:

```bash
sudo gitlab-ctl reconfigure
```

Do not expose real SMTP credentials in shared configuration files or source control.

---

# 5. GitLab Users, Groups, and Permissions

## Q25. What are GitLab users and groups?

A user is an individual account.

A group is a logical collection of users and projects.

Groups help organizations manage:

- Access permissions.
- Projects.
- Subgroups.
- Shared CI/CD variables.
- Group-level settings.

Example:

```text
company/
├── infrastructure/
│   ├── ansible/
│   └── terraform/
├── applications/
│   ├── payment-service/
│   └── customer-service/
└── monitoring/
    ├── prometheus/
    └── grafana/
```

## Q26. Explain GitLab project roles.

Common roles include:

| Role | Main capabilities |
|---|---|
| Guest | Limited project access |
| Planner | Planning-related capabilities, depending on tier |
| Reporter | Read repository and project information |
| Developer | Push code and work with branches |
| Maintainer | Manage most project settings and repository operations |
| Owner | Full group or namespace ownership |

Available roles and exact permissions depend on GitLab version and subscription tier.

## Q27. What is the difference between a group and a project?

A group organizes projects and users.

A project contains a Git repository and related development resources.

A group can contain multiple projects and subgroups.

## Q28. What is LDAP integration?

LDAP integration allows GitLab to authenticate users against an external directory service.

Common integrations include:

- Microsoft Active Directory.
- OpenLDAP.

Benefits:

- Centralized identity management.
- Centralized account lifecycle.
- Reduced local account administration.
- Integration with organizational authentication policies.

## Q29. What is SSO?

Single Sign-On allows users to authenticate through a centralized identity provider.

Common protocols include:

- SAML.
- OAuth 2.0.
- OpenID Connect.

SSO reduces the need for users to maintain separate credentials for every application.

---

# 6. GitLab Repositories and Branching Strategies

## Q30. What is a branching strategy?

A branching strategy defines how developers create, maintain, and merge branches.

Common strategies:

- Git Flow.
- GitHub Flow.
- Trunk-Based Development.
- Release Branching.

## Q31. Explain Git Flow.

A common Git Flow model includes:

| Branch | Purpose |
|---|---|
| `main` | Production-ready code |
| `develop` | Integration branch |
| `feature/*` | New features |
| `release/*` | Release preparation |
| `hotfix/*` | Production fixes |

Example:

```text
main
  |
develop
  |
feature/login
  |
Merge Request
  |
develop
  |
release/1.2.0
  |
main
```

Git Flow can be useful for release-based development, but it may introduce additional branch management overhead.

## Q32. What is Trunk-Based Development?

Trunk-Based Development is a workflow in which developers integrate changes frequently into a shared main branch.

Characteristics:

- Short-lived feature branches.
- Frequent integration.
- Automated testing.
- Small changes.
- Feature flags for incomplete functionality.

Advantages:

- Reduced long-lived branch conflicts.
- Faster integration.
- Continuous delivery compatibility.

## Q33. How do you protect a branch?

In GitLab:

1. Open the project.
2. Navigate to Settings.
3. Open Repository.
4. Find Protected Branches or Branch Rules, depending on the GitLab version.
5. Configure the branch protection rules.

Typical policies:

- Prevent direct pushes to `main`.
- Require merge requests.
- Restrict who can merge.
- Require successful pipeline checks.
- Require approvals where supported.

---

# 7. Merge Requests and Code Review

## Q34. What is a Merge Request?

A Merge Request (MR) is a mechanism for proposing changes from one branch into another.

It allows teams to:

- Review code.
- Discuss changes.
- Run automated pipelines.
- Approve changes.
- Identify conflicts.
- Control integration into protected branches.

## Q35. What is the difference between a Merge Request and a Pull Request?

They serve the same general purpose.

- GitLab uses the term Merge Request.
- GitHub uses the term Pull Request.

Both provide code review and controlled integration workflows.

## Q36. What are Merge Request approvals?

Approvals require designated users to review and approve changes before merging.

Typical policies:

- At least one reviewer.
- Approval from code owners.
- Approval from a designated team.
- Prevent authors from approving their own changes, where supported.
- Reset approvals when new commits are pushed, depending on configuration.

## Q37. What is CODEOWNERS?

`CODEOWNERS` identifies the people or teams responsible for reviewing specific files or directories.

Example:

```text
# All infrastructure files
/infrastructure/ @devops-team

# Kubernetes manifests
/kubernetes/ @platform-team

# Database migrations
/database/ @database-team
```

The exact approval behavior depends on GitLab configuration and available features.

---

# 8. GitLab CI/CD Fundamentals

## Q38. What is CI/CD?

CI/CD is a software delivery methodology.

### Continuous Integration

Developers integrate code changes frequently.

Automated processes validate changes through:

- Compilation.
- Unit tests.
- Integration tests.
- Static analysis.
- Security scanning.

### Continuous Delivery

Code is automatically prepared for deployment, but production release may require manual approval.

### Continuous Deployment

Every qualifying change is automatically deployed to production.

## Q39. What is GitLab CI/CD?

GitLab CI/CD is GitLab's integrated automation system.

It uses a configuration file named:

```text
.gitlab-ci.yml
```

This file defines:

- Stages.
- Jobs.
- Scripts.
- Variables.
- Artifacts.
- Dependencies.
- Rules.
- Environments.
- Deployment behavior.

## Q40. What is a pipeline?

A pipeline is a collection of jobs that GitLab executes according to the CI/CD configuration.

Example:

```text
Pipeline
   |
   +-- Build
   |
   +-- Test
   |
   +-- Security Scan
   |
   +-- Package
   |
   +-- Deploy
```

## Q41. What is a stage?

A stage defines a logical phase of a pipeline.

Example:

```yaml
stages:
  - build
  - test
  - package
  - deploy
```

Jobs in the same stage can run in parallel when resources are available.

Later stages normally wait for earlier stages to complete successfully.

## Q42. What is a job?

A job is an individual unit of work in a pipeline.

Example:

```yaml
build_application:
  stage: build
  script:
    - echo "Building application"
    - mvn clean package
```

## Q43. What is the difference between a job and a stage?

A stage is a pipeline phase.

A job is an executable task assigned to a stage.

One stage can contain multiple jobs.

## Q44. What is a pipeline trigger?

A pipeline can be started by different events:

- Push.
- Merge request.
- Tag.
- Schedule.
- Manual action.
- API request.
- Parent pipeline.
- Downstream pipeline.

The exact behavior is controlled by CI/CD configuration and project settings.

---

# 9. GitLab Runners

## Q45. What is GitLab Runner?

GitLab Runner is an application that executes CI/CD jobs.

It connects to GitLab, receives jobs, executes them, and reports their results.

Runners can be installed on:

- Linux servers.
- Windows servers.
- Docker hosts.
- Kubernetes clusters.
- Cloud infrastructure.

## Q46. What are the common Runner executors?

| Executor | Description |
|---|---|
| Shell | Executes jobs directly on the runner host |
| Docker | Executes jobs inside Docker containers |
| Kubernetes | Creates Kubernetes pods to execute jobs |
| SSH | Executes jobs on remote machines |
| Docker Autoscaler | Uses autoscaling Docker-based execution infrastructure |
| Instance | Uses autoscaled instance-based execution infrastructure |

Executor availability depends on the installed Runner version.

## Q47. What is the difference between Shell and Docker executors?

### Shell Executor

Jobs run directly on the runner machine.

Advantages:

- Simple configuration.
- Direct access to host tools.
- Useful for controlled internal environments.

Disadvantages:

- Jobs can affect the host.
- Dependency conflicts.
- Weaker isolation between jobs.
- Host cleanup is important.

### Docker Executor

Jobs run inside containers.

Advantages:

- Better job isolation.
- Reproducible environments.
- Easier dependency management.
- Different job images can be used.

Disadvantages:

- Docker daemon access must be secured.
- Container networking and storage need configuration.
- Docker socket exposure can create serious security risks.

## Q48. What is a shared runner?

A shared runner is available to multiple projects according to the runner configuration and permissions.

It can reduce infrastructure costs but requires careful security and resource management.

## Q49. What is a specific runner?

A project or group runner is assigned to selected projects or groups.

It is useful when:

- Different teams need separate execution environments.
- Deployment requires access to specific networks.
- Specialized hardware or software is required.
- Sensitive jobs need isolation.

## Q50. What are GitLab Runner tags?

Tags determine which runners are eligible to execute a job.

Example runner tags:

```text
docker
linux
production
kubernetes
```

Job example:

```yaml
deploy_production:
  stage: deploy
  tags:
    - production
  script:
    - echo "Deploying to production"
```

A runner must have matching tags and be permitted to run the job.

## Q51. How do you register a GitLab Runner?

The exact registration workflow depends on the GitLab Runner version.

A typical Linux installation process:

```bash
sudo gitlab-runner register
```

The registration process asks for:

- GitLab instance URL.
- Runner authentication token.
- Description.
- Tags.
- Executor.

Example Docker executor configuration:

```text
URL: https://gitlab.example.com
Executor: docker
Default image: alpine:latest
```

Modern GitLab versions use runner authentication tokens. Do not rely on old registration-token workflows without checking version compatibility.

## Q52. How do you check Runner status?

```bash
sudo gitlab-runner status
```

Check service:

```bash
sudo systemctl status gitlab-runner
```

Restart:

```bash
sudo systemctl restart gitlab-runner
```

View logs:

```bash
sudo journalctl -u gitlab-runner -f
```

Check version:

```bash
gitlab-runner --version
```

---

# 10. `.gitlab-ci.yml` Configuration

## Q53. What is `.gitlab-ci.yml`?

It is the main GitLab CI/CD configuration file.

It is normally stored in the root of the repository.

Example:

```yaml
stages:
  - build
  - test
  - deploy

build:
  stage: build
  script:
    - echo "Building application"

test:
  stage: test
  script:
    - echo "Running tests"

deploy:
  stage: deploy
  script:
    - echo "Deploying application"
```

## Q54. Explain `script`.

`script` contains the commands executed by a job.

Example:

```yaml
build:
  stage: build
  script:
    - npm install
    - npm run build
```

## Q55. What is `before_script`?

`before_script` defines commands executed before the main script.

Example:

```yaml
default:
  before_script:
    - echo "Preparing environment"

build:
  script:
    - echo "Building application"
```

## Q56. What is `after_script`?

`after_script` defines commands executed after the main job script.

Example:

```yaml
test:
  script:
    - ./run-tests.sh
  after_script:
    - echo "Collecting cleanup information"
```

It can be useful for cleanup and diagnostic tasks.

Do not assume `after_script` runs in the same shell session as `script`.

## Q57. What is `image`?

`image` defines the Docker image used by supported executors such as Docker and Kubernetes.

Example:

```yaml
build:
  image: maven:3.9-eclipse-temurin-21
  script:
    - mvn clean package
```

## Q58. What is `services`?

`services` starts additional containers that are accessible to the job.

Example:

```yaml
test:
  image: docker:27
  services:
    - name: docker:27-dind
      alias: docker
  variables:
    DOCKER_HOST: tcp://docker:2376
    DOCKER_TLS_CERTDIR: "/certs"
  script:
    - docker info
```

Docker-in-Docker requires appropriate Runner configuration, TLS settings, and security controls.

## Q59. What is `variables`?

Variables provide reusable configuration values.

Example:

```yaml
variables:
  APP_NAME: "payment-service"
  ENVIRONMENT: "development"

build:
  script:
    - echo "$APP_NAME"
    - echo "$ENVIRONMENT"
```

Sensitive values should be configured as protected and masked CI/CD variables where appropriate, rather than hardcoded in YAML.

## Q60. What is `rules`?

`rules` controls whether a job is included in a pipeline.

Example:

```yaml
deploy_production:
  stage: deploy
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
    - when: never
  script:
    - ./deploy.sh
```

Rules are evaluated in order. The first matching rule determines the job behavior.

## Q61. What is the difference between `only/except` and `rules`?

`only` and `except` are older job-selection mechanisms.

`rules` is more flexible and supports:

- Conditional expressions.
- File-change conditions.
- Pipeline source conditions.
- Manual job behavior.
- Job variable definitions.

For new configurations, prefer `rules`.

## Q62. What is `needs`?

`needs` allows a job to depend on specific jobs instead of waiting for the entire previous stage.

Example:

```yaml
stages:
  - build
  - test
  - deploy

build_api:
  stage: build
  script:
    - echo "Build API"

build_ui:
  stage: build
  script:
    - echo "Build UI"

test_api:
  stage: test
  needs:
    - build_api
  script:
    - echo "Test API"

test_ui:
  stage: test
  needs:
    - build_ui
  script:
    - echo "Test UI"
```

This can reduce pipeline execution time.

## Q63. What is `allow_failure`?

It allows a job to fail without necessarily failing the entire pipeline.

Example:

```yaml
security_report:
  stage: test
  allow_failure: true
  script:
    - ./optional-security-check.sh
```

Use it carefully. Critical quality and security checks should not be made optional without a clear policy.

## Q64. What is `when: manual`?

It creates a manual job that requires user interaction.

Example:

```yaml
deploy_production:
  stage: deploy
  when: manual
  script:
    - ./deploy-production.sh
```

Manual deployment jobs can be combined with protected environments and authorization policies.

## Q65. What is `retry`?

`retry` allows GitLab to retry a job after eligible failures.

Example:

```yaml
integration_test:
  script:
    - ./integration-test.sh
  retry:
    max: 2
    when:
      - runner_system_failure
      - stuck_or_timeout_failure
```

Avoid retrying every failure blindly. Application errors and invalid configurations usually require investigation rather than automatic retries.

---

# 11. Pipelines, Jobs, Stages, and Artifacts

## Q66. What are artifacts?

Artifacts are files produced by jobs and stored by GitLab.

Examples:

- Compiled binaries.
- Test reports.
- Coverage reports.
- Build packages.
- Deployment manifests.

Example:

```yaml
build:
  stage: build
  script:
    - mkdir -p output
    - echo "application" > output/app.txt
  artifacts:
    paths:
      - output/
    expire_in: 7 days
```

## Q67. What is the difference between artifacts and cache?

| Artifacts | Cache |
|---|---|
| Transfers job outputs | Reuses dependencies or downloaded files |
| Used for reports and build outputs | Used to improve performance |
| Can be downloaded from job results | May be reused by later jobs or pipelines |
| Has artifact expiration policies | Has cache key and lifecycle behavior |

Example cache:

```yaml
build:
  cache:
    key: npm-dependencies
    paths:
      - node_modules/
  script:
    - npm ci
    - npm run build
```

Do not use cache as the only reliable mechanism for transferring required build outputs.

## Q68. How do you download artifacts from another job?

Using `needs`:

```yaml
build:
  stage: build
  script:
    - mkdir -p dist
    - echo "build output" > dist/app.txt
  artifacts:
    paths:
      - dist/

deploy:
  stage: deploy
  needs:
    - job: build
      artifacts: true
  script:
    - ls -la dist/
```

## Q69. What are pipeline artifacts expiration settings?

Artifacts can have an expiration period:

```yaml
artifacts:
  paths:
    - dist/
  expire_in: 30 days
```

Retention policies should consider storage capacity, compliance, and release requirements.

## Q70. What is a child pipeline?

A child pipeline is a pipeline triggered by another pipeline.

It helps organize large CI/CD configurations into smaller, reusable parts.

Example:

```yaml
stages:
  - build
  - component-pipelines

trigger_backend:
  stage: component-pipelines
  trigger:
    include:
      - local: backend/.gitlab-ci.yml
    strategy: depend
```

The supported trigger strategies and syntax should be checked against the installed GitLab version.

## Q71. What is a multi-project pipeline?

A multi-project pipeline triggers a pipeline in another GitLab project.

Example:

```yaml
trigger_deployment:
  stage: deploy
  trigger:
    project: infrastructure/deployment
    branch: main
```

This is useful when application build and deployment processes are maintained in separate repositories.

## Q72. What is a scheduled pipeline?

A scheduled pipeline runs automatically according to a schedule.

Common use cases:

- Nightly tests.
- Dependency checks.
- Scheduled security scans.
- Periodic cleanup.
- Database maintenance workflows.

Schedules can be configured from the project's CI/CD pipeline schedules section.

---

# 12. Variables and Secrets Management

## Q73. What are predefined CI/CD variables?

GitLab provides predefined variables that contain pipeline and project information.

Examples:

```bash
CI_PROJECT_NAME
CI_PROJECT_PATH
CI_PROJECT_DIR
CI_COMMIT_SHA
CI_COMMIT_SHORT_SHA
CI_COMMIT_BRANCH
CI_COMMIT_TAG
CI_PIPELINE_ID
CI_PIPELINE_SOURCE
CI_JOB_ID
CI_REGISTRY
CI_REGISTRY_IMAGE
```

Example:

```yaml
build:
  script:
    - echo "Project: $CI_PROJECT_NAME"
    - echo "Commit: $CI_COMMIT_SHORT_SHA"
    - echo "Pipeline: $CI_PIPELINE_ID"
```

## Q74. Where can CI/CD variables be defined?

Variables can be defined at different levels:

- Instance level.
- Group level.
- Project level.
- Pipeline level.
- Job level.
- In the `.gitlab-ci.yml` file.

The effective value depends on variable precedence and the pipeline context.

Avoid assuming that a variable defined at one level always overrides another. Consult the documentation for the installed GitLab version.

## Q75. What is a masked variable?

A masked variable prevents its value from being displayed in job logs under supported conditions.

It is useful for protecting secrets such as:

- Passwords.
- Tokens.
- API keys.
- Private credentials.

Masking is not a complete security boundary. A malicious job can still exfiltrate an accessible secret.

## Q76. What is a protected variable?

A protected variable is available only to pipelines running in permitted protected contexts, such as protected branches or tags.

This is important for production credentials.

## Q77. How do you manage secrets securely?

Recommended approaches:

1. Use GitLab CI/CD protected and masked variables.
2. Use external secret managers where appropriate.
3. Use short-lived credentials.
4. Restrict production secrets to protected branches and environments.
5. Apply least privilege.
6. Rotate credentials periodically.
7. Avoid printing secrets in logs.
8. Never commit credentials to Git repositories.

For enterprise environments, consider integrating Vault or another approved secrets-management system.

---

# 13. Docker Integration

## Q78. How do you build a Docker image in GitLab CI/CD?

Example:

```yaml
stages:
  - build

build_image:
  stage: build
  image: docker:27
  services:
    - name: docker:27-dind
      alias: docker
  variables:
    DOCKER_HOST: tcp://docker:2376
    DOCKER_TLS_CERTDIR: "/certs"
  script:
    - docker info
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
```

This example requires a Runner configured to support Docker-in-Docker.

## Q79. What is GitLab Container Registry?

GitLab Container Registry is an integrated registry for storing and distributing container images.

Typical image path:

```text
registry.gitlab.example.com/group/project/image:tag
```

Example:

```bash
docker login registry.gitlab.example.com

docker build -t registry.gitlab.example.com/group/app:1.0.0 .

docker push registry.gitlab.example.com/group/app:1.0.0
```

In CI/CD, use the predefined registry variables and an appropriately authorized authentication mechanism.

## Q80. How do you authenticate to GitLab Container Registry from a pipeline?

Example:

```yaml
build_image:
  image: docker:27
  services:
    - name: docker:27-dind
      alias: docker
  variables:
    DOCKER_HOST: tcp://docker:2376
    DOCKER_TLS_CERTDIR: "/certs"
  script:
    - echo "$CI_REGISTRY_PASSWORD" |
      docker login "$CI_REGISTRY" \
        -u "$CI_REGISTRY_USER" \
        --password-stdin
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
```

The predefined registry credentials must have sufficient permissions.

## Q81. How do you tag Docker images correctly?

A useful production approach is to use immutable identifiers.

Example:

```bash
IMAGE_TAG="${CI_COMMIT_SHORT_SHA}"

docker build \
  -t "$CI_REGISTRY_IMAGE:$IMAGE_TAG" .

docker push "$CI_REGISTRY_IMAGE:$IMAGE_TAG"
```

For releases:

```text
1.0.0
1.0.1
2.0.0
```

Avoid relying only on the `latest` tag because it does not uniquely identify a build.

---

# 14. Kubernetes Integration

## Q82. How does GitLab integrate with Kubernetes?

GitLab can integrate with Kubernetes to support:

- Application deployment.
- Kubernetes-based Runner execution.
- Environment management.
- GitOps workflows.
- Deployment automation.

The exact integration method depends on GitLab version and architecture.

## Q83. How do you deploy an application to Kubernetes from GitLab CI/CD?

Example:

```yaml
stages:
  - build
  - deploy

deploy_to_kubernetes:
  stage: deploy
  image: bitnami/kubectl:latest
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
  script:
    - kubectl version --client
    - kubectl apply -f kubernetes/
    - kubectl rollout status deployment/my-app -n production
```

This example assumes the Runner has an approved and secure Kubernetes authentication configuration.

Do not store an unrestricted Kubernetes administrator kubeconfig as a normal project variable.

## Q84. How should Kubernetes credentials be managed?

Recommended practices:

- Use dedicated service accounts or workload identity.
- Grant only required RBAC permissions.
- Use short-lived credentials where supported.
- Restrict deployment jobs to protected branches.
- Separate development and production access.
- Audit deployment activity.
- Avoid cluster-admin permissions for normal deployments.

## Q85. What is GitOps?

GitOps is an operational model in which Git repositories define the desired state of infrastructure and applications.

A GitOps controller continuously reconciles the actual environment with the desired state stored in Git.

Common tools:

- Argo CD.
- Flux.

GitLab can be used as the Git repository and CI pipeline platform in a GitOps architecture.

---

# 15. Deployment Strategies

## Q86. What is a rolling deployment?

A rolling deployment gradually replaces old application instances with new instances.

Advantages:

- Reduced downtime.
- Gradual rollout.
- Controlled resource replacement.

Example Kubernetes deployment:

```bash
kubectl set image deployment/my-app \
  my-app=registry.example.com/my-app:v2 \
  -n production

kubectl rollout status deployment/my-app -n production
```

## Q87. What is a Blue-Green deployment?

Blue-Green deployment maintains two environments:

- Blue: Current production.
- Green: New release.

The new version is deployed and validated in Green before traffic is switched.

Advantages:

- Fast rollback.
- Reduced deployment risk.
- Clear separation between versions.

Disadvantages:

- Requires additional resources.
- Database compatibility must be managed carefully.

## Q88. What is a Canary deployment?

Canary deployment releases a new version to a small percentage of users before expanding traffic.

Example:

```text
95% traffic -> Version 1
5% traffic  -> Version 2
```

If monitoring indicates problems, the rollout can be stopped or rolled back.

## Q89. How do you implement manual production deployment?

Example:

```yaml
stages:
  - build
  - test
  - deploy

deploy_production:
  stage: deploy
  environment:
    name: production
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
  script:
    - ./deploy-production.sh
```

Production deployments should also use protected environments and appropriate authorization controls.

## Q90. What is an environment in GitLab?

An environment represents a deployment target.

Examples:

- Development.
- Testing.
- Staging.
- Production.

Example:

```yaml
deploy_staging:
  stage: deploy
  environment:
    name: staging
    url: https://staging.example.com
  script:
    - ./deploy-staging.sh
```

GitLab can track deployments associated with configured environments.

---

# 16. GitLab Security and DevSecOps

## Q91. What is DevSecOps?

DevSecOps integrates security practices into the entire software delivery lifecycle.

Security is not limited to a final testing phase.

It includes:

- Secure coding.
- Dependency scanning.
- Static analysis.
- Secret detection.
- Container image scanning.
- Infrastructure scanning.
- Dynamic application security testing.
- Access control.
- Deployment security.

## Q92. What is SAST?

Static Application Security Testing analyzes source code to identify potential security vulnerabilities without executing the application.

Examples:

- SQL injection patterns.
- Unsafe input handling.
- Hardcoded credentials.
- Insecure coding practices.

## Q93. What is DAST?

Dynamic Application Security Testing tests a running application to identify vulnerabilities.

It can detect issues such as:

- Runtime security weaknesses.
- Authentication problems.
- Common web application vulnerabilities.
- Insecure HTTP behavior.

## Q94. What is Dependency Scanning?

Dependency scanning identifies known vulnerabilities in third-party libraries and packages.

For example, it can identify vulnerable versions of:

- Maven dependencies.
- npm packages.
- Python packages.
- Other supported package ecosystems.

## Q95. What is Container Scanning?

Container scanning analyzes container images for known vulnerabilities.

It can identify:

- Vulnerable operating system packages.
- Vulnerable application dependencies.
- Known security issues in image components.

## Q96. What is Secret Detection?

Secret detection searches source code and repository content for exposed secrets.

Examples:

- API tokens.
- Passwords.
- Private keys.
- Cloud credentials.

If a secret is committed accidentally, removing it from the latest commit is not sufficient. The credential should be revoked or rotated.

## Q97. How do you secure GitLab CI/CD pipelines?

Important controls:

1. Protect production branches.
2. Restrict production deployment permissions.
3. Use protected environments.
4. Use protected and masked variables.
5. Avoid privileged runners unless necessary.
6. Isolate runners for sensitive workloads.
7. Avoid exposing Docker sockets unnecessarily.
8. Scan dependencies and container images.
9. Use least-privilege credentials.
10. Audit pipeline and deployment activity.
11. Review external CI/CD templates.
12. Pin critical dependencies and images to trusted versions.

---

# 17. GitLab Backup and Restore

## Q98. How do you back up GitLab?

For Omnibus GitLab:

```bash
sudo gitlab-backup create
```

Backup configuration and secrets must also be protected separately.

Important files include:

```text
/etc/gitlab/gitlab.rb
/etc/gitlab/gitlab-secrets.json
```

The backup command does not replace a complete infrastructure backup strategy.

## Q99. Where are GitLab backups stored?

The default backup directory for Omnibus installations is commonly:

```text
/var/opt/gitlab/backups/
```

Check the configured backup path:

```bash
sudo grep -n "backup_path" /etc/gitlab/gitlab.rb
```

## Q100. How do you restore a GitLab backup?

A simplified Omnibus restore process:

1. Install a compatible GitLab version.
2. Stop the relevant application services.
3. Ensure the backup file is available.
4. Restore the backup.
5. Restore the configuration and secrets securely.
6. Reconfigure GitLab.
7. Verify application functionality.

Example:

```bash
sudo gitlab-ctl stop puma
sudo gitlab-ctl stop sidekiq
```

Restore:

```bash
sudo gitlab-backup restore BACKUP=<backup_timestamp>
```

Apply configuration:

```bash
sudo gitlab-ctl reconfigure
```

Restart:

```bash
sudo gitlab-ctl restart
```

Important:

The restore procedure and service handling must match the installed GitLab version and backup type. Database and application version compatibility is critical.

## Q101. Why should `/etc/gitlab/gitlab-secrets.json` be backed up?

It contains encryption-related secrets required by GitLab to access certain protected application data.

If the secrets file is lost, some encrypted data may become inaccessible even if the database backup is available.

## Q102. How do you verify backups?

A successful backup command is not enough.

A reliable backup strategy includes:

- Scheduled backups.
- Off-host storage.
- Encryption.
- Access control.
- Retention policies.
- Backup integrity checks.
- Periodic restore testing.
- Documented recovery procedures.

---

# 18. Monitoring and Troubleshooting

## Q103. How do you monitor GitLab?

GitLab monitoring can include:

- CPU usage.
- Memory usage.
- Disk utilization.
- Disk I/O.
- Network traffic.
- PostgreSQL performance.
- Redis performance.
- Puma and Sidekiq health.
- Gitaly performance.
- Runner availability.
- Pipeline execution duration.
- Job failure rates.
- Storage consumption.

Common monitoring tools:

- Prometheus.
- Grafana.
- Alertmanager.
- Node Exporter.
- GitLab's built-in monitoring capabilities.

## Q104. How do you check GitLab health?

For Omnibus installations:

```bash
sudo gitlab-ctl status
```

Run the GitLab health check:

```bash
sudo gitlab-rake gitlab:check
```

Check application information:

```bash
sudo gitlab-rake gitlab:env:info
```

Run the supported application health endpoints where enabled:

```bash
curl -k https://gitlab.example.com/-/health
```

```bash
curl -k https://gitlab.example.com/-/readiness
```

Health endpoint availability and behavior depend on GitLab version and configuration.

## Q105. Where are GitLab logs stored?

Common Omnibus log locations:

```text
/var/log/gitlab/
```

Examples:

```text
/var/log/gitlab/nginx/
/var/log/gitlab/gitlab-rails/
/var/log/gitlab/puma/
/var/log/gitlab/sidekiq/
/var/log/gitlab/gitaly/
/var/log/gitlab/postgresql/
```

Useful commands:

```bash
sudo gitlab-ctl tail
```

```bash
sudo gitlab-ctl tail nginx
```

```bash
sudo gitlab-ctl tail gitlab-rails
```

## Q106. How do you troubleshoot a GitLab web interface that is unavailable?

Check in this order:

1. DNS resolution.
2. Network connectivity.
3. Load balancer.
4. TLS certificate.
5. NGINX.
6. Puma.
7. PostgreSQL.
8. Redis.
9. Disk space.
10. Application logs.

Commands:

```bash
getent hosts gitlab.example.com

curl -vk https://gitlab.example.com/

df -h

free -h

sudo gitlab-ctl status

sudo gitlab-ctl tail nginx

sudo gitlab-ctl tail puma
```

Do not restart every service immediately. Identify the failing layer first.

## Q107. How do you troubleshoot a failed GitLab Runner?

Check the Runner service:

```bash
sudo systemctl status gitlab-runner
```

Check logs:

```bash
sudo journalctl -u gitlab-runner -n 200 --no-pager
```

Check connectivity:

```bash
curl -vk https://gitlab.example.com/
```

Check configuration:

```bash
sudo cat /etc/gitlab-runner/config.toml
```

Check version:

```bash
gitlab-runner --version
```

Common causes:

- Runner service stopped.
- Incorrect URL.
- Invalid authentication token.
- Network or DNS failure.
- TLS certificate trust issue.
- Runner paused or disabled.
- Incorrect tags.
- Executor configuration error.

## Q108. How do you troubleshoot a pipeline stuck in Pending?

Check:

1. Is a runner available?
2. Is the runner active?
3. Does the runner have matching tags?
4. Is the runner permitted to run protected jobs?
5. Are concurrent job limits exhausted?
6. Are there capacity or resource constraints?
7. Is the runner able to communicate with GitLab?

For a job with tags:

```yaml
build:
  tags:
    - docker
  script:
    - echo "Build"
```

The selected runner must be configured with the required tag.

## Q109. Why does a pipeline fail with `Permission denied`?

Possible causes:

- Incorrect file permissions.
- Missing executable permission.
- Wrong user.
- Missing `sudo` permission.
- Restricted container filesystem.
- SSH key permission problems.
- Insufficient deployment permissions.

Check:

```bash
ls -l deploy.sh

chmod +x deploy.sh
```

For SSH keys:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
```

Do not solve permission issues by granting unrestricted root access to every job.

## Q110. Why does a Docker build fail with `Cannot connect to the Docker daemon`?

Possible causes:

- Docker daemon is unavailable.
- Docker-in-Docker service failed.
- Incorrect `DOCKER_HOST`.
- TLS configuration mismatch.
- Runner executor does not support the configured workflow.
- Missing permissions.

Check:

```bash
docker info

docker version

env | grep DOCKER
```

Verify the Runner's Docker service and executor configuration.

## Q111. Why does a job fail with `x509: certificate signed by unknown authority`?

This usually indicates that the container or Runner does not trust the certificate issuer.

Possible causes:

- Missing internal CA certificate.
- Incorrect certificate chain.
- Expired certificate.
- Incorrect hostname.
- Different CA trust stores between host and job container.

The correct solution is to install the organization's trusted CA certificate in the relevant trust store.

Avoid disabling TLS verification as a permanent workaround.

---

# 19. Advanced and Senior-Level Questions

## Q112. How would you design a highly available GitLab architecture?

A production architecture should consider the availability of every critical component.

A conceptual distributed architecture:

```text
                    Users
                      |
                Load Balancer
                      |
          +-----------+-----------+
          |                       |
     GitLab App 1            GitLab App 2
          |                       |
          +-----------+-----------+
                      |
        +-------------+-------------+
        |             |             |
    PostgreSQL      Redis         Gitaly
      HA             HA         Repository
        |             |          Storage
        +-------------+-------------+
                      |
                Object Storage
                      |
              GitLab Runners
```

Important design considerations:

- Multiple application nodes.
- Database high availability.
- Redis availability.
- Gitaly storage architecture.
- Object storage.
- Load balancing.
- Network segmentation.
- TLS.
- Backup and disaster recovery.
- Monitoring and alerting.
- Capacity planning.

A highly available design must be validated against GitLab's supported reference architectures for the selected version and scale.

## Q113. How do you scale GitLab?

Scaling options include:

### Vertical scaling

Increase:

- CPU.
- RAM.
- Storage performance.
- Network capacity.

### Horizontal scaling

Add:

- Application nodes.
- Sidekiq capacity.
- Gitaly nodes.
- Runner capacity.
- Database resources according to the supported topology.

### Operational improvements

- Move supported data to object storage.
- Optimize CI/CD workloads.
- Reduce unnecessary artifact retention.
- Separate Runner workloads.
- Monitor database and storage bottlenecks.

## Q114. How do you separate GitLab application workloads from CI/CD workloads?

GitLab application services and GitLab Runners should generally be operated as separate workloads.

Benefits:

- Better resource isolation.
- Reduced impact from heavy builds.
- Independent scaling.
- Better security boundaries.
- Easier capacity planning.

A CI/CD job should not consume all resources on the GitLab application server.

## Q115. How do you optimize GitLab CI/CD performance?

Important techniques:

1. Use parallel jobs.
2. Use `needs` to reduce unnecessary stage waiting.
3. Cache dependencies.
4. Use appropriate Docker images.
5. Avoid unnecessary downloads.
6. Use artifact expiration policies.
7. Use efficient Runner executors.
8. Scale Runner concurrency carefully.
9. Separate workloads by resource requirements.
10. Avoid repeated installation of the same dependencies.

Example:

```yaml
test:
  stage: test
  parallel: 4
  script:
    - ./run-tests.sh
```

The test script must support the parallel execution model.

## Q116. How do you manage multiple GitLab environments?

A common enterprise model:

```text
Development
     |
Testing
     |
Staging
     |
Production
```

Each environment should have:

- Separate deployment configuration.
- Separate credentials.
- Appropriate permissions.
- Environment-specific variables.
- Deployment validation.
- Monitoring.
- Rollback procedures.

Production access should be more restrictive than development access.

## Q117. How do you implement CI/CD across multiple repositories?

Common approaches:

- Shared CI templates.
- Centralized pipeline projects.
- Reusable components.
- Multi-project pipelines.
- Parent-child pipelines.

Example:

```yaml
include:
  - project: "platform/ci-templates"
    ref: "v1.0.0"
    file: "/templates/docker-build.yml"
```

Pin shared templates to trusted versions or immutable references to reduce unexpected pipeline changes.

## Q118. How do you manage CI/CD templates centrally?

Create a dedicated repository:

```text
platform/
└── ci-templates/
    ├── templates/
    │   ├── build.yml
    │   ├── test.yml
    │   ├── docker.yml
    │   └── deploy.yml
    └── README.md
```

Projects can include templates:

```yaml
include:
  - project: "platform/ci-templates"
    ref: "v1.0.0"
    file:
      - "/templates/build.yml"
      - "/templates/docker.yml"
```

Benefits:

- Standardization.
- Reduced duplication.
- Centralized maintenance.
- Easier policy enforcement.

## Q119. How do you manage database migrations in CI/CD?

A reliable approach:

1. Build the application.
2. Run automated tests.
3. Validate migration scripts.
4. Back up critical data where appropriate.
5. Execute migrations with controlled permissions.
6. Deploy application code.
7. Validate application health.
8. Monitor errors.

Prefer backward-compatible migration strategies.

Avoid deployments where the new application version requires a database schema change that immediately breaks the currently running version.

## Q120. How do you implement rollback?

Rollback depends on the deployment model.

For containerized applications:

```bash
kubectl rollout undo deployment/my-app -n production
```

For a previous image:

```bash
kubectl set image deployment/my-app \
  my-app=registry.example.com/my-app:previous-version \
  -n production
```

For GitLab pipelines, retain release metadata and immutable image tags so that previous versions can be redeployed.

Database rollback requires separate planning. Reverting application code does not automatically reverse database migrations.

---

# 20. Real-World Production Scenarios

## Scenario 1: Pipeline Is Stuck in Pending

### Situation

A developer pushes code, but the pipeline remains in Pending.

### Investigation

Check the job's Runner requirements:

```yaml
build:
  tags:
    - docker
  script:
    - echo "Building"
```

Check Runner service:

```bash
sudo systemctl status gitlab-runner
```

Check Runner logs:

```bash
sudo journalctl -u gitlab-runner -n 100 --no-pager
```

Check the GitLab UI:

- Is the Runner online?
- Is it enabled for the project?
- Does it have the required tags?
- Is it allowed to execute protected branch jobs?
- Has its concurrency limit been reached?

### Common root causes

- No matching Runner.
- Runner is offline.
- Incorrect tags.
- Runner is paused.
- Protected branch restrictions.
- Runner capacity exhausted.

### Solution

Correct Runner registration, availability, tags, or permissions.

Do not modify the job tags randomly without understanding the intended execution environment.

---

## Scenario 2: Pipeline Fails Because of an Internal TLS Certificate

### Situation

A CI job downloads dependencies from an internal repository.

The job fails:

```text
x509: certificate signed by unknown authority
```

### Investigation

Check the certificate:

```bash
openssl s_client \
  -connect repo.example.com:443 \
  -servername repo.example.com
```

Check whether the container trusts the internal CA:

```bash
ls -l /etc/ssl/certs/
```

### Root cause

The Runner host may trust the internal CA, but the job container may not.

The host and container have separate certificate trust stores.

### Solution

Provide the organization's CA certificate to the job image or build a trusted base image.

For Debian-based images, a common approach is:

```dockerfile
FROM debian:bookworm-slim

COPY company-root-ca.crt \
  /usr/local/share/ca-certificates/company-root-ca.crt

RUN apt-get update && \
    apt-get install -y ca-certificates && \
    update-ca-certificates
```

For other Linux distributions, use their appropriate certificate installation commands.

Validate certificate trust inside the job container.

---

## Scenario 3: Docker Image Push Fails with Authentication Error

### Situation

The build job successfully creates an image but fails during push.

Example:

```text
denied: access forbidden
```

### Investigation

Check the registry variables:

```bash
echo "$CI_REGISTRY"
echo "$CI_REGISTRY_IMAGE"
```

Do not print passwords or tokens.

Check authentication:

```bash
echo "$CI_REGISTRY_PASSWORD" |
docker login "$CI_REGISTRY" \
  -u "$CI_REGISTRY_USER" \
  --password-stdin
```

### Possible root causes

- Invalid credentials.
- Insufficient registry permissions.
- Incorrect image path.
- Project registry disabled.
- Incorrect token scope.
- Registry connectivity problem.

### Solution

Use the correct GitLab registry variables and a credential with the required permissions.

Verify that the destination image belongs to the expected project or namespace.

---

## Scenario 4: Production Deployment Runs from an Incorrect Branch

### Situation

A production deployment job is executed from a development branch.

### Root cause

The pipeline rules are too broad or the production job has no proper branch restrictions.

### Incorrect configuration

```yaml
deploy_production:
  stage: deploy
  script:
    - ./deploy.sh
```

### Improved configuration

```yaml
deploy_production:
  stage: deploy
  environment:
    name: production
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
    - when: never
  script:
    - ./deploy.sh
```

### Additional controls

- Protect the `main` branch.
- Protect the production environment.
- Restrict deployment permissions.
- Use production-only credentials.
- Require appropriate approval.

A manual job alone is not a complete production security policy.

---

## Scenario 5: GitLab Runner Is Offline

### Situation

The Runner previously executed jobs successfully but is now offline.

### Investigation

On the Runner host:

```bash
sudo systemctl status gitlab-runner

sudo journalctl \
  -u gitlab-runner \
  -n 200 \
  --no-pager
```

Check network connectivity:

```bash
getent hosts gitlab.example.com

curl -vk https://gitlab.example.com/
```

Check Runner configuration:

```bash
sudo cat /etc/gitlab-runner/config.toml
```

Check system resources:

```bash
df -h

free -h

uptime
```

### Possible causes

- Network outage.
- DNS failure.
- TLS trust problem.
- Runner authentication issue.
- Service stopped.
- Disk full.
- Runner configuration changed.

### Solution

Resolve the actual cause and restart the service only when appropriate:

```bash
sudo systemctl restart gitlab-runner
```

Verify the Runner returns online in GitLab.

---

## Scenario 6: Pipeline Takes Too Long

### Situation

A pipeline takes 40 minutes to complete.

### Investigation

Review:

- Job duration.
- Queue time.
- Dependency download time.
- Build time.
- Test execution time.
- Artifact upload time.
- Runner resource utilization.

### Common problems

- Jobs execute sequentially unnecessarily.
- Dependencies are downloaded repeatedly.
- Runner CPU or memory is insufficient.
- Docker images are too large.
- Tests are not parallelized.
- Artifacts contain unnecessary files.

### Solution

Use dependency caching:

```yaml
build:
  cache:
    key: maven-dependencies
    paths:
      - .m2/repository/
  script:
    - mvn -B clean package
```

Use job dependencies:

```yaml
test_api:
  stage: test
  needs:
    - build_api
  script:
    - ./test-api.sh
```

Scale Runner resources based on measured demand.

---

## Scenario 7: GitLab Web Interface Is Slow

### Situation

Users report that GitLab pages load slowly.

### Investigation

Check system resources:

```bash
top

free -h

df -h

iostat -xz 1 5
```

Check GitLab components:

```bash
sudo gitlab-ctl status
```

Check logs:

```bash
sudo gitlab-ctl tail puma

sudo gitlab-ctl tail sidekiq

sudo gitlab-ctl tail postgresql
```

### Potential causes

- High PostgreSQL load.
- Slow storage.
- Sidekiq backlog.
- Insufficient Puma workers.
- CPU or memory exhaustion.
- Heavy Git operations.
- Network or load balancer issues.

### Solution

Identify the bottleneck before increasing resources.

Review PostgreSQL performance, application metrics, storage latency, and request patterns.

---

## Scenario 8: GitLab Disk Space Is Almost Full

### Situation

GitLab server disk usage reaches 95%.

### Investigation

```bash
df -h

du -xhd1 /var/opt/gitlab 2>/dev/null | sort -h

du -xhd1 /var/log/gitlab 2>/dev/null | sort -h
```

Check:

- Repository storage.
- CI artifacts.
- Container Registry.
- Uploads.
- Logs.
- Backup files.
- Temporary files.

### Solution

1. Identify the largest storage consumers.
2. Review artifact retention.
3. Review container image cleanup policies.
4. Archive or remove approved obsolete backups.
5. Configure appropriate log retention.
6. Expand storage if required.
7. Verify GitLab functionality after cleanup.

Never delete repository or database files manually to recover disk space.

---

## Scenario 9: GitLab Backup Succeeds but Restore Fails

### Situation

A backup was created successfully, but restoration fails on another server.

### Possible causes

- GitLab version mismatch.
- Missing encryption secrets.
- Incomplete backup.
- Incorrect file permissions.
- Database compatibility issues.
- Missing external storage data.
- Incorrect restore procedure.

### Investigation

Check installed version:

```bash
sudo gitlab-rake gitlab:env:info
```

Check backup files:

```bash
ls -lh /var/opt/gitlab/backups/
```

Check configuration:

```bash
sudo ls -l /etc/gitlab/
```

### Solution

Use a compatible GitLab version and follow the supported restore procedure.

Restore and verify encryption secrets and all required external storage data.

Perform periodic restore tests instead of relying only on backup job success.

---

## Scenario 10: Developer Accidentally Commits a Password

### Situation

A developer commits a production password into a Git repository.

### Immediate actions

1. Revoke or rotate the exposed password.
2. Identify where the credential was used.
3. Check access logs for suspicious activity.
4. Notify the responsible security team.
5. Remove the secret from the repository history if required.
6. Add secret detection and preventive controls.

### Important

Removing a password from the latest commit does not make the credential safe.

Git history may still contain the original value.

Rotate the secret first.

---

## Scenario 11: Pipeline Works on One Runner but Fails on Another

### Situation

The same pipeline succeeds on Runner A but fails on Runner B.

### Investigation

Compare:

```bash
gitlab-runner --version

docker version

docker info

uname -a

df -h

free -h
```

Compare:

- Runner executor.
- Runner tags.
- Operating system.
- Docker version.
- CPU architecture.
- Installed dependencies.
- Network access.
- CA certificates.
- Environment variables.

### Root cause

The runners do not provide equivalent execution environments.

### Solution

Use controlled and versioned job images.

Avoid depending on manually installed host packages when the job can use a reproducible container image.

---

## Scenario 12: Deployment Succeeds but Application Is Unavailable

### Situation

The GitLab deployment job finishes successfully, but users cannot access the application.

### Investigation

Check Kubernetes resources:

```bash
kubectl get pods -n production

kubectl get deployments -n production

kubectl get services -n production

kubectl get ingress -n production
```

Check rollout:

```bash
kubectl rollout status deployment/my-app -n production
```

Check application logs:

```bash
kubectl logs deployment/my-app -n production --tail=100
```

Check events:

```bash
kubectl get events -n production \
  --sort-by=.metadata.creationTimestamp
```

### Possible causes

- Application startup failure.
- Incorrect image.
- Missing configuration.
- Missing secrets.
- Failed readiness probe.
- Service selector mismatch.
- Ingress configuration problem.
- Database connectivity failure.

### Solution

A successful CI/CD job only confirms that its configured commands completed successfully.

It does not automatically prove that the application is healthy.

Add deployment health checks and post-deployment validation.

---

# 21. Best Practices

## 21.1 Repository Management

- Use meaningful repository names.
- Define branch protection policies.
- Require merge requests for important branches.
- Use CODEOWNERS.
- Keep repositories organized.
- Avoid committing generated files unnecessarily.
- Never commit credentials.
- Use tags for releases.

## 21.2 CI/CD Pipeline Design

- Keep pipelines simple and maintainable.
- Separate build, test, security, and deployment stages.
- Reuse centralized templates.
- Use `needs` to improve execution time.
- Use artifacts for required build outputs.
- Use cache for reusable dependencies.
- Avoid unnecessary pipeline execution.
- Use immutable artifact and image versions.

## 21.3 Runner Management

- Separate application servers from Runner workloads.
- Use dedicated runners for production deployments.
- Avoid unrestricted privileged execution.
- Monitor Runner CPU, memory, and disk usage.
- Keep Runner versions maintained.
- Use consistent job images.
- Restrict network access where possible.
- Remove unused runners and credentials.

## 21.4 Security

- Apply least privilege.
- Protect critical branches.
- Protect production environments.
- Use external secret managers when appropriate.
- Rotate credentials.
- Enable relevant security scanning.
- Avoid exposing secrets in logs.
- Review CI/CD templates.
- Audit sensitive operations.

## 21.5 Production Operations

- Monitor GitLab application components.
- Monitor PostgreSQL and Redis.
- Monitor Gitaly and storage.
- Monitor Runner availability.
- Test backups and restores.
- Maintain documented recovery procedures.
- Plan GitLab upgrades carefully.
- Review release notes before upgrades.
- Test upgrades in a non-production environment.
- Maintain sufficient disk and database capacity.

---

# 22. Troubleshooting Commands

## Git Commands

```bash
git status

git log --oneline --graph --all

git branch -a

git remote -v

git fetch --all

git diff

git show <commit-id>

git reflog
```

## GitLab Server Commands

```bash
sudo gitlab-ctl status

sudo gitlab-ctl restart

sudo gitlab-ctl reconfigure

sudo gitlab-ctl tail

sudo gitlab-rake gitlab:check

sudo gitlab-rake gitlab:env:info

sudo gitlab-backup create
```

## GitLab Runner Commands

```bash
sudo gitlab-runner status

sudo gitlab-runner verify

sudo gitlab-runner list

sudo gitlab-runner --version

sudo systemctl status gitlab-runner

sudo systemctl restart gitlab-runner

sudo journalctl -u gitlab-runner -f
```

## Docker Commands

```bash
docker ps

docker images

docker info

docker version

docker login

docker build -t my-app:latest .

docker push registry.example.com/group/my-app:latest
```

## Kubernetes Commands

```bash
kubectl get pods -A

kubectl get deployments -A

kubectl get services -A

kubectl describe pod <pod-name> -n <namespace>

kubectl logs <pod-name> -n <namespace>

kubectl rollout status deployment/<deployment-name> -n <namespace>

kubectl rollout history deployment/<deployment-name> -n <namespace>

kubectl rollout undo deployment/<deployment-name> -n <namespace>
```

## Linux Troubleshooting

```bash
top

htop

free -h

df -h

du -sh *

iostat -xz 1 5

ss -tulpn

journalctl -xe

systemctl status <service>
```

---

# 23. Quick Reference

| Topic | Important Concept |
|---|---|
| Version Control | Git |
| Repository Hosting | GitLab Projects |
| Collaboration | Merge Requests |
| Access Management | Users, Groups, Roles |
| Automation | GitLab CI/CD |
| Pipeline Definition | `.gitlab-ci.yml` |
| Execution | GitLab Runner |
| Job Isolation | Docker or Kubernetes Executor |
| Build Output | Artifacts |
| Dependency Reuse | Cache |
| Container Images | GitLab Container Registry |
| Deployment | Environments |
| Pipeline Conditions | Rules |
| Pipeline Optimization | Needs, Parallel Jobs |
| Security | SAST, DAST, Dependency Scanning |
| Secrets | Protected and Masked Variables |
| Repository Storage | Gitaly |
| Background Jobs | Sidekiq |
| Application Server | Puma |
| Database | PostgreSQL |
| Cache and Queues | Redis |
| Backup | `gitlab-backup create` |
| Configuration | `/etc/gitlab/gitlab.rb` |
| Logs | `/var/log/gitlab/` |

---

# 24. Senior-Level Interview Discussion Topics

A senior DevOps or System Administrator should be able to explain and defend practical decisions about the following topics:

1. Designing a highly available GitLab architecture.
2. Separating GitLab application services from CI/CD workloads.
3. Selecting the correct GitLab Runner executor.
4. Designing secure production deployment pipelines.
5. Implementing centralized CI/CD templates.
6. Managing credentials across multiple environments.
7. Integrating GitLab with LDAP or an identity provider.
8. Integrating GitLab with Docker registries.
9. Deploying applications to Kubernetes.
10. Implementing GitOps workflows.
11. Optimizing pipeline execution time.
12. Managing GitLab backup and disaster recovery.
13. Planning GitLab upgrades.
14. Monitoring PostgreSQL, Redis, Gitaly, and Sidekiq.
15. Troubleshooting Runner connectivity and TLS problems.
16. Designing branch protection and approval policies.
17. Implementing DevSecOps controls.
18. Managing artifacts and container registry retention.
19. Investigating GitLab performance problems.
20. Designing reliable deployment and rollback procedures.

## Final Interview Preparation Checklist

- [ ] Explain Git and GitLab differences.
- [ ] Explain GitLab architecture and components.
- [ ] Install and configure GitLab.
- [ ] Manage GitLab users, groups, and permissions.
- [ ] Explain branching and merge strategies.
- [ ] Configure protected branches.
- [ ] Create and maintain `.gitlab-ci.yml`.
- [ ] Explain pipelines, jobs, stages, and rules.
- [ ] Install and register GitLab Runners.
- [ ] Troubleshoot Shell and Docker executors.
- [ ] Configure artifacts and caching.
- [ ] Build and push Docker images.
- [ ] Deploy applications to Kubernetes.
- [ ] Manage CI/CD variables and secrets.
- [ ] Implement production deployment controls.
- [ ] Understand GitLab security scanning.
- [ ] Create and restore GitLab backups.
- [ ] Troubleshoot GitLab application services.
- [ ] Monitor GitLab infrastructure.
- [ ] Explain high availability and disaster recovery.
- [ ] Solve real-world production incidents.
