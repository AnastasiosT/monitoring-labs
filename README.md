# Monitoring labs

Reproducible lab environments I use to build demos, test integrations and reproduce issues.

| Folder | What's inside |
| --- | --- |
| `docker/docker-lab/` | Docker Compose lab with Checkmk, Grafana, InfluxDB, ELK, Alertmanager, LDAP, databases (MySQL, MSSQL, Redis), SNMP simulator, n8n and more |
| `otelstack/` | Vagrant VM with an OpenTelemetry Collector, a demo app and an SNMP simulator |
| `mockup-apps/` | Mock APIs for NetApp, ntopng, Oracle, Redfish and Meraki to test monitoring integrations without real hardware |
| `scripts/` | Small helpers for mail (SMTP/IMAP, STARTTLS, SSL) and OpenSSL testing |

## Getting started

```
cd docker/docker-lab
cp .env.example .env          # set your own values
docker compose -f checkmkcompose.yaml up -d
```

The ELK stack has its own `ELK/.env.example`.

## Certificates and keys

Private keys are not part of this repo. Generate your own lab certificates, for example:

```
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout key.pem -out cert.pem -subj "/CN=lab.local"
```

Mattermost has `mattermost/setup.sh`, and the mock apps create self-signed certificates on first start.
For OpenLDAP, place `openldap.key` and `openldap_nopass.key` next to the existing `.crt` files.

Lab use only. All values in the examples are placeholders.
