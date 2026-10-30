# Trusting the certificate

Browsers save no passwords on a page whose certificate they do not trust (Chrome and Edge turn their password manager off after a certificate warning), so to have the admin password saved, make the browser trust the proxy's self-signed certificate.

Download it with **Download the certificate** on the login page (`https://<this machine>:8788/_admin/certificate.crt`; it is the same `admin-tls.crt` the installer wrote) and check that its SHA-256 fingerprint is the one the installer printed. Then, on each computer that opens the page:

- **Windows** (Chrome, Edge): open the file → **Install Certificate…** → *Current User* → *Place all certificates in the
  following store* → **Trusted Root Certification Authorities** → **Finish** and confirm.
- **macOS** (Chrome, Safari): open the file (Keychain Access adds it to *login*), double-click the certificate, under
  **Trust** set *When using this certificate* to **Always Trust**.
- **Linux** (Chrome): `certutil -d sql:$HOME/.pki/nssdb -A -t "P,," -n foundry-release-proxy -i foundry-release-proxy.crt`
  (`certutil` is in `libnss3-tools`). Firefox: *Settings → Privacy & Security → View Certificates… → Servers → Add
  Exception…*.

Restart the browser and open the page with a name or address the certificate holds (the ones the installer printed), log in, and the browser offers to save the password.

A renewed certificate (`--renew-admin-cert`) has to be trusted again. If the browser still does not ask, the site may be on its *Never saved* list (Chrome: *Settings → Passwords*).
