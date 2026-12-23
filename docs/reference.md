# Reference

Details behind the [README](../README.md). Tools and harnesses have their own
pages: [tools.md](tools.md), [harnesses.md](harnesses.md).

## Migrate

`bin/roost-migrate` runs **on your laptop** and copies over plain `ssh` to the
box, using whatever alias or `agent@host` you reach it with. git-over-HTTPS
works out of the box, so copy your `gh` token and you are done; no
per-environment SSH key.

```bash
bin/roost-migrate <ssh-target>          # interactive
bin/roost-migrate <ssh-target> --all    # git, ssh cfg, gh/glab, agent auth, dotfiles, repos
```

`~/.claude.json` is not copied wholesale: it holds host-specific project history
and trust entries. Only login keys (`oauthAccount`, `userID`, onboarding/theme)
are merged into the box's file.

| Group | Copies | Default |
|---|---|---|
| git | `~/.gitconfig`, `~/.config/git` | on |
| ssh | `~/.ssh/config`, `known_hosts` (**never** private keys) | on |
| cli | `gh` `hosts.yml`, `glab` config | on |
| agent | claude/codex/opencode login state | on |
| dots | `.bashrc`, mise config | off |
| repos | `~/projects` | off |

Everything copied is readable by any agent in the box (bypass mode). The script
refuses to copy `id_*`, `*.pem`, `*.key`.

## Layout and trust

Repos live in the box under `~/projects/<name>` (`/home/agent/projects/<name>`).
That path is a stable contract: tools can map "repo name → `~/projects/<name>`"
without configuration, and `migrate --repos` puts checkouts there.

Because the container is the security boundary (no sudo, no Docker socket, only a
pubkey-only sshd), the entrypoint pre-accepts Claude's folder-trust dialog for
`~/projects` and every directory below it, so sessions don't block on startup.
Repos cloned later are covered after a restart or by running `roost-trust`
in the box. Set
`TRUST_PROJECTS=0` in `.env` to keep the dialog. `rsync` is in the image for
tools that expect it.

## herdr versions

`herdr machine add` needs compatible protocol versions on laptop and box. herdr
is installed unpinned via mise, so compare the protocol line of `herdr status`
on your laptop and in the box (`ssh <box> herdr status`). If they differ, run
`mise up herdr` on both, or pin it with `TOOLS="herdr@<version> …"` in `.env`.

## Host notes

- **Unraid:** use paths under `/mnt/user/appdata` and uid/gid `99:100`.
  `/dev/dri/renderD128` is usually world-accessible; GPU passthrough works with
  `bin/roost-gpu` + `compose.gpu.yml` there as on any Linux docker host.
- **Ports:** `SSH_PORT` (default 2222) must be free on the docker host and
  reachable from your devices. By default it listens on every host interface
  (LAN, Tailscale, …). `SSH_BIND` limits it to one IP, but the container then
  fails to start if that IP is not up yet (e.g. Tailscale after a reboot). Do
  not forward the port to the internet.
- **Keys:** `PUBLIC_KEYS` is rebuilt on every start, so deleting a key there
  and running `docker compose up -d` revokes it. You can also keep keys in
  `<ROOST_SSH>/authorized_keys` on the docker host (root-owned); changes there
  apply without a restart.

## GPU passthrough

The box can use the docker host's Intel or AMD GPU (iGPU or discrete) for
Vulkan/EGL rendering and compute and for VA-API video encode/decode. NVIDIA
needs the NVIDIA container toolkit and is not covered by the helper.

On the docker host, next to `compose.yml`:

```bash
# in a roost checkout use bin/roost-gpu; with the curl install fetch it first:
curl -fsSLO https://raw.githubusercontent.com/aronjanosch/roost/main/bin/roost-gpu
chmod +x roost-gpu
./roost-gpu                        # detects the render node, writes GPU_* to .env
docker compose -f compose.yml -f compose.gpu.yml up -d --build
```

`roost-gpu` picks the first DRM render node under `/dev/dri` (pass another
path as argument to choose a different GPU), selects the Mesa/Vulkan/EGL and
VA-API packages for its vendor (Intel iHD or AMD Mesa), and fetches
`compose.gpu.yml` and `Dockerfile.user` if they are not next to `compose.yml`.
Only the render node is mapped, not `/dev/dri/card0`; the entrypoint makes it
usable by the `agent` user inside the container. Re-run the same
`up --build` command after pulling a new base image. Your own `EXTRA_PACKAGES`
from `.env` are included, so `compose.user.yml` is not needed on top.

Verify inside the box:

```bash
vulkaninfo --summary | grep -E 'deviceName|driverName'
vainfo --display drm --device /dev/dri/renderD128
```

`vulkaninfo` wants a display for presentation; in the headless box use
`xvfb-run -a vulkaninfo --summary`.

## Heeler pairing

[Heeler](https://github.com/ZingerLittleBee/Heeler) can add the box by
scanning a QR code instead of copying its key into `PUBLIC_KEYS`. Off by
default, because the Heeler plugin enrolls the phone's key into
`~/.ssh/authorized_keys`, so that file has to grant logins, and every agent in
the box can write it.

1. Set `HEELER_PAIRING=1` and `HEELER_ADDRESSES` (`.env` or the Unraid
   template, advanced view): the addresses the phone reaches the docker host
   on, comma-separated, e.g. `192.168.1.10,100.101.102.103`. Inside the
   container the plugin only sees the Docker address. The port is `SSH_PORT`
   (Unraid: *Heeler port*, keep it equal to *SSH port*).
2. Recreate the container (`docker compose up -d`).
3. Log in from the laptop, start `herdr`, and run `roost-pair` in a pane. It
   installs the Heeler plugin, writes its `pair.json` and opens the QR popup.
4. Scan it in Heeler. The phone's key lands in `~/.ssh/authorized_keys`.

The addresses come from `addresses` in the plugin's `pair.json`, which is not
in upstream Heeler yet
([ZingerLittleBee/Heeler#489](https://github.com/ZingerLittleBee/Heeler/pull/489)),
so `roost-pair` installs the plugin from a fork for now. `HEELER_PLUGIN` and
`HEELER_PLUGIN_REF` (in the box's shell) pick another source.

Revoke a paired phone by deleting its line from `~/.ssh/authorized_keys`.
Turning `HEELER_PAIRING` off and recreating stops that file from granting
logins at all. With it on, `chmod go-w` is applied to the home on start,
because sshd ignores `authorized_keys` under a group- or world-writable home.

## Security model

- No sudo, no Docker socket in the container.
- The SSH host key and `authorized_keys` live in a root-owned volume outside
  the agent-writable home, and `PUBLIC_KEYS` is written to a root-owned file
  in `/run`, so agents cannot change the login set. The host key is generated
  on first start and kept across updates. With `HEELER_PAIRING=1`, sshd also
  reads `~/.ssh/authorized_keys`, which agents can write: then agents can add
  logins. See [Heeler pairing](#heeler-pairing).
- The sshd lets in only `agent`, by public key: no passwords, no root, no
  remote port forwarding. Local forwarding is on, because Heeler reaches
  herdr's socket through it; it reaches nothing a shell in the box could not.
  Only the keys you install can log in.
- Copied host credentials (gh/glab/agent auth) are sensitive: they are readable
  by any agent in the box. Rotate them if the box is ever compromised.
