<p align="center">
  <a href="https://orbnetes.cloud" target="_blank">
    <img src="https://github.com/orbnetes/orbnetes-portal/raw/master/doc/logo.png" width="420" alt="Orbnetes Logo">
  </a>
</p>

<p align="center">
  <a href="https://orbnetes.cloud"><img src="https://img.shields.io/badge/website-orbnetes.cloud-0b5fff" alt="Website"></a>
  <a href="https://orbnetes.cloud/documentation"><img src="https://img.shields.io/badge/docs-orbnetes.cloud%2Fdocumentation-111827" alt="Documentation"></a>
  <a href="https://hub.docker.com/r/orbnetes/orbnetes-app"><img src="https://img.shields.io/docker/pulls/orbnetes/orbnetes-app" alt="Downloads"></a>
  <a href="https://orbnetes.cloud"><img src="https://img.shields.io/badge/version-v1.8.0-2563eb" alt="Version"></a>
  <a href="#license"><img src="https://img.shields.io/badge/license-MIT-16a34a" alt="License"></a>
</p>

Orbnetes Portal is the **self-hosted release control plane** for teams that need safe, repeatable, and observable deployments.

This repository contains the **Portal** (UI + API) used to operate releases, approvals, pipelines, rollback policies, and live execution monitoring.

Full documentation is available at: [https://orbnetes.cloud/documentation](https://orbnetes.cloud/documentation)

![Orbnetes Dashboard](https://github.com/orbnetes/orbnetes-portal/raw/master/doc/dashboard.png)

## What Is Orbnetes?

Orbnetes is a release control tower for deployments.

When teams ship changes, failures often come from process gaps: wrong build selected, missing steps, unclear ownership, weak rollback flow, and poor visibility during incidents. Orbnetes solves this by providing one operational layer for planning, approving, running, and auditing every release.

In simple terms:
- **Blueprints** are your deployment recipes
- **Agents** execute jobs on your infrastructure
- **Releases** define what version is going out
- **Dashboard** gives live operational control

## Why Teams Use It

- Release exact versions from GitHub, GitLab, URL, or internal storage
- Run multi-job pipeline blueprints with dependencies and live logs
- Add approval gates for controlled production changes
- Track who launched, approved, canceled, reran, or commented
- Execute rollback strategy when deployment outcome is unhealthy

## Install Docker Image

Orbnetes deployment and release orchestration documentation for operators and platform teams.

This section covers Ubuntu-oriented installation using the official installer script.

### Requirements

- Linux server (Ubuntu recommended)
- Docker Engine
- Docker Compose v2
- Open HTTP/HTTPS ports (at least app port, default `8080`)
- Database (internal MySQL from compose or external MySQL)

### Quick Install

```bash
curl -fsSL https://get.orbnetes.cloud/install.sh | bash
```

### Install With Flags

```bash
curl -fsSL https://get.orbnetes.cloud/install.sh | bash -s -- \
  --app-url http://localhost:8080 \
  --http-port 8080 \
  --db-host host.docker.internal \
  --db-port 3306 \
  --db-name orbnetes \
  --db-user orbnetes \
  --db-pass secret \
  --admin-email admin@your-company.com \
  --admin-name "Admin User" \
  --admin-password 'YourStrongPass123!' \
  --install-dir /opt/orbnetes \
  --image-tag latest
```

### Flags (Short)

- `--install-dir`: where the stack is installed
- `--app-url`: portal URL
- `--http-port`: host Nginx port
- `--db-host --db-port --db-name --db-user --db-pass`: external DB connection
- `--admin-email --admin-name --admin-password`: first admin credentials
- `--image-tag`: image tag (default `latest`)

### After Installation

Open:

```text
http://<server-ip>:<http-port>/login
```

## Nginx / Long Polling Config

For agent long polling, keep these Nginx and upstream settings in place.

### Recommended Settings

- Increase PHP-FPM timeouts:
  - `fastcgi_read_timeout 120s;`
  - `fastcgi_send_timeout 120s;`
  - `send_timeout 120s;`
- Disable buffering for poll/stream endpoints:
  - `fastcgi_buffering off;`
  - if proxied upstream: `proxy_buffering off;`
- Avoid aggressive rate limit on agent API (to prevent polling flaps)
- Allow upload/update body size:
  - `client_max_body_size 512m;` (or your required size)
- If Cloudflare proxy is enabled, keep long-poll below Cloudflare request duration limits (typically around 100s), or bypass API from proxy limits
- For multi-instance setup, keep long-poll stateless and use shared DB/Redis across nodes

### Example (`location ~ \\.php$`)

```nginx
location ~ \.php$ {
    include snippets/fastcgi-php.conf;
    fastcgi_pass unix:/run/php/php8.3-fpm.sock;

    fastcgi_read_timeout 120s;
    fastcgi_send_timeout 120s;
    fastcgi_buffering off;
    send_timeout 120s;
}
```

## Documentation and Links

- Product site: [https://orbnetes.cloud](https://orbnetes.cloud)
- Full docs: [https://orbnetes.cloud/documentation](https://orbnetes.cloud/documentation)

## License

MIT License.
