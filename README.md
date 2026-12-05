# Gabriel de Ramos

**Full-stack engineer · Laravel & PHP** · building multi-tenant B2B SaaS for U.S. companies, remote from Brazil (UTC-3).

[Portfolio](https://webpage.gabrielderamos.workers.dev) · [LinkedIn](https://www.linkedin.com/in/g-dramos) · [Resume](https://webpage.gabrielderamos.workers.dev/#/contact)

```php
$gabriel = [
    'role'      => 'Full-Stack Engineer, technical owner of a federal compliance SaaS',
    'daily'     => ['PHP 8+', 'Laravel', 'Livewire', 'Alpine.js', 'Tailwind CSS', 'MySQL', 'Redis', 'Docker'],
    'learning'  => ['Go', 'Rust', 'React Native'],
    'workflow'  => 'spec first, then code, AI-assisted',
    'timezone'  => 'UTC-3',
];
```

---

## Why my contribution graph looks quiet

Most of my production work lives in private repositories under NDA. Below are engineering notes on problems I have solved, without client names or code. The [portfolio](https://webpage.gabrielderamos.workers.dev) covers the same projects visually; this page covers the stack and the approach.

### Parallel testing on a multi-tenant app
**Problem:** a 6,000+ test suite on a multi-tenant platform took 30 minutes per CI run.
**Approach:** split the suite across parallel workers, each with its own isolated tenant databases, so no test shares state with another.
**Result:** 5 minutes per CI run (83% less), on every push.
`Laravel` `Pest / PHPUnit` `MySQL` `GitHub Actions`

### Async document ingestion
**Problem:** parsing contract PDFs and ingesting FAR clauses handled 1 document every 2 minutes.
**Approach:** Laravel hands documents to a Python PDF-parsing service through background jobs, with the service scaled on AWS Fargate.
**Result:** 10 documents every 2 minutes (10x).
`Laravel` `Horizon` `Redis` `Python service` `AWS Fargate / ECS / ECR`

### Authentication and authorization for federal contractors
**Approach:** two-factor authentication, WebAuthn passkeys, and a permission model built on granular Laravel Policies and Gates.
`Laravel` `WebAuthn` `2FA` `Policies & Gates`

### Owning the feedback loop
**Problem:** the client paid for a third-party service to collect bug reports and feature requests from their customers.
**Approach:** an in-app report modal (description, logs, screenshots) that creates tasks in the management app, a drag-and-drop Kanban board (`To do`, `In progress`, `Waiting on client`, `Rejected`, `Done`), automatic emails on each status change, and replies read back from an IMAP mailbox, so end customers never need an account.
**Result:** the client cancelled the external subscription.
`Livewire` `Alpine.js` `Mail / IMAP` `Queues`

### Self-hosted real-time
Moved WebSocket broadcasting from Pusher to self-hosted **Laravel Reverb**, removing a recurring cost while keeping the same event API.
`Reverb` `Soketi / Pusher protocol` `Redis`

### Internal monitoring platform
Built in one month: a dashboard watching **33 company projects** (Horizon, Redis, queue health) and the external services they depend on (AWS, GitHub, Bitbucket, Twilio, Claude), with instability and outage reports for ~100 staff.
`Laravel` `Webhooks` `REST APIs` `Scheduled jobs`

---

## Open source

**[xray-labs](https://github.com/xray-labs)**: an organization I co-founded with a friend.

- [`azure-storage-php-sdk`](https://github.com/xray-labs/azure-storage-php-sdk): a PHP SDK for Azure Storage, plus a Laravel filesystem driver so it works as a native `Storage` disk.

---

## Toolbox

| Level | Tools |
|---|---|
| **Daily, deep** | PHP 8+, Laravel, Livewire, Alpine.js, Tailwind CSS, JavaScript, Vite, MySQL / MariaDB, Redis, Horizon & queues, Reverb / Soketi / Pusher, REST APIs, webhooks, Pest, Docker, Linux, GitHub Actions |
| **Solid** | TypeScript, Vue.js, React, AWS (ECS, Fargate, ECR, EC2, Route 53), YAML, TOML |
| **Learning** | Go, Rust, React Native |

## How I work

1. **Spec first.** Most of a feature cycle goes into modeling the architecture and edge cases before code.
2. **Build with AI assistance**, review like it was written by someone else.
3. **Prove it with a number:** CI time, throughput, cost.
4. **Ship and own it:** deploys, SSL, servers and incidents included.
