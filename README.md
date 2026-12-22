# 🛡️ AD Self-Service Portal

**English & فارسی** · Python 3.12 · FastAPI · Active Directory · TOTP

Employees can change a domain password, enroll an authenticator and review recent portal sign-ins from a browser. With an HTTPS gateway in place, only the portal server needs access to the domain controller. Employees can use the portal without a VPN.

| 🟢 Change password | 🟣 Set up MFA | 🟠 Recover access |
| --- | --- | --- |
| Sign in and confirm your current password. | Scan the QR code and enter six digits. | Verify both SMS and authenticator codes. Disabled by default for AD. |

> [!NOTE]
> The first sign-in uses an AD password and a text sent to a previously verified number. After enrollment, the authenticator replaces SMS for portal sign-in. Enrollment applies only to this portal.

## 🟢 Try the local demo

From the repository root, run these commands in Bash. No domain or SMS provider is required.

```bash
cd backend
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python demo.py
```

Open [the demo](http://127.0.0.1:8080), select **Manage MFA** and sign in as `demo`. The terminal displays a temporary password and simulated SMS codes. Use disposable data. Press **Ctrl+C** to stop.

## 🔵 Connect Active Directory over LDAPS

Continue in `backend/` with the virtual environment active.

1. **Prepare the domain controller.** Install a [Server Authentication certificate](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/configure-ldap-signing-certificates) matching its DNS name. Allow TCP **636** from the portal server to the controller.
2. **Scope access.** Create a dedicated service account with read access to the employee organizational unit (OU). Keep privileged and service accounts outside the search base.
3. **Create the private configuration.** Run once and save the generated encryption key securely.

```bash
umask 077
cp -n .env.example .env
python -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())'
```

Edit `.env` with your own values. Fill both blank fields privately.

```dotenv
AD_HOST=dc01.example.org
AD_BASE_DN=OU=Employees,DC=example,DC=org
AD_SERVICE_USER=svc-portal@example.org
AD_SERVICE_PASSWORD=
AD_CA_FILE=/etc/portal/ad-ca.pem
MFA_KEY=
MFA_ISSUER="Account Portal"
SMS_RELAY=/opt/portal/send-sms
ENABLE_RESET=false
```

- **AD_HOST** takes a hostname only. The app sets LDAPS and port 636.
- **AD_BASE_DN** should match the OU’s `distinguishedName`. The search includes child OUs.
- **AD_CA_FILE** points to a trusted PEM CA bundle. Leave it empty if the system already trusts the issuer.
- **MFA_KEY** protects stored authenticator secrets. Keep it across restarts and back it up separately.

### 🧪 Verify the connection

Run on the portal server. Substitute your hostname and CA path. Omit `-CAfile` and its path if using system trust.

```bash
openssl s_client -connect dc01.example.org:636 -servername dc01.example.org \
  -verify_hostname dc01.example.org -verify_return_error \
  -CAfile /etc/portal/ad-ca.pem </dev/null
```

Look for **Verify return code: 0 (ok)**. Then test the service account and search base with an enabled test user’s lowercase `sAMAccountName`.

```bash
python -c 'from app.ad import get_user; print("User found" if get_user("jdoe") else "No matching user")'
```

| Symptom | Check first |
| --- | --- |
| Timeout | DNS, routing and TCP 636 from the portal server |
| Certificate error | Hostname, expiration and trusted CA chain |
| Bind failure | Service account sign-in name, password and account status |
| No matching user | OU path, read permissions and enabled account status |

## 🟣 Register a phone and launch

Configure **SMS_RELAY** with the absolute path to your own executable. It receives one JSON object on standard input with `phone`, `code`, `purpose` and `lang`. Return exit code zero on acceptance within 10 seconds. Keep provider keys and message contents out of logs.

Run the registration command once per user with an independently verified mobile number in international format. Then start one worker.

```bash
python -m app.store
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --workers 1 --no-access-log
```

> [!WARNING]
> Keep AD and port 8000 private. Use a trusted HTTPS reverse proxy and review [deployment safeguards](SECURITY.md) before external access. Never commit `.env`, keys or databases. Enable recovery only after delegating **Reset Password** rights for eligible accounts and testing in a lab.

## 🎨 Make it yours

[Logo](frontend/assets/sample-logo.svg) · [Theme](frontend/assets/styles.css) · [English and Persian text](frontend/assets/i18n.js) · [SMS relay interface](backend/app/main.py)
