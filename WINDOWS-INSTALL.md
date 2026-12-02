# Install unkernel on Windows

This is the local install used on this machine (Windows, PowerShell, Node 24). It covers the terminal command and the browser page at http://localhost:8080/, which is the same desktop as https://unkernel.dev/.

A full rebuild from source (`./setup.sh`) is not part of this guide. That build needs Linux, Zig 0.16, and clang 21 or newer. On Windows the published npm package and the GitHub release mirror are what actually run.

Checked versions from this install:

- Node.js 24.22.1 (`node` must be 24 or newer; the package says `"node": ">=24"`)
- npm 11.7.0
- Git 2.51
- pnpm 12.14.0 (the version in `package.json` `packageManager`)
- CLI package `unkernel@0.3.0-261130-3ef745b`

## Start the browser page

Do this each time you want the desktop. Dependencies are already installed.

1. Open a new PowerShell window. Cursor’s terminal is PowerShell 7, whose profile is `Documents\PowerShell\Microsoft.PowerShell_profile.ps1` (not the Windows PowerShell 5.1 profile). That profile sets `NODE_OPTIONS=--use-system-ca`. A window already open does not reload it. `pnpm dev` also passes `--use-system-ca` itself, so an old window can still start the page.
2. Start the dev server:

```powershell
cd C:\xampp\htdocs\unkernel
pnpm dev
```

3. Wait until the window prints:

```text
Local:   http://localhost:8080/
```

4. Open http://localhost:8080/ in Chrome or Edge. The tab title changes to a play icon when Debian is running. **Ctrl-Shift-O** opens the app launcher.
5. Leave that PowerShell window open. Closing it stops the page.

If that window says `pnpm` is not recognized:

```powershell
cd C:\xampp\htdocs\unkernel
corepack pnpm -C web dev
```

If it says port 8080 is already in use, the page is already running. Open http://localhost:8080/ and do not start a second server.

The dev server also prints LAN addresses. A phone on the same network can open `http://<this-pc>:8080/`.

## 1. Trust the Windows certificate store

Node on this PC cannot verify HTTPS certificates with its own store. npm and the distro download both fail with:

```text
unable to verify the first certificate
UNABLE_TO_VERIFY_LEAF_SIGNATURE
```

The page’s fetch of `distros.json` then reports `fetch failed` even though the network is up.

Set this once for your Windows user account:

```powershell
[Environment]::SetEnvironmentVariable('NODE_OPTIONS', '--use-system-ca', 'User')
```

Close PowerShell and open a new window so the variable is visible. Check it:

```powershell
node -p "process.env.NODE_OPTIONS"
```

It should print `--use-system-ca`.

For the current window only, before that takes effect:

```powershell
$env:NODE_OPTIONS = '--use-system-ca'
```

Cursor can keep an old environment, so a terminal opened inside it may still not see the user variable. The PowerShell profile below applies the same setting in every new PowerShell window. It is already installed on this PC at `C:\Users\zafru\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1`:

```powershell
if ($env:NODE_OPTIONS -notmatch "(^|\s)--use-system-ca(\s|$)") {
    if ([string]::IsNullOrWhiteSpace($env:NODE_OPTIONS)) { $env:NODE_OPTIONS = "--use-system-ca" }
    else { $env:NODE_OPTIONS = "$env:NODE_OPTIONS --use-system-ca" }
}
```

## 2. Clone the repository

The project lives in `C:\xampp\htdocs\unkernel`. The folder must be empty the first time.

```powershell
cd C:\xampp\htdocs
mkdir unkernel -ErrorAction SilentlyContinue
cd C:\xampp\htdocs\unkernel
git clone --depth 1 https://github.com/pithings/unkernel.git .
```

`--depth 1` is enough. The checkout is small. The kernel wasm and distro images are not in git; they are downloaded when you run the CLI or open the page.

## 3. Install the terminal command

```powershell
npm install -g unkernel
unkernel --help
```

`unkernel` is installed under `%AppData%\Roaming\npm`. That directory is already on the user PATH.

### First boot

```powershell
unkernel
```

The first run downloads Alpine (about 4 MB) from the GitHub release for the installed version and keeps it in:

```text
C:\Users\zafru\.cache\unkernel\v0.3.0-261130-3ef745b\
```

The folder name follows the installed version (`v` plus the version in the global package). Press **Ctrl-]** to quit.

Other useful commands:

```powershell
unkernel --distro none      # busybox shell shipped inside the package, no download
unkernel --distro debian    # Debian 13, about 57 MB, downloaded once
unkernel --help
```

A short non-interactive check that does not need Alpine:

```powershell
unkernel --distro none --no-net --timeout 45 --input "{5}echo unkernel-ok`n{1}poweroff`n"
```

In PowerShell, the backtick-n inside double quotes is a real newline, which the console treats as Enter. Exit code 0 means the guest powered off.

If `unkernel` (the default Alpine boot) says it cannot read `distros.json`, the certificate setting from step 1 is not active in that window. Open a new PowerShell window and run it again. After one successful download, Alpine is cached and later boots reuse `alpine.erofs` even if a later fetch of the index fails.

## 4. Run the browser page

The page is the Vite app in `web/`. With no local kernel build (`vendor\build\bundle\unkernel.wasm`), the dev server uses the GitHub release on `https://mirror.unkernel.dev/`. That mirror and the Wisp proxy `wss://wisp.unkernel.dev:6680/` both allow localhost, so networking works the same way as on unkernel.dev.

### Put pnpm on your PATH

`corepack enable` by itself failed here with:

```text
EPERM: operation not permitted, open 'C:\Program Files\nodejs\yarnpkg.CMD'
```

That writes shims into Program Files and needs an elevated prompt. Install the shim into the user npm folder instead (no administrator):

```powershell
corepack enable --install-directory "$env:APPDATA\npm"
corepack prepare pnpm@12.14.0 --activate
pnpm --version
```

`pnpm --version` should print `12.14.0`.

### Install dependencies and start the page

From the repository root:

```powershell
cd C:\xampp\htdocs\unkernel
pnpm install
pnpm dev
```

`pnpm dev` runs `pnpm -C web dev`, which starts Vite. Wait until it prints:

```text
Local:   http://localhost:8080/
```

Open that URL in Chrome or Edge. The first load downloads the kernel (about 4 MB) and streams the distro image. This machine booted Debian 13 to a shell in about 1.3 seconds on 4 CPUs. **Ctrl-Shift-O** opens the app launcher. Leave the `pnpm dev` window open while you use the page.

The dev server also listens on the LAN addresses it prints, so a phone on the same network can open `http://<this-pc>:8080/`.

To start the page again later, follow [Start the browser page](#start-the-browser-page). `pnpm install` is only needed again after `node_modules` is deleted.

## Problems hit on this machine

### `pnpm dev` says `cannot find the page's release` and `fetch failed`

The dev server asks GitHub which kernel release to serve. Node refused the certificate, so Vite stopped before opening port 8080. `web/package.json` starts Vite with `node --use-system-ca` so this does not depend on the terminal. Run `pnpm dev` again. If the message is still the old one, the edited script was not the command that ran.

### npm or `unkernel` cannot download (`UNABLE_TO_VERIFY_LEAF_SIGNATURE` or `fetch failed`)

Node is not using the Windows certificate store. Repeat step 1 and open a new terminal. Confirm with:

```powershell
node -e "fetch('https://registry.npmjs.org/unkernel').then(r => console.log(r.status)).catch(e => { console.error(e.cause || e); process.exit(1) })"
```

`200` means the certificate fix is in effect.

### `pnpm` is not recognized

The root script `pnpm dev` calls `pnpm` again. `corepack pnpm` works once, but the nested call does not, unless `pnpm.cmd` is on PATH. Use the user-directory enable command in step 4, then open a new terminal.

Until that is done, this starts the page directly:

```powershell
corepack pnpm -C web dev
```

### Vite: `Cannot find package 'picomatch'`

`pnpm install` created the `picomatch@4.0.7` folder but left it empty, so Vite died immediately with `ERR_MODULE_NOT_FOUND`. The package files had to be unpacked into the place the junction points at:

```powershell
$tmp = Join-Path $env:TEMP "unkernel-picomatch"
New-Item -ItemType Directory -Force -Path $tmp | Out-Null
Set-Location $tmp
npm pack picomatch@4.0.7
tar -xf picomatch-4.0.7.tgz
$dest = "C:\xampp\htdocs\unkernel\node_modules\.pnpm\picomatch@4.0.7\node_modules\picomatch"
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item -Recurse -Force ".\package\*" $dest
```

Then run `pnpm dev` again. If a later `pnpm install` wipes `node_modules`, repeat this only if Vite reports the same missing package.

### Port 8080 is already in use

Another `pnpm dev` is still running. Use that one, or stop it and start again. The page is http://localhost:8080/.

## Start Wireshark in the guest

These commands run in the Debian terminal on the page, not in Windows PowerShell. The page has to be open at http://localhost:8080/ first.

Install Wireshark once:

```sh
sudo apt-get update
sudo apt-get install -y wireshark
```

Running `wireshark` by itself then aborts. Qt has no display inside the plain shell. The messages look like this:

```text
Could not find the Qt platform plugin "wayland"
could not connect to display
xcb-cursor0 or libxcb-cursor0 is needed to load the Qt xcb platform plugin
This application failed to start because no Qt platform plugin could be initialized
Available platform plugins are: vkkhrdisplay, minimalegl, eglfs, vnc, minimal, linuxfb, xcb, offscreen
```

The Wayland plugin is not installed, and there is no X server, so `libxcb-cursor0` alone does not open a window. Install Qt’s Wayland plugin and start Wireshark through the page’s compositor, the same way `wland foot` shows a terminal window on the desktop:

```sh
sudo apt-get install -y qt6-wayland
wland wireshark
```

The window appears on the unkernel desktop. `qt6-wayland` stays installed on the browser’s data disk, so the next time only this is needed:

```sh
wland wireshark
```

The window can open and still refuse to capture. The guest account is `user`, and Debian does not let that account capture packets until it is in the `wireshark` group. Wireshark then says to run `sudo dpkg-reconfigure wireshark-common`, answer Yes, and add yourself to the group. Do that without the question prompt:

```sh
echo 'wireshark-common wireshark-common/install-setuid boolean true' | sudo debconf-set-selections
sudo DEBIAN_FRONTEND=noninteractive dpkg-reconfigure wireshark-common
sudo usermod -aG wireshark user
newgrp wireshark
```

`newgrp` starts a shell that is in the group. The window already open was started before that, so start Wireshark again from this shell:

```sh
wland wireshark
```

`dumpcap -D` should list `eth0`. The group membership stays on the browser’s data disk. A later terminal still needs a new shell, or `newgrp wireshark`, before capture works.

## Start Docker in the guest

These commands also run in the Debian terminal on the page. The Docker launcher installs `docker.io`, `docker-cli`, and `crun`, then prints:

```text
Errors were encountered while processing:
 nginx
E: Sub-process /usr/bin/dpkg returned an error code (1)
docker: installing docker.io, docker-cli and crun failed
```

Docker’s packages are already installed. `apt` stopped because `nginx` was left half-configured, and one unfinished package blocks every later install. nginx’s start script failed because Debian’s default site also listens on `[::]:80`, and this guest has no IPv6.

Remove that listen line, then let `dpkg` finish the unfinished package:

```sh
sudo sed -i '/listen \[::\]:80/d' /etc/nginx/sites-available/default
sudo nginx -t
sudo dpkg --configure -a
```

`nginx -t` should report `syntax is ok` and `test is successful`. `dpkg` should finish with no `Errors were encountered` line. Start Docker again:

```sh
docker run --rm hello-world
```

## The page on the VPS

The same desktop is published at **https://unkernel.198-251-72-41.nip.io/**, next to the other `name.198-251-72-41.nip.io` sites.

The kernel, Alpine, Debian, and the guest network proxy are served from that address. The project’s own mirror and Wisp server only accept unkernel.dev and localhost, so this copy does not use them. The certificate renews with the server’s existing Certbot job and expires on 2027-03-02.

Restart it from the server:

```sh
systemctl restart unkernel-web unkernel-wisp
```

| Piece | Where |
| --- | --- |
| Page | systemd `unkernel-web`, Node at `127.0.0.1:3010`, files in `/opt/unkernel/web` |
| Guest network | systemd `unkernel-wisp`, `127.0.0.1:3011`, proxied at `/wisp/` |
| nginx | `/etc/nginx/sites-available/unkernel` |
| Certificate | `/etc/letsencrypt/live/unkernel.198-251-72-41.nip.io/` |

## What is installed where

| Piece | Location |
| --- | --- |
| Source checkout | `C:\xampp\htdocs\unkernel` |
| Global CLI | `%AppData%\Roaming\npm\unkernel.cmd` and `%AppData%\Roaming\npm\node_modules\unkernel` |
| Alpine / Debian images for the CLI | `%USERPROFILE%\.cache\unkernel\<version>\` |
| Browser page | dev server from this checkout, http://localhost:8080/ |
| Browser data disk | the browser’s own storage (OPFS), not a file in the repo |
| pnpm 12.14.0 | `%AppData%\Roaming\npm\pnpm.cmd`, via Corepack |
| PowerShell certificate setting | `Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1` |
