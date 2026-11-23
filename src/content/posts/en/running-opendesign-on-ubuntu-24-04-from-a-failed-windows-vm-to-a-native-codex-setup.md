---
title: 'OpenDesign on Ubuntu 24.04: From a Failed Windows VM to a Working AI Design Studio with Codex'
description: 'How I got OpenDesign running natively on Ubuntu and generated local HyperFrames animations and photorealistic videos with Codex, Chrome headless, FFmpeg, and Fal.ai.'
pubDate: 2026-11-22
categories: ['Linux', 'AI']
tags:
  [
    'OpenDesign',
    'Codex',
    'Ubuntu',
    'Linux',
    'AI Agents',
    'Open Source',
    'Video Generation',
    'HyperFrames',
    'Fal.ai',
  ]
toc: true
---

## What Is OpenDesign?

[OpenDesign](https://github.com/nexu-io/open-design) is an **open-source alternative to Claude Design**, allowing users to create and edit visual content using AI agents and natural-language instructions.

Instead of manually switching between multiple design applications, we can describe what we want to create and let an AI agent coordinate the necessary tools.

OpenDesign supports workflows involving images, videos, diagrams, presentations, web interfaces, and other digital artifacts.

One of its most interesting capabilities is integration with AI coding agents such as **OpenAI Codex CLI, Claude Code, and OpenCode**.

The agent acts as an orchestrator, while OpenDesign provides the user interface, project management, media-generation tools, and integrations with external providers.

My goal was to install OpenDesign on an older Dell Vostro laptop running Ubuntu 24.04, using my existing Codex CLI installation authenticated through ChatGPT.

What started as a relatively simple installation turned into a full day of troubleshooting involving Windows virtualization, Docker, Node.js, pnpm, systemd, AppArmor, Bubblewrap, Electron, Chrome headless, FFmpeg, and Fal.ai.

The good news?

**By the end of the day, I had OpenDesign generating both local animated videos and photorealistic AI videos on Ubuntu.**

This article documents the complete experience so I can reproduce the setup later—and hopefully save other Linux users some troubleshooting time.

---

## 1. The Hardware: An Older Dell Vostro

My setup:

| Component        | Specification       |
| ---------------- | ------------------- |
| Laptop           | Dell Vostro 14-3468 |
| Operating system | Ubuntu 24.04 LTS    |
| Processor        | Intel Core i5-7200U |
| Cores / threads  | 2 / 4               |
| RAM              | 32 GB               |
| Storage          | 1 TB SSD            |
| Architecture     | x86_64              |

Although the RAM has been upgraded to 32 GB, this is still an older dual-core laptop.

I wanted to avoid unnecessary virtualization overhead and make use of the AI tools already installed on Ubuntu.

My target architecture was straightforward:

**Ubuntu → OpenDesign → Codex CLI → Media Generation Tools**

No additional Windows installation, no Docker container, and no separate AI-agent authentication.

Unfortunately, getting there required several attempts.

## 2. The Failed Windows 10 Virtual Machine Experiment

OpenDesign initially gave me problems on Ubuntu.

Rather than immediately investigating the Linux installation, I decided to try its Windows version.

I created a Windows 10 virtual machine using QEMU/KVM and virt-manager.

### Configuring the VM

After installing Windows, I configured:

- **WinFsp**, for Windows filesystem integration.
- **VirtIO Windows Drivers**, for optimized virtual hardware.
- **SPICE Guest Tools**, for display and clipboard integration.
- **VirtIO-FS**, for sharing folders between Ubuntu and Windows.

The VirtIO installation media included:

```text
virtio-win-gt-x64.msi
virtio-win-guest-tools.exe
```

I installed both packages.

In virt-manager, the graphics configuration used QXL and SPICE, including:

```text
Device type: spicevmc
Target type: virtio
Target name: com.redhat.spice.0
```

I also shared a Linux directory with Windows using the VirtIO-FS mount tag `proyectos`.

Eventually, the VM worked well:

- Shared clipboard between Ubuntu and Windows.
- Shared folders accessible from Windows.
- Proper SPICE display integration.
- Working VirtIO-FS support.

Everything looked ready.

Except for OpenDesign.

### OpenDesign Would Not Launch

I installed OpenDesign 0.27.1.

Double-clicking its desktop icon produced no window.

I also tried launching it from PowerShell with GPU acceleration disabled:

```powershell
& "$env:LOCALAPPDATA\Programs\Open Design\Open Design.exe" --disable-gpu
```

Nothing.

The application logs eventually revealed:

```text
packaged runtime failed

timed out waiting for daemon sidecar status
(sidecar runtime is starting)

packaged desktop exit
```

There was also an `ENOENT` error involving a Windows named pipe.

This suggested that OpenDesign's internal daemon was failing to initialize.

There was no convincing evidence that the issue was caused by QXL, SPICE, or VirtIO.

After spending time setting up an entire Windows environment, I still couldn't launch the application.

**Conclusion: running Windows inside a VM solely for OpenDesign was not worth the extra resource consumption.**

I abandoned the VM approach.

## 3. Why Docker Wasn't the Right Solution Either

I had previously experimented with OpenDesign in Docker on another Ubuntu machine.

The deployment used:

```yaml
image: ghcr.io/nexu-io/od:latest
```

I tried exposing Codex from the host system:

```yaml
environment:
  CODEX_HOME: /codex-home
  PATH: /opt/codex/bin:/usr/local/bin:/usr/bin:/bin

volumes:
  - /mnt/ducklake/opendesign/codex-cli:/opt/codex:ro
  - /mnt/ducklake/opendesign/codex-home:/codex-home
```

The OpenDesign container could not successfully use the external Codex environment.

Mounting a CLI executable into a container is not sufficient by itself. Dependencies, executable paths, credentials, and other runtime components must also be accessible.

Docker can certainly work, but it added a level of isolation and configuration complexity that I didn't need.

Since Codex was already installed and authenticated on Ubuntu, a native installation seemed more practical.

## 4. Preparing Ubuntu: Node.js, pnpm, and Codex

The next step was installing OpenDesign directly from source.

At the time of installation, my environment included:

```text
Node.js:   24.11.1
pnpm:      11.3.0
Codex CLI: 0.171.0
```

Codex was installed at:

```text
/home/hectorsa/.local/bin/codex
```

I verified authentication:

```bash
codex login status
```

Result:

```text
Logged in using ChatGPT
```

That was important: I wanted to use my existing ChatGPT authentication rather than set up a separate OpenAI API key.

### The pnpm Version Conflict

OpenDesign required pnpm 10.33.2, but my shell was using 11.3.0.

I initially tried:

```bash
corepack enable
corepack prepare pnpm@10.33.2 --activate
```

However:

```bash
pnpm --version
```

Still returned:

```text
11.3.0
```

Investigating with:

```bash
type -a pnpm
```

Revealed two installations:

```text
/home/hectorsa/.local/share/pnpm/bin/pnpm
/home/hectorsa/.nvm/versions/node/v24.11.1/bin/pnpm
```

Corepack actually had the correct version:

```bash
corepack pnpm --version
```

Output:

```text
10.33.2
```

The solution was to prioritize the Node.js directory managed by NVM:

```bash
export PATH="$HOME/.nvm/versions/node/v24.11.1/bin:$PATH"
rehash

pnpm --version
```

Result:

```text
10.33.2
```

I did not need to uninstall pnpm 11.

This distinction matters because OpenDesign's internal development tools launch subprocesses that may resolve `pnpm` through the system `PATH`.

## 5. Installing OpenDesign from Source

With the environment ready:

```bash
cd ~

git clone https://github.com/nexu-io/open-design.git

cd open-design

corepack pnpm install
```

The repository download was approximately 3.49 GiB.

The installation covered 29 workspace projects and installed more than 1,100 packages.

Several components were built successfully, including the daemon.

However, pnpm warned:

```text
Ignored build scripts:

@ffmpeg-installer/linux-x64
@ffprobe-installer/linux-x64
@google/genai
node-pty
```

This didn't prevent the initial installation from completing.

If one of these packages later fails because its installation script wasn't executed, pnpm provides:

```bash
corepack pnpm approve-builds
```

Build scripts should be reviewed rather than approved indiscriminately.

## 6. The Mysterious Daemon Already Running

My first attempt to start OpenDesign failed:

```bash
pnpm tools-dev run web
```

Error:

```text
daemon is already running in namespace default
at http://127.0.0.1:7457
```

I checked the daemon:

```bash
curl -s http://127.0.0.1:7457/api/health
```

Its response reported version:

```text
0.25.1
```

I had forgotten about an older OpenDesign installation.

The old installation was located at:

```text
/home/hectorsa/apps/open-design
```

The new installation was located at:

```text
/home/hectorsa/open-design
```

To identify the old process:

```bash
sudo ss -ltnp | grep ':7457'
```

Then:

```bash
ps -fp <PID>
```

After confirming its executable path, I stopped the old process.

A second conflict appeared on port 7456.

I repeated the inspection and stopped that process as well.

Finally:

```bash
ss -ltnp | grep -E ':(7456|7457)\b'
```

No remaining listeners.

**Lesson learned: always check for old processes and services before troubleshooting a new installation.**

## 7. OpenDesign Finally Started

After removing the port conflicts:

```bash
cd ~/open-design
pnpm tools-dev run web
```

This time:

```text
OpenDesign dev server ready

Web:    http://127.0.0.1:38785/
Daemon: http://127.0.0.1:43925/
```

I opened the web interface in Brave and selected Codex CLI.

My first successful test was generating an illustration of an orange tabby cat.

Codex created `gato.png`, and OpenDesign displayed the generated image inside the project.

**The native Ubuntu installation was finally working.**

## 8. Cleaning Up and Running OpenDesign with systemd

I asked Hermes, my AI agent, to remove the old OpenDesign 0.25.1 installation without touching the new installation.

After inspecting the services and processes, Hermes removed the old files and recovered approximately 3.7 GB of disk space.

It then configured OpenDesign 0.27.2 as a systemd user service.

The service file is:

```text
~/.config/systemd/user/open-design.service
```

It uses:

```text
WorkingDirectory=/home/hectorsa/open-design
```

The runtime loads Node.js through NVM, uses Corepack for pnpm, and includes Codex in the executable search path.

A dedicated namespace called `systemd` avoids conflicts with manually launched development instances.

The final fixed addresses are:

```text
Web:    http://127.0.0.1:7456
Daemon: http://127.0.0.1:7457
```

### Managing OpenDesign

```bash
systemctl --user status open-design.service

systemctl --user start open-design.service

systemctl --user stop open-design.service

systemctl --user restart open-design.service

journalctl --user -u open-design.service -f
```

To enable startup with my user session:

```bash
systemctl --user enable open-design.service
```

I deliberately did not enable `loginctl enable-linger`.

For a laptop, I prefer starting OpenDesign when I log into Ubuntu rather than keeping it running after the session ends.

## 9. Fixing the Project Deletion Bug

Once OpenDesign was running, I discovered that I couldn't delete projects.

The UI displayed:

```text
Delete project

Something went wrong. Please try again.
```

Hermes investigated the issue and found a problem affecting local-first installations without an authenticated Vela session.

The current session reported:

```text
loggedIn: false
```

However, the interface attempted to query the project's sharing status before allowing deletion.

That request returned:

```text
HTTP 409
WORKSPACE_IDENTITY_REQUIRED
```

Direct API deletion worked, so the daemon wasn't the problem.

Hermes identified an upstream issue and proposed fix:

- [Issue #8926](https://github.com/nexu-io/open-design/issues/8926)
- [Pull Request #8927](https://github.com/nexu-io/open-design/pull/8927)

I authorized Hermes to backport the proposed correction to my OpenDesign 0.27.2 checkout.

The patch changed 18 files and added test coverage for signed-out sessions.

The results:

| Validation               | Result     |
| ------------------------ | ---------- |
| Focused tests            | 42 passed  |
| Related regression tests | 243 passed |
| Skipped tests            | 4          |
| TypeScript typecheck     | Passed     |
| Project deletion from UI | Working    |

After the patch, I successfully deleted projects through the OpenDesign interface.

### Preserving the Patch

Hermes saved the patch at:

```text
/home/hectorsa/.cache/open-design-0.27.2-deletefix.patch
```

And created a backup Git branch:

```text
backup/pre-deletefix-e033aad1d1
```

The patch can be reversed, provided no subsequent changes conflict with it:

```bash
cd ~/open-design

git apply --reverse \
  ~/.cache/open-design-0.27.2-deletefix.patch
```

This local patch will need attention when updating OpenDesign.

## 10. First Video Attempt: HyperFrames Failed

With image generation working, I wanted to test video.

I requested a simple five-second animation of an orange cat moving its tail and raising a paw.

OpenDesign supports **HyperFrames**, which generates video from HTML, JavaScript animations, and deterministic frame rendering.

However, Codex failed before the animation could begin.

The error was:

```text
bwrap: setting up uid map: Permission denied
```

Initially, I suspected a missing FFmpeg installation.

But that turned out to be only part of the environment configuration.

## 11. Fixing FFmpeg Access from systemd

FFmpeg and FFprobe were already installed through Linuxbrew:

```text
/home/linuxbrew/.linuxbrew/bin/ffmpeg
/home/linuxbrew/.linuxbrew/bin/ffprobe
```

The problem was that the OpenDesign systemd service did not include Linuxbrew in its `PATH`.

I verified this with:

```bash
systemctl --user show open-design.service -p Environment
```

To avoid modifying the original service file, I created a systemd override:

```bash
systemctl --user edit open-design.service
```

The override is stored at:

```text
~/.config/systemd/user/open-design.service.d/override.conf
```

I added:

```ini
[Service]
Environment="PATH=/home/linuxbrew/.linuxbrew/bin:/home/hectorsa/.local/bin:/home/hectorsa/.nvm/versions/node/v24.11.1/bin:/usr/local/bin:/usr/bin:/bin"
```

Then applied it:

```bash
systemctl --user daemon-reload
systemctl --user restart open-design.service
```

I verified the effective process environment using:

```bash
pid=$(systemctl --user show -p MainPID --value open-design.service)

tr '\0' '\n' < /proc/$pid/environ | grep '^PATH='
```

Linuxbrew was now included.

But HyperFrames still failed.

The next issue was Ubuntu's sandbox restrictions.

## 12. Fixing Bubblewrap and AppArmor on Ubuntu 24.04

Bubblewrap (`bwrap`) provides sandboxing through Linux namespaces.

It was installed:

```bash
bwrap --version
```

Result:

```text
bubblewrap 0.9.0
```

Ubuntu reported:

```text
kernel.unprivileged_userns_clone = 1
kernel.apparmor_restrict_unprivileged_userns = 1
```

Interestingly, a direct Bubblewrap test succeeded from my terminal.

However, execution from a systemd user unit failed.

The kernel logs revealed:

```text
apparmor="DENIED"
profile="unprivileged_userns"
name="proc/.../uid_map"
denied_mask="wr"
```

That explained the earlier error: AppArmor was denying a write operation required to configure the user namespace.

### Installing the Official Bubblewrap AppArmor Profile

Rather than disabling AppArmor globally, I installed Ubuntu's additional profiles package:

```bash
sudo apt update
sudo apt install apparmor-profiles
```

This installed:

```text
/usr/share/apparmor/extra-profiles/bwrap-userns-restrict
```

I reviewed the profile before activating it.

Then:

```bash
sudo install -m 0644 \
  /usr/share/apparmor/extra-profiles/bwrap-userns-restrict \
  /etc/apparmor.d/bwrap-userns-restrict

sudo apparmor_parser -r \
  /etc/apparmor.d/bwrap-userns-restrict
```

Verification:

```bash
sudo aa-status | grep -Ei 'bwrap|unprivileged_userns'
```

The profiles `bwrap` and `unpriv_bwrap` were loaded.

I repeated the systemd sandbox test:

```bash
systemd-run --user --wait --pipe --collect \
  /usr/bin/bwrap \
  --ro-bind / / \
  --dev-bind /dev /dev \
  --proc /proc \
  -- /bin/true
```

This time:

```text
Finished with result: success
Main processes terminated with: code=exited/status=0
```

I also tested Codex:

```bash
codex sandbox -- /bin/true
```

It completed successfully.

**The sandbox issue was resolved.**

A security consideration: this AppArmor profile grants relatively broad permissions to Bubblewrap itself and can affect other applications, including Flatpak. It should be reviewed and monitored rather than treated as a harmless Codex-only exception.

## 13. HyperFrames Still Failed: The Missing Desktop Renderer

After fixing AppArmor, Codex could create the animation composition.

It generated files including:

```text
.hyperframes-cache/video/index.html
.hyperframes-cache/video/hyperframes.json
.hyperframes-cache/video/meta.json
```

But the MP4 export failed with:

```text
Open Design desktop is not running.
Open or upgrade the desktop client before rendering HyperFrames video.
```

This was an entirely different problem.

My installation was running the OpenDesign web interface and daemon, not the Electron desktop application.

I searched the source code:

```bash
rg -n -i \
  'desktop.*not running|desktop renderer' \
  apps/daemon/src apps/desktop/src
```

The error originated in:

```text
apps/daemon/src/sidecar/server.ts
```

Then I inspected the HyperFrames implementation in:

```text
apps/daemon/src/media/index.ts
```

And discovered the key to running it without Electron.

### OpenDesign Already Supports Headless Rendering

The source code contained:

```typescript
const usesHeadlessOverride = Boolean(process.env.HYPERFRAMES_BROWSER_PATH?.trim());
```

And:

```typescript
if (usesHeadlessOverride) {
  await runHyperFramesRender(compAbs, tmpOutput, onProgress);
}
```

OpenDesign supports a headless browser override specifically for daemon-only development environments.

That was exactly my setup.

Google Chrome was already installed at:

```text
/usr/bin/google-chrome
```

No Electron installation or source-code modification was necessary.

## 14. Enabling Chrome Headless for HyperFrames

I edited the systemd override again:

```bash
systemctl --user edit open-design.service
```

The final override became:

```ini
[Service]
Environment="PATH=/home/linuxbrew/.linuxbrew/bin:/home/hectorsa/.local/bin:/home/hectorsa/.nvm/versions/node/v24.11.1/bin:/usr/local/bin:/usr/bin:/bin"
Environment="HYPERFRAMES_BROWSER_PATH=/usr/bin/google-chrome"
```

After ensuring that no tasks were running, I restarted the service:

```bash
systemctl --user daemon-reload
systemctl --user restart open-design.service
```

I then returned to OpenDesign and asked Codex to export the existing composition.

This time it worked!

OpenDesign produced:

```text
gato-naranja.mp4
```

The result was:

| Property             | Value             |
| -------------------- | ----------------- |
| Duration             | 5 seconds         |
| Format               | MP4               |
| Resolution requested | 1280 × 720        |
| Frame rate requested | 24 FPS            |
| File size            | 355.3 KB          |
| Rendering            | Local HyperFrames |

The video showed a stylized orange cat in a nighttime scene.

**My first OpenDesign video had been generated entirely on Ubuntu using Chrome headless and FFmpeg.**

No Windows, no Electron Desktop, and no external media-generation API were needed for this animation.

## 15. Going Beyond Animation: Photorealistic Video with Fal.ai

The local animation was an important milestone, but I also wanted to try something more realistic.

OpenDesign includes integrations with external AI media providers, including [Fal.ai](https://fal.ai).

I already had a Fal.ai API key configured through:

**Settings → Media providers → Fal.ai**

My Fal.ai account had US$6.85 in available credits before this experiment.

The goal was to generate a five-second photorealistic video of an orange tabby cat sitting on a sofa.

### First Problem: The Cloud Model Catalog Returned HTTP 503

When I initially asked Codex to generate the video, it attempted to retrieve models from the OpenDesign Cloud catalog:

```bash
media models --cloud --json
```

That failed with:

```text
503 Service Unavailable
```

Codex correctly stopped before submitting a paid generation request.

However, I discovered that the local model catalog worked:

```bash
node apps/daemon/dist/cli.js media models --json
```

The corresponding daemon API also worked:

```bash
curl -s http://127.0.0.1:7457/api/media/models
```

The local catalog included Fal.ai models such as:

| Model          | OpenDesign model ID  |
| -------------- | -------------------- |
| Kling 2.1 Pro  | `kling-2.1-t2v-fal`  |
| Seedance 1 Pro | `seedance-1-pro-fal` |
| Wan 2.1        | `wan-2.1-t2v`        |
| Google Veo 3   | `veo-3-fal`          |
| Sora 2         | `sora-2`             |
| Sora 2 Pro     | `sora-2-pro`         |

This confirmed that OpenDesign's local media dispatcher supports Fal.ai independently of the Cloud catalog.

### Choosing a Model

My first choice was Kling 2.1, but Codex found that the corresponding Fal.ai endpoint was an older model with a relatively high generation cost.

For a simple five-second test, I wanted something cheaper.

I switched to **Kling 2.5 Turbo Pro**, using its exact Fal.ai endpoint:

```text
fal-ai/kling-video/v2.5-turbo/pro/text-to-video
```

The quoted price for my five-second generation was US$0.35.

I explicitly authorized one request at that estimated cost.

This was an important detail: AI agents can initiate billable operations, so I prefer setting a spending limit in the prompt.

### The Prompt

I instructed Codex to use Fal.ai rather than HyperFrames:

> Create a five-second photorealistic video of an orange tabby cat sitting on a sofa, slowly turning its head, blinking naturally, and gently moving its tail. Use Kling 2.5 Turbo Pro through Fal.ai. Aspect ratio 16:9. Save the result as realistic-cat.mp4.

Codex used OpenDesign's media dispatcher.

The supported command structure is:

```bash
node apps/daemon/dist/cli.js media generate \
  --surface video \
  --model fal-ai/kling-video/v2.5-turbo/pro/text-to-video \
  --length 5 \
  --aspect 16:9 \
  --prompt "A photorealistic orange tabby cat sitting on a sofa..." \
  --output realistic-cat.mp4
```

When executed outside the agent environment, this command also needs the appropriate project ID and daemon connection.

It is a billable operation and should only be run after verifying the model and current pricing.

### Success: My First Photorealistic AI Video

After submitting the generation request, Codex used the asynchronous media workflow.

The process involved:

```text
media generate
    ↓
Fal.ai generation task
    ↓
media wait
    ↓
MP4 downloaded into OpenDesign
```

There were a couple of unsuccessful intermediate polling attempts, but Codex continued checking the task and successfully retrieved the result.

OpenDesign displayed:

```text
realistic-cat.mp4
```

The final file:

| Property               | Value               |
| ---------------------- | ------------------- |
| Provider               | Fal.ai              |
| Model                  | Kling 2.5 Turbo Pro |
| Duration               | 5 seconds           |
| Aspect ratio           | 16:9                |
| Format                 | MP4                 |
| File size              | 7.6 MB              |
| Quoted generation cost | US$0.35             |

The result showed a realistic orange tabby cat sitting on a sofa in a softly illuminated living room.

This was a completely different output from HyperFrames.

The local renderer had generated a stylized animation using HTML and JavaScript. Fal.ai generated realistic video frames using a specialized AI video model.

**Both workflows now worked through the same OpenDesign interface.**

The quoted amount was US$0.35; the final charge can be verified in Fal.ai's billing dashboard.

## 16. The Key Insight: Codex Is the Orchestrator

After completing both video experiments, the architecture became much clearer.

OpenDesign isn't necessarily generating the media itself.

Instead, it provides the environment in which an AI agent can coordinate specialized tools.

In my setup:

```text
               OpenDesign
          (Web UI + Projects)
                    |
                    v
                Codex CLI
           (AI Orchestrator)
                    |
                    v
          OpenDesign Media CLI
          (media generate / wait)
                    |
          +---------+---------+
          |                   |
          v                   v
      HyperFrames           Fal.ai
    (Local Rendering)     (Cloud Models)
          |                   |
     Chrome Headless     Kling / Veo / Sora
       + FFmpeg          and other models
          |                   |
          +---------+---------+
                    |
                    v
             Generated MP4
             inside OpenDesign
```

This architecture is what makes OpenDesign particularly interesting.

The same agent can use different backends depending on the task.

For example:

| Prompt instruction                      | Expected workflow              |
| --------------------------------------- | ------------------------------ |
| Use HyperFrames                         | Local HTML animation           |
| Use Fal.ai with Kling                   | Photorealistic AI video        |
| Use Fal.ai with FLUX                    | AI image generation            |
| Use Veo through a configured provider   | AI video generation            |
| Choose the lowest-cost compatible model | Agent-assisted model selection |

The prompt directs the agent, but explicit model IDs and tool-output verification provide more reliable control than natural-language instructions alone.

### Why This Matters

I don't need to switch interfaces every time I want to use another generation model.

Codex can plan the work, call the corresponding tools, monitor asynchronous operations, and return the resulting files to OpenDesign.

The underlying provider can change while the user experience remains consistent.

For my future projects, I can imagine creating reusable agent instructions that establish rules such as:

- Prefer local rendering for simple animations.
- Use Fal.ai for photorealistic video.
- Compare model costs before selecting a provider.
- Require approval before billable API requests.
- Reuse existing project assets.
- Keep generated files organized inside the current project.

In other words, OpenDesign becomes a common interface for a growing collection of AI media tools.

## 17. Quick Reinstallation Checklist

If I need to reproduce this setup on another Ubuntu 24.04 machine, these are the main steps.

### Step 1: Prepare Node.js 24

Assuming NVM is installed:

```bash
nvm install 24
nvm use 24
```

### Step 2: Use the Compatible pnpm Version

```bash
corepack enable
corepack prepare pnpm@10.33.2 --activate

corepack pnpm --version
```

Verify the executable path if another version takes precedence:

```bash
type -a pnpm
```

### Step 3: Verify Codex

```bash
codex --version
codex login status
```

### Step 4: Clone OpenDesign

```bash
git clone https://github.com/nexu-io/open-design.git

cd open-design

corepack pnpm install
```

For exact reproducibility, use a known-compatible commit rather than assuming the latest `main` branch behaves identically.

### Step 5: Start the Web Development Server

```bash
pnpm tools-dev run web
```

Test image generation with Codex before configuring a permanent service.

### Step 6: Configure systemd

Create a user service with the correct NVM, Corepack, and Codex paths.

Use a dedicated namespace and bind to localhost.

### Step 7: Configure Multimedia Rendering

Install FFmpeg, FFprobe, and a compatible browser.

For my Linuxbrew and Chrome installation, the working systemd override was:

```ini
[Service]
Environment="PATH=/home/linuxbrew/.linuxbrew/bin:/home/hectorsa/.local/bin:/home/hectorsa/.nvm/versions/node/v24.11.1/bin:/usr/local/bin:/usr/bin:/bin"
Environment="HYPERFRAMES_BROWSER_PATH=/usr/bin/google-chrome"
```

### Step 8: Check Bubblewrap and AppArmor

Only if the sandbox fails with a user-namespace permission error, investigate AppArmor.

The profile used in my case was:

```text
/usr/share/apparmor/extra-profiles/bwrap-userns-restrict
```

Do not disable AppArmor globally just to make OpenDesign work. Review the security implications of any profile change.

### Step 9: Configure Media Providers

In OpenDesign:

```text
Settings
  → Media providers
    → Fal.ai
```

Enter the Fal.ai API key through the settings interface.

Do not insert API keys directly into prompts, command histories, or Git-tracked configuration files.

### Step 10: Verify the Local Media Catalog

```bash
node apps/daemon/dist/cli.js media models --json
```

Use exact model identifiers when possible.

### Step 11: Preserve Local Changes

Before updating:

```bash
git status
git log -1 --oneline
```

Preserve the project-deletion patch and compare it against upstream changes.

---

## 18. Final Status

At the end of this troubleshooting session:

| Component                        | Status                           |
| -------------------------------- | -------------------------------- |
| OpenDesign 0.27.2                | Working                          |
| Ubuntu 24.04 native installation | Working                          |
| Codex CLI 0.171.0                | Working                          |
| ChatGPT authentication           | Working                          |
| systemd user service             | Working                          |
| Image generation                 | Working                          |
| Project deletion                 | Fixed locally                    |
| Bubblewrap sandbox               | Working                          |
| AppArmor profile                 | Configured                       |
| FFmpeg / FFprobe                 | Available                        |
| Chrome headless rendering        | Working                          |
| HyperFrames MP4 generation       | Working                          |
| Fal.ai integration               | Working                          |
| Kling photorealistic video       | Working                          |
| OpenDesign Cloud model catalog   | Returned HTTP 503 during testing |
| Windows VM                       | Abandoned                        |
| Docker                           | Not used in final installation   |

### Remaining Work

Despite the progress, several items remain open.

**1. Investigate the occasional `node_repl` MCP error.**

The MCP works in isolated tests, but an earlier tool invocation failed. Its exact cause remains unknown.

**2. Make future updates safer.**

OpenDesign evolves rapidly, and my local project-deletion patch needs to be preserved or replaced when the upstream fix becomes available.

**3. Test other OpenDesign capabilities.**

Images and videos are now working, but there is more to explore:

- Presentations and slide generation.
- Diagrams and data visualization.
- Design systems and interactive prototypes.
- Other media providers and models.
- Advanced editing of existing assets.

**4. Monitor resource consumption.**

The Dell Vostro has sufficient RAM, but its Intel i5-7200U is relatively old. I want to monitor CPU and memory usage during longer OpenDesign sessions.

**5. Review the AppArmor configuration periodically.**

The Bubblewrap profile solved the sandbox issue, but its security implications and compatibility with other applications deserve continued attention.

## Conclusion

What began as an unsuccessful attempt to launch OpenDesign ended with a fully working AI-assisted design environment on Ubuntu.

The journey wasn't straightforward.

I first tried running Windows 10 in a virtual machine. That didn't solve the problem.

I had also experimented with Docker, but integrating my existing Codex environment proved unnecessarily complicated.

The native Linux installation eventually succeeded, but required solving several separate issues:

- Conflicting pnpm versions.
- Old OpenDesign processes occupying ports.
- systemd environment configuration.
- AppArmor restrictions on Bubblewrap.
- Missing Electron Desktop rendering capabilities.
- A local project-deletion bug.
- A Cloud catalog error when selecting AI media models.

The most useful discoveries were that **HyperFrames supports Chrome headless rendering** and that **OpenDesign can route media generation to Fal.ai through Codex**.

By the end of the day, I had successfully generated two different kinds of video:

**A five-second local animation using HyperFrames, Chrome, and FFmpeg.**

**A five-second photorealistic AI video using Kling 2.5 Turbo Pro through Fal.ai.**

Both were generated through the same OpenDesign interface.

My final architecture is remarkably simple:

**Ubuntu + OpenDesign + Codex CLI + ChatGPT + systemd + optional media providers.**

For an older laptop, this is a practical way to access modern generative AI capabilities without running large local video models or maintaining unnecessary virtual machines.

More importantly, it demonstrates the value of using an AI agent as an orchestrator.

Codex doesn't need to generate every asset itself. It needs to understand the request, choose the right tool, coordinate execution, and return the result.

That is what makes OpenDesign worth exploring further.

For now, image and video generation are working. Tomorrow, I'll continue experimenting with its other capabilities.

---

## References

- [OpenDesign — GitHub Repository](https://github.com/nexu-io/open-design)
- [OpenDesign — Quickstart](https://github.com/nexu-io/open-design/blob/main/QUICKSTART.md)
- [OpenDesign — Contributing Guide](https://github.com/nexu-io/open-design/blob/main/CONTRIBUTING.md)
- [OpenDesign Issue #8926](https://github.com/nexu-io/open-design/issues/8926)
- [OpenDesign PR #8927](https://github.com/nexu-io/open-design/pull/8927)
- [OpenAI Codex — GitHub](https://github.com/openai/codex)
- [Fal.ai — Model Catalog](https://fal.ai/models)
- [pnpm Documentation](https://pnpm.io/)
- [AppArmor Documentation](https://apparmor.net/)

_This article documents a real installation and troubleshooting session on November 22, 2026. Software versions, provider availability, API pricing, and implementation details may change over time._
