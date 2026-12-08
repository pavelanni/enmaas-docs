# Deploy on RHEL with Podman

This recipe follows EnMaaS Mini's **published-image PriceTag gateway profile**. Run installation commands **on a fresh RHEL 9.6 or 10.3 x86_64 host with sudo**. It runs rootless Podman under `praxis-svc`, managed by systemd/Quadlets, without Kubernetes. Use a separate model server or upstream service for inference; the gateway host does not require a GPU.

Mini's tested VM uses 8 vCPUs, 32 GiB RAM and 150 GiB disk. A December 2026 evaluation on RHEL 10.3 also completed with 4 vCPUs and 16 GiB RAM for two users and light coding-client traffic. Treat both as evaluation starting points, not capacity or availability guarantees. Have outbound HTTPS, registered package access, persistent disk, working DNS and restricted inbound administrator SSH and client HTTPS/8443 access. Other architectures need their own qualification for this profile.

## 1. Review the installer

```bash
sudo dnf install -y git python3
git clone https://github.com/redhat-et/enmaas-mini.git
cd enmaas-mini
git checkout --detach ad356416fc127181139854c35070786818f05a4a
GATEWAY_HOST=gateway.example.com

sudo scripts/pricetag/install --hostname "$GATEWAY_HOST" \
  --provider openai --no-sample-users --non-interactive --plan
```

The plan does not read provider credentials, install packages, pull images or start services. It prints the expected MaaS and PriceTag commits; review them and the immutable image pins in `scripts/pricetag/install.py`. Existing installations are refused; this is not an in-place upgrade command.

At this revision the published profile pulls PriceTag `20fa704` from `quay.io/redhat-et/pricetag-metering` and MaaS from `quay.io/redhat-et/enmaas-api`. Helm's MaaS image repository differs. Do not substitute chart digests or build unmerged service changes during a normal installation. See [compatibility](../operate/compatibility.md).

## 2. Provide credentials privately

Use your secret manager to create `/root/openai.key`, owned by root and mode `0600`. Alternatively, create a private empty file and fill it using an approved editor:

```bash
sudo install -m 0600 /dev/null /root/openai.key
sudoedit /root/openai.key
```

The file must contain only the upstream provider credential. Use an ordinary gateway user key later for inference; do not distribute this file to service users.

## 3. Create the private MaaS TLS bundle

PriceTag validates gateway keys with MaaS over a private HTTPS listener. The pinned PriceTag revision refuses unverified HTTP validation, so the installer requires `--maas-tls-bundle` before it changes the host. For an evaluation host, create a private bundle with the repository helper:

```bash
sudo scripts/remote-gateway/credentials lab-tls --directory /root/maas-tls \
  --hostname pricetag-maas --alt-hostname localhost --alt-hostname 127.0.0.1
sudo mv /root/maas-tls/server-key.pem /root/maas-tls/server.key
```

With a shared or production PKI, supply a pre-issued bundle instead: `server.pem`, `server.key` (mode `0600`) and `ca.pem`, with the certificate valid for `pricetag-maas`. See the source's [private MaaS HTTPS](https://github.com/redhat-et/enmaas-mini/blob/ad356416fc127181139854c35070786818f05a4a/docs/quickstarts/remote-gateway-pricetag/manual.md#private-maas-https) section. This bundle is internal to the host; it is separate from the public gateway certificate.

## 4. Install the published profile

```bash
sudo scripts/pricetag/install --hostname "$GATEWAY_HOST" \
  --provider openai --openai-key-file /root/openai.key \
  --maas-tls-bundle /root/maas-tls \
  --image-mode published --no-sample-users --non-interactive --yes
```

The installer creates the administrator, configures protected secrets and TLS, starts the database/application services, and checks readiness. `--no-sample-users` avoids creating sample Alice/Bob accounts. The published image includes the administrator views, **My usage → API keys** (`/account?tab=keys`) for users and **My team** for managers. Keep the private log path printed by the installer and inspect it before retrying a failure; redact it before sharing.

For an external provider, use the documented [provider inputs](providers.md), not a second installer run. For a mock-only evaluation on a different fresh host, use `--mode mock --image-mode published`; mock mode creates a temporary MaaS TLS bundle when none is supplied. A mock run does not prove real provider connectivity.

## 5. Inspect the rootless services

```bash
sudo bash -c '
  source scripts/common/lib.sh
  as_service systemctl --user status pricetag-gateway.service \
    pricetag-maas.service pricetag-metering.service
  as_service podman ps
'
```

The local-database profile also has `pricetag-db.service`. External-database mode intentionally omits the managed local database. The source-provided `as_service` helper sets the service account's HOME, working directory and runtime bus. The units live in the systemd **user** manager, not root's ordinary `systemctl` manager. Do not run a second stack with root's separate Podman image/storage context.

## 6. Trust TLS and open the dashboard

The default installer generates a private CA and a server certificate. Copy `/etc/praxis-pricetag/ca.pem` to each approved client through a trusted channel. The CA certificate is public trust material; the server private key must stay on the host. Verify its origin before trusting it.

From a **workstation** with approved SSH/sudo access:

```bash
RHEL_HOST=ec2-user@gateway.example.com
CLIENT_DIR="$HOME/.config/enmaas"
umask 077
mkdir -p "$CLIENT_DIR"
ssh "$RHEL_HOST" 'sudo cat /etc/praxis-pricetag/ca.pem' > "$CLIENT_DIR/ca.pem"
curl --fail --silent --show-error --cacert "$CLIENT_DIR/ca.pem" \
  https://gateway.example.com:8443/login -o /dev/null
```

Open `https://gateway.example.com:8443/login` after installing the CA into the browser's trust store. Do not disable certificate verification. The administrator credential is saved privately under `/root/pricetag-admin/admin.key`; retrieve it through your approved secret-delivery procedure. Do not use it as an ordinary inference credential.

For supplied certificates and SAN requirements, read [TLS and networking](tls-networking.md). The installer does not acquire public certificates.

## 7. Create an ordinary user and verify

Back **on the RHEL host**, from the reviewed checkout:

```bash
sudo python3 scripts/pricetag/user --subject carol --name Carol \
  --monthly-usd 5 --key-lifetime 30d --output /root/pricetag-admin/carol.key
```

Transfer the one-time key to Carol through an approved protected channel. Continue with [user operations](../operate/users-budgets.md), [client setup](../clients/index.md) and [deployment validation](validation.md). Use the HTTPS origin including `:8443` and configure the private CA in clients that need it.

For external databases and optional OIDC, use the source repository's [deployment guides](https://github.com/redhat-et/enmaas-mini/tree/ad356416fc127181139854c35070786818f05a4a/docs/quickstarts/remote-gateway-pricetag). Those features have additional database/TLS or image-revision prerequisites. The default published image does not support OIDC; the source guide names the separately reviewed revision.
