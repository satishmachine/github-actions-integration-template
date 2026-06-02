# github-actions-integration-template

A template repository for provisioning a **self-hosted GitHub Actions runner** on Ubuntu 22.04 LTS, pre-configured with the tooling commonly required by CI/CD pipelines that build containers and deploy to AWS or Google Cloud.

The repository ships a single bootstrap script, [`scripts/self-hosted.sh`](scripts/self-hosted.sh), that installs and configures everything end-to-end.

## What gets installed

Running the script on a fresh Ubuntu 22.04 host installs:

- **Docker CE** (from the official Docker apt repository)
- **Docker Compose**
- **AWS CLI v2**
- **Google Cloud SDK** (`gcloud`)
- **GitHub Actions self-hosted runner** (v2.298.2), registered against your repository / organization and installed as a `systemd` service

The current user (`ubuntu`/`cloud`) is also added to the `docker` group so Docker can be invoked without `sudo`.

## Prerequisites

- A host running **Ubuntu 22.04 LTS** (a fresh EC2 / GCE instance works well)
- A user with `sudo` privileges
- A **GitHub registration token** for the repository or organization that will own the runner
  - Repo runner: *Settings → Actions → Runners → New self-hosted runner*
  - Org runner: *Organization Settings → Actions → Runners → New self-hosted runner*
- The **URL** of the repository or organization the runner will be attached to

## Usage

1. Clone this repository on the target Ubuntu host:

   ```bash
   git clone https://github.com/<your-org>/github-actions-integration-template.git
   cd github-actions-integration-template
   ```

2. Open `scripts/self-hosted.sh` and replace the placeholders in the runner registration step with your values:

   ```bash
   ./config.sh --url <url> --token <mention-you-token-here>
   ```

   - `<url>` — the GitHub repository or organization URL
   - `<token>` — the registration token from the GitHub UI

3. The script is intended to be read and executed step-by-step rather than as a single unattended run, because several commands (Docker group change, runner configuration, service install) are interactive or require a new shell session. Execute the sections in order:

   ```bash
   bash scripts/self-hosted.sh
   ```

   Or copy/paste each block into the terminal.

## Script sections

| Section | Purpose |
| --- | --- |
| Docker install | Installs Docker CE from the official Docker apt repository |
| Docker Compose | Installs the `docker-compose` package |
| User → `docker` group | Adds the current user to the `docker` group so Docker can run without `sudo` |
| AWS CLI install | Downloads and installs AWS CLI v2 |
| Google Cloud SDK | Downloads and installs `gcloud` CLI (v409.0.0) |
| GitHub Runner config | Downloads the runner binary, verifies its checksum, and registers it |
| Runner as service | Installs and starts the runner as a `systemd` service via `svc.sh` |

## Managing the runner service

After installation, the runner is managed through the helper script bundled with the GitHub Actions runner:

```bash
sudo ./svc.sh install   # install as a service
sudo ./svc.sh start     # start the service
sudo ./svc.sh status    # check status
sudo ./svc.sh stop      # stop the service
sudo ./svc.sh uninstall # remove the service
```

## Notes

- The runner version (`2.298.2`) and Google Cloud SDK version (`409.0.0`) are pinned in the script. Update the URLs and checksums in `scripts/self-hosted.sh` if you need newer releases.
- Registration tokens issued by GitHub are short-lived — generate a fresh token immediately before running `./config.sh`.
- The script is designed for Ubuntu 22.04; other distributions or versions will require adjustments to the package sources.

## Repository layout

```
.
├── README.md
└── scripts
    └── self-hosted.sh   # Ubuntu 22.04 bootstrap for a self-hosted runner
```
