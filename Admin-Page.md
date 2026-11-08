# Admin page

`http://localhost:8787/_admin/` (your `PUBLIC_BASE_URL` + `/_admin/`).

## Turning it on

It is **off until it has a password**; the installers ask for one on a first install (Enter = keep it off). Set or change it later with `sudo ./install.sh --set-admin-password` (Windows: `.\scripts\install-service.ps1 -SetAdminPassword`) or on the page itself. Non-interactive installs take it from `FOUNDRY_PROXY_ADMIN_PASSWORD` (never from the command line).

## Access

On the machine itself the page is at `http://localhost:8787/_admin/` (the proxy's own port, which listens on `127.0.0.1` only). To use it from any browser on your network, turn on its own HTTPS port; see [Admin Page in Your Browser](Admin-Page-in-Your-Browser).

## Layout

The main page lists the modules. The **cogwheel** next to **Log out** opens a menu with **Modules** and the settings pages (**GitHub token**, **Notifications**, **Admin password**), the current page highlighted; each has its own address (`/_admin/#/`, `#/token`, `#/notifications`, `#/password`), so the browser's back button and bookmarks work.

The top bar stays in view while the page scrolls; the logo sits in its top left corner on every page, the login page included (once logged in, a link to the modules). Its d20 is the browser tab's icon.

The footer at the bottom of every page, the login page included, says "Built by Dxcufgb 2026"; once logged in it also shows the installed version, whether a newer release exists, and **Check for update**, which offers to update the proxy when there is a newer release.

## Password managers

The login form works with password managers (Chrome's built-in one included): it saves the password under the user name `admin` (the page has no user names; any would do) and offers it at the next login. Changing the password on the **Admin password** page offers to update the saved one.

Chrome (and Edge) save and fill passwords only on pages whose certificate they trust: on the [admin port](Admin-Page-in-Your-Browser) with its self-signed certificate they never offer it until you [trust the certificate](Trusting-the-Certificate); the login page says so there and links the certificate. `http://localhost:8787/_admin/` and a real certificate need nothing.

## What it does

### Modules (main page)

Lists every module with its type, repository, release asset names and the link for Foundry. **Add module** above the list; its **Type** is *Module* or *World* (a [backed-up world](Install-a-Module-in-Foundry#backed-up-worlds): `world.json` and `world.zip`, link `/<id>/world.json`; proxy versions newer than 1.7.5). Each module's **⋯** menu holds:

- **Edit** (the id can be renamed: its link changes),
- **Delete**,
- **Check release** (shows the latest release tag, or why there is none: no release, or the token cannot see the repository),
- **Copy link** (the manifest URL to paste into Foundry's *Install Module*, or *Install World* for a world).

Changes are checked with the same rules as `config.json`, written to it and used at once, without a restart. Remember to add a new repository to the token's repository access as well (see [Adding Another Private Module](Adding-Another-Private-Module)).

### GitHub token (settings menu)

A checkmark and the kind of token in use (never the token itself), **Add new token** (a dialog with the field, **Add** and **Cancel**) and **Test setup**; without any token, the field is on the page itself.

Adding first asks GitHub whether it accepts the token (a mistyped or revoked one is refused and nothing changes), then rewrites the `GITHUB_TOKEN` line of `env` in place and switches the proxy over without a restart; automatic updates that use the proxy's token pick it up from there too.

**Test setup** checks the token (whose it is, when it expires) and then every repository:

- this proxy's own repository (automatic updates and **Check for update** read its releases; it is public, so when the token cannot see it, it is read without the token and counts as fine),
- each module's (can the token see it, is there a published release, does it have the manifest and zip assets).

The line below shows the result of the last [daily check](Notifications-and-Daily-Check#daily-check).

### Version and update (footer)

The installed version and the latest release of this repository (read with the proxy's token, or without one when GitHub refuses it) and **Check for update**. When a newer release exists, it asks whether to update the proxy now (**Update now** / **Not now**); **Update now** installs it right away instead of waiting for the daily [automatic update](Automatic-Updates) or logging in to the machine. See [Update proxy now](Automatic-Updates#update-proxy-now).

### Notifications (settings menu)

The e-mail addresses that hear about automatic updates and daily-check problems (see [Notifications and Daily Check](Notifications-and-Daily-Check)), the SMTP server that sends them, and **Send test e-mail**. The SMTP password is never shown again; leave the field empty to keep it.

### Admin password (settings menu)

Change it (needs the current one; every other session is logged out).

## Security

The password is stored as a salted scrypt hash. A login gives an `HttpOnly`, `SameSite=Strict` session cookie (12 hours, in memory: restarting the proxy logs everybody out), marked `Secure` over HTTPS; every change also needs a per-session CSRF token and a JSON body.

Requests from other web sites (`Origin`) or for host names that are not this machine's own names or addresses, `localhost`, `PUBLIC_BASE_URL`'s, `ADMIN_PUBLIC_URL`'s or `ADMIN_HOSTS` are refused (a guard against DNS rebinding).

Five wrong passwords lock that address out for five minutes, and more than 50 failed logins within 15 minutes from anywhere pause wrong passwords for a while (the right password still gets in, so failed logins from elsewhere cannot lock you out).

The page has a strict Content-Security-Policy and is never cached. The GitHub token is never shown on it.

## Settings file

`admin.json` next to `config.json` (`/etc/foundry-release-proxy/admin.json`, `C:\ProgramData\FoundryReleaseProxy\admin.json`) holds the password hash and the notification settings, including the SMTP password. Like `env` it is readable only by the proxy's account (Linux: owned by `foundry-proxy`, mode `600`; Windows: Administrators, SYSTEM and LOCAL SERVICE).

The proxy's account may rewrite `config.json`, `admin.json` and `env` (only its `GITHUB_TOKEN` line, with a value of letters, digits and `_`) in place, and on Linux the empty `update-request` file (see [Update proxy now](Automatic-Updates#update-proxy-now)), but cannot create or delete files in the settings folder; on Linux the systemd unit allows writes to exactly these four files. Installs from before this version get that permission for `env` when the installer runs again (an automatic update does it); until then the page says the token cannot be changed there.

Re-running the installer never overwrites `admin.json`; `--set-notify` (`-SetNotify`) re-enters the e-mail settings from the command line.
