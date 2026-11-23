---
title: 'Running OpenDesign on Ubuntu 24.04: From a Failed Windows VM to a Native Codex Setup'
description: 'A hands-on account of getting OpenDesign running natively on Ubuntu with Codex CLI, resolving package-manager and daemon conflicts, configuring systemd, and fixing project deletion.'
pubDate: 2026-11-22
categories: ['Linux', 'AI']
tags: ['OpenDesign', 'Codex', 'Ubuntu', 'Linux', 'AI Agents', 'Open Source']
toc: true
---

## What Is OpenDesign?

[OpenDesign](https://github.com/nexu-io/open-design) is an **open-source alternative to Claude Design**, designed to create and edit visual content using AI agents.

The concept is straightforward: describe what you want to build in natural language, and an AI agent generates the corresponding artifacts. Depending on the available tools, these can include images, web interfaces, diagrams, presentations, and other visual assets.

One of OpenDesign's biggest advantages is its flexibility. Rather than being tied to a single AI provider, it can integrate with tools such as **Claude Code, OpenAI Codex CLI, OpenCode**, and other AI-powered development environments.

It also follows a _local-first_ approach, allowing developers to work with local files and existing CLI tools without relying entirely on a hosted environment.

My goal was to run OpenDesign on my **Dell Vostro laptop with Ubuntu 24.04**, using my existing Codex CLI installation authenticated through my ChatGPT account.

What initially looked like a straightforward installation turned into a troubleshooting adventure involving Windows virtualization, Docker, package manager conflicts, orphaned processes, systemd services, and even a source-code patch.

This article documents the entire experience and provides a reproducible installation guide for future reference.

---

## 1. My Hardware and Software Environment

My laptop is a Dell Vostro 14-3468 with the following specifications:

| Component           | Specification       |
| ------------------- | ------------------- |
| Operating system    | Ubuntu 24.04 LTS    |
| Processor           | Intel Core i5-7200U |
| CPU cores / threads | 2 / 4               |
| RAM                 | 32 GB               |
| Storage             | 1 TB SSD            |
| Architecture        | x86_64              |

Although I upgraded the RAM to 32 GB, the processor is relatively old.

For that reason, I prefer running applications natively whenever possible rather than introducing unnecessary virtualization overhead.

My objective was simple:

**Run OpenDesign locally, reuse my existing Codex CLI authentication, and avoid duplicating development environments.**

Unfortunately, my first attempts were unsuccessful.

## 2. First Attempt: Running OpenDesign Inside a Windows 10 VM

Because OpenDesign was not working properly on Ubuntu, I decided to try installing it on Windows 10.

Instead of replacing Ubuntu, I created a Windows 10 virtual machine using **QEMU/KVM and virt-manager**.

My assumption was that running the Windows version might solve the compatibility problems I had encountered on Linux.

### Configuring the virtual machine

After installing Windows 10, I installed several integration components:

- **WinFsp:** provides filesystem functionality required by VirtIO-FS on Windows.
- **VirtIO Windows Drivers:** optimized drivers for QEMU/KVM virtual hardware.
- **SPICE Guest Tools:** enables improved mouse, display, and clipboard integration.
- **VirtIO-FS:** allows sharing folders between the Linux host and Windows guest.

The VirtIO ISO included two installers:

```text
virtio-win-gt-x64.msi
virtio-win-guest-tools.exe
```

I installed both.

In virt-manager, I configured the display using QXL and SPICE, with the following communication channel:

```text
Device type: spicevmc
Target type: virtio
Target name: com.redhat.spice.0
```

I also configured VirtIO-FS to expose a Linux directory to Windows using the mount tag `proyectos`.

Eventually, everything worked as expected:

- Clipboard sharing between Ubuntu and Windows.
- Access to shared Linux folders.
- SPICE display integration.
- VirtIO-FS filesystem access.

From a virtualization perspective, the Windows environment was working correctly.

**Unfortunately, OpenDesign still refused to launch.**

### Investigating the Windows startup failure

I installed OpenDesign 0.27.1 on Windows 10.

Double-clicking its icon produced absolutely nothing: no application window, no visible error message.

I attempted to launch it from PowerShell with GPU acceleration disabled:

```powershell
& "$env:LOCALAPPDATA\Programs\Open Design\Open Design.exe" --disable-gpu
```

The result was the same.

After inspecting the application logs, I found:

```text
packaged runtime failed

timed out waiting for daemon sidecar status
(sidecar runtime is starting)

packaged desktop exit
```

Another message showed an `ENOENT` error when attempting to connect to a Windows named pipe.

OpenDesign was starting, but its internal daemon or sidecar process never became ready.

Although GPU compatibility was initially a suspect, the logs did not establish QXL or SPICE as the cause.

At that point, I had a properly configured Windows VM that still could not run the application I needed.

**Running an entire Windows installation on an older dual-core laptop just for one application no longer made sense.**

I decided to abandon that approach.

## 3. Why Docker Wasn't My Preferred Solution Either

I had previously attempted to deploy OpenDesign using Docker on another Ubuntu machine.

The deployment used the official container image:

```yaml
image: ghcr.io/nexu-io/od:latest
```

I tried exposing my host's Codex installation through mounted volumes:

```yaml
environment:
  CODEX_HOME: /codex-home
  PATH: /opt/codex/bin:/usr/local/bin:/usr/bin:/bin

volumes:
  - /mnt/ducklake/opendesign/codex-cli:/opt/codex:ro
  - /mnt/ducklake/opendesign/codex-home:/codex-home
```

However, OpenDesign could not successfully use Codex from outside the container.

The key lesson is that **mounting a CLI executable into a container is not equivalent to making it fully functional**.

The executable may depend on libraries unavailable in the container. Authentication files, environment variables, home directories, and runtime dependencies also need to be configured correctly.

Docker itself was not necessarily the problem, but it introduced complexity I didn't need.

Since Codex was already installed and authenticated on Ubuntu, I decided to eliminate that extra layer.

The new plan was to **build and run OpenDesign directly from its source code**.

## 4. Preparing Ubuntu for a Native Installation

OpenDesign supports working from source on Linux.

For the version I installed, the important requirements were:

- Node.js 24.
- pnpm 10.33.x.
- Git.
- An optional AI agent CLI, such as Codex or Claude Code.

I already had Node.js installed through NVM.

I checked my environment:

```bash
node --version
pnpm --version
command -v codex
codex --version
```

The results were:

```text
Node.js:   24.11.1
pnpm:      11.3.0
Codex CLI: 0.171.0
Codex:     /home/hectorsa/.local/bin/codex
```

Node.js was compatible, but there was one problem: **OpenDesign required pnpm 10.33.2, while my shell was using pnpm 11.3.0**.

### Solving the pnpm version conflict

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

To investigate, I ran:

```bash
type -a pnpm
```

The output revealed two installations:

```text
/home/hectorsa/.local/share/pnpm/bin/pnpm
/home/hectorsa/.nvm/versions/node/v24.11.1/bin/pnpm
```

The first installation had priority in my shell's `PATH`.

Interestingly, Corepack was already using the correct version:

```bash
corepack pnpm --version
```

Output:

```text
10.33.2
```

The solution was to temporarily prioritize the Node.js installation managed by NVM:

```bash
export PATH="$HOME/.nvm/versions/node/v24.11.1/bin:$PATH"
rehash

pnpm --version
```

This time:

```text
10.33.2
```

Problem solved.

I did not need to uninstall pnpm 11.

This turned out to be particularly important because OpenDesign's development tools invoke `pnpm` through subprocesses. Even when the initial command uses Corepack, a child process might find the wrong executable through `PATH`.

**Lesson learned:** with Node.js monorepos, the package manager version and executable resolution order can matter just as much as the Node.js version.

## 5. Cloning and Installing OpenDesign

With the environment ready, I cloned the repository:

```bash
cd ~

git clone https://github.com/nexu-io/open-design.git

cd open-design
```

The repository was larger than I expected.

Git downloaded approximately 3.49 GiB and checked out more than 14,000 files.

Next, I installed the dependencies:

```bash
corepack pnpm install
```

The installation covered 29 workspace projects and added 1,116 packages.

Several internal components were compiled successfully, including the daemon and development tools.

At the end, pnpm displayed a warning:

```text
Ignored build scripts:

@ffmpeg-installer/linux-x64
@ffprobe-installer/linux-x64
@google/genai
node-pty
```

The installation itself completed successfully.

However, these warnings are worth remembering. Some packages, particularly native modules like `node-pty`, may require their build scripts to be explicitly approved.

If needed, pnpm provides:

```bash
corepack pnpm approve-builds
```

I would only approve the necessary dependencies rather than enabling every build script indiscriminately.

### Verifying Codex authentication

Before launching OpenDesign, I confirmed that Codex was already authenticated:

```bash
codex login status
```

Output:

```text
Logged in using ChatGPT
```

This was exactly what I wanted.

I could reuse my existing ChatGPT authentication instead of configuring another API key.

## 6. Another Surprise: An Old OpenDesign Daemon Was Still Running

I attempted to start OpenDesign:

```bash
pnpm tools-dev run web
```

But received:

```text
daemon is already running in namespace default
at http://127.0.0.1:7457
```

Something was already using the daemon port.

To identify it, I queried the health endpoint:

```bash
curl -s http://127.0.0.1:7457/api/health
```

The response included:

```json
{
  "ok": true,
  "version": "0.25.1"
}
```

That explained the conflict.

I had forgotten about an older OpenDesign installation.

My new checkout was located at:

```text
/home/hectorsa/open-design
```

But the running daemon belonged to:

```text
/home/hectorsa/apps/open-design
```

I identified the running process:

```bash
sudo ss -ltnp | grep ':7457'
```

Then inspected its command line:

```bash
ps -fp <PID>
```

After confirming it belonged to the old installation, I stopped it using `kill`.

Unfortunately, the next attempt revealed another conflict:

```text
web is already running in namespace default
at http://127.0.0.1:7456
```

A second process from OpenDesign 0.25.1 was still running.

I repeated the process inspection and termination.

Finally, I verified both ports were free:

```bash
ss -ltnp | grep -E ':(7456|7457)\b'
```

No listeners remained.

**Lesson learned:** before troubleshooting a fresh installation, check for old services, processes, and occupied ports. Otherwise, you may end up debugging the wrong version of the application.

## 7. Success: OpenDesign Running Natively on Ubuntu

I tried launching OpenDesign again:

```bash
cd ~/open-design
pnpm tools-dev run web
```

This time, everything worked:

```text
OpenDesign dev server ready

Web:    http://127.0.0.1:38785/
Daemon: http://127.0.0.1:43925/

Press Ctrl+C to stop
```

Finally!

I opened the web interface in Brave and confirmed that Codex CLI was available.

For my first test, I asked Codex to generate an illustration of an orange tabby cat.

It completed the task, created `gato.png`, and displayed the generated image inside the OpenDesign project.

The task took approximately three minutes.

I later tested another image generation request involving Lombard Street in San Francisco.

At this point, the main integration was working:

**OpenDesign → Codex CLI → project files → web interface**

No Windows VM, no Docker container, and no separate Codex authentication setup.

## 8. Cleaning Up the Old Installation

Before configuring automatic startup, I wanted to remove OpenDesign 0.25.1.

I delegated that task to **Hermes, my AI agent**, with strict instructions to inspect running processes, services, and user data before deleting anything.

Hermes confirmed that the old installation was located at:

```text
/home/hectorsa/apps/open-design
```

It removed the old directory and its associated systemd service.

The cleanup recovered approximately:

```text
3.7 GB
```

The new installation under `~/open-design` remained untouched.

One important precaution: the old directory also contained internal data and caches.

Anyone repeating this process should verify whether those directories contain projects or configuration that need to be preserved.

## 9. Configuring OpenDesign as a systemd User Service

Running OpenDesign manually worked, but I wanted it to start automatically when I logged into Ubuntu.

Hermes configured a **systemd user service** at:

```text
~/.config/systemd/user/open-design.service
```

The service uses the new installation:

```text
WorkingDirectory=/home/hectorsa/open-design
```

It also loads the proper runtime environment:

- Node.js 24 through NVM.
- pnpm 10.33.2 through Corepack.
- Codex CLI from `~/.local/bin`.
- My existing ChatGPT authentication.

A dedicated namespace named `systemd` isolates the service from manually launched development instances.

The main service options include:

```ini
[Service]
Type=simple
WorkingDirectory=/home/hectorsa/open-design
Restart=on-failure
RestartSec=5s
KillMode=control-group
TimeoutStopSec=45s

[Install]
WantedBy=default.target
```

This is only an excerpt, not the complete service file.

The actual unit also includes the environment variables and startup command.

For future reinstalls, I should preserve a full copy:

```bash
cp ~/.config/systemd/user/open-design.service \
   ~/open-design.service.backup
```

The configured service uses fixed ports:

```text
Web:    http://127.0.0.1:7456
Daemon: http://127.0.0.1:7457
```

Both listen on localhost rather than being exposed to the network.

### Managing the service

These are the essential commands:

```bash
# Check status
systemctl --user status open-design.service

# Start
systemctl --user start open-design.service

# Stop
systemctl --user stop open-design.service

# Restart
systemctl --user restart open-design.service

# View live logs
journalctl --user -u open-design.service -f
```

To enable automatic startup when the user session starts:

```bash
systemctl --user enable open-design.service
```

Hermes also verified that:

- The service starts correctly.
- Stopping it releases its ports.
- Child processes are terminated properly.
- A simulated failure triggers automatic recovery.
- Codex remains authenticated and available.

I deliberately did not enable `loginctl enable-linger`.

For a personal laptop, I prefer having the service run only while my user session is active.

One important consideration is that the service still executes OpenDesign using the development command:

```bash
pnpm tools-dev run web
```

This works for my current needs, but it is not the same as a fully packaged production deployment.

## 10. Fixing a Bug That Prevented Project Deletion

Once OpenDesign was running reliably, I encountered another problem.

I could create projects, generate images, and use Codex, but I could not delete projects from the UI.

Every attempt displayed:

```text
Delete project

Something went wrong. Please try again.
```

The Delete button was blocked.

Hermes investigated the source code and discovered that the issue was related to **local-first installations without an authenticated Vela session**.

In my environment, the session state was:

```text
loggedIn: false
```

Before deleting a project, OpenDesign attempted to retrieve its sharing state.

The API returned:

```text
HTTP 409
WORKSPACE_IDENTITY_REQUIRED
```

However, deleting a temporary project directly through the API worked correctly.

This proved that the daemon could delete projects and that the problem was in the frontend's deletion confirmation logic.

### Applying a local backport of PR #8927

Hermes found that the behavior matched an existing upstream issue:

- [Issue #8926](https://github.com/nexu-io/open-design/issues/8926)
- [Pull Request #8927](https://github.com/nexu-io/open-design/pull/8927)

The proposed fix distinguishes between two different situations:

1. A session explicitly confirmed as signed out.
2. A user identity that is still loading or has failed to resolve.

The original frontend logic treated these states too similarly, which caused the deletion confirmation to fail.

I authorized Hermes to adapt the upstream fix to my local OpenDesign 0.27.2 checkout.

The patch modified 18 files, including session-state integration, deletion flows, and automated tests.

The validation results were encouraging:

| Validation                  | Result     |
| --------------------------- | ---------- |
| Focused tests               | 42 passed  |
| Related regression suite    | 243 passed |
| Skipped tests               | 4          |
| TypeScript typecheck        | Passed     |
| Project deletion through UI | Successful |
| Codex integration           | Unaffected |
| systemd service             | Healthy    |

Hermes created a temporary project, deleted it through the actual web interface, and verified that the API returned `404 PROJECT_NOT_FOUND` afterward.

I then tested project deletion myself.

**It finally worked.**

### Preserving the local patch

The fix is local and may need to be reconciled with future upstream updates.

Hermes saved a reversible patch at:

```text
/home/hectorsa/.cache/open-design-0.27.2-deletefix.patch
```

It also created a backup branch:

```text
backup/pre-deletefix-e033aad1d1
```

If necessary, I can reverse the patch:

```bash
cd ~/open-design

git apply --reverse \
  ~/.cache/open-design-0.27.2-deletefix.patch
```

Before reverting or updating, I should ensure no tasks are active and preserve any subsequent local changes.

Ideally, a future upstream release will include the fix, allowing me to remove the local modifications.

## 11. One Remaining Issue: The node_repl MCP Server

During one of my Codex image-generation tests, OpenDesign displayed:

```text
mcp__node_repl__js — Error
```

Initially, I suspected an MCP integration issue.

Hermes investigated the effective Codex configuration and found that `node_repl` was defined in:

```text
~/.codex/config.toml
```

Its executable was located under ChatGPT Desktop resources:

```text
/usr/lib/chatgpt/resources/cua_node/bin/node_repl
```

This distinction matters.

**The MCP is not part of OpenDesign itself.** It is inherited from the Codex environment.

Hermes tested the MCP independently using the service's environment.

The server successfully:

- Responded to MCP initialization.
- Listed its available tools.
- Executed a simple JavaScript expression.

The test expression was:

```javascript
1 + 1;
```

It completed without errors.

Unfortunately, the original failing MCP call could not be reproduced.

Therefore, there is not enough evidence to conclude that the MCP is misconfigured or incompatible with OpenDesign.

The server was left enabled.

For now, this issue remains under observation.

If it happens again, I will need to capture the complete error, timestamp, and associated Codex run identifier.

## 12. Quick Reinstallation Guide for Ubuntu 24.04

If I need to repeat this installation on another Ubuntu machine, this is the procedure I would follow.

### Step 1: Install or activate Node.js 24

Assuming NVM is already installed:

```bash
nvm install 24
nvm use 24

node --version
```

### Step 2: Configure pnpm

```bash
corepack enable
corepack prepare pnpm@10.33.2 --activate

corepack pnpm --version
```

If the regular `pnpm` command reports another version:

```bash
type -a pnpm
```

Check the PATH order.

On my system, the fix was:

```bash
export PATH="$HOME/.nvm/versions/node/v24.11.1/bin:$PATH"
rehash
```

The Node.js directory must be adjusted to match the version installed on the target machine.

### Step 3: Verify Codex CLI

```bash
command -v codex
codex --version
codex login status
```

Codex must be installed and authenticated before testing its integration with OpenDesign.

### Step 4: Clone and install OpenDesign

```bash
cd ~

git clone https://github.com/nexu-io/open-design.git
cd open-design

corepack pnpm install
```

### Step 5: Launch OpenDesign

Make sure the correct pnpm version is being resolved:

```bash
pnpm --version
```

Then launch:

```bash
pnpm tools-dev run web
```

Open the local URL displayed in the terminal.

Development-mode ports may vary between runs.

### Step 6: Test Codex integration

Inside OpenDesign, verify that Codex is detected and execute a small task.

For example:

> Create a square illustration of an orange tabby cat against a light-blue background and save it to the project.

This verifies that Codex can execute, create files, and return results through OpenDesign.

### Step 7: Configure systemd

Only after successful manual testing should the application be configured as a service.

The service should explicitly define:

- The correct working directory.
- Node.js and pnpm paths.
- Codex CLI availability.
- A dedicated namespace.
- Proper child-process cleanup.
- Localhost-only access.

The full service file should be copied and adapted rather than reconstructed from the abbreviated example in this article.

### Step 8: Check for existing installations

Before starting OpenDesign, check for processes occupying its ports:

```bash
ss -ltnp | grep -E ':(7456|7457)\b'
```

Also verify existing systemd services:

```bash
systemctl --user list-units --type=service |
  grep -i open-design
```

This can prevent the conflicts I encountered with OpenDesign 0.25.1.

### Step 9: Preserve local patches before updating

Before pulling a new version:

```bash
cd ~/open-design

git status
git log -1 --oneline
```

If the checkout contains local modifications, back them up or commit them before attempting an update.

In particular, check whether the upstream version already includes the project-deletion fix.

---

## 13. Final Setup and Remaining Work

By the end of the troubleshooting session, my Dell Vostro was running this configuration:

| Component            | Final status                |
| -------------------- | --------------------------- |
| Ubuntu 24.04         | Running                     |
| OpenDesign 0.27.2    | Native source installation  |
| Codex CLI 0.171.0    | Authenticated with ChatGPT  |
| systemd user service | Enabled and running         |
| Web interface        | `127.0.0.1:7456`            |
| Daemon               | `127.0.0.1:7457`            |
| Image generation     | Working                     |
| Project deletion     | Fixed with a local patch    |
| Windows 10 VM        | Abandoned as the solution   |
| Docker               | Not used in the final setup |

### What still needs attention?

**1. Investigate the occasional node_repl MCP failure.**

The server works independently, but the original failure remains unexplained.

**2. Preserve and eventually retire the local deletion patch.**

The changes should be committed locally and compared with future OpenDesign releases.

**3. Create a controlled update procedure.**

Because OpenDesign is evolving rapidly, updating the source tree could introduce conflicts with local modifications.

A safe procedure should include a backup, code review, dependency installation, validation, and a controlled service restart.

**4. Monitor resource consumption.**

Running natively avoids the overhead of a Windows VM, but OpenDesign still uses Node.js, a daemon, and auxiliary processes.

I want to monitor its actual CPU and memory consumption on the i5-7200U.

**5. Explore more capabilities.**

Image generation works, but I still want to test diagrams, dashboards, presentations, and other design artifacts using Codex and my existing development tools.

## Conclusion

This experience reinforced an important lesson I have learned repeatedly while working with open-source software:

**Adding more infrastructure is not always the best way to solve a compatibility problem.**

My first attempt was to introduce another operating system through virtualization.

My second option was Docker, which offered isolation but complicated access to my existing Codex installation.

The approach that ultimately worked was the simplest architecturally: **running OpenDesign directly from source on Ubuntu**.

The most significant obstacles were not hardware limitations. They were environment details: package manager versions, PATH precedence, old processes, and a frontend bug affecting unauthenticated local sessions.

With the help of Hermes, my AI agent, I was also able to automate much of the investigation, cleanup, and testing, including adapting an upstream pull request into a working local patch.

The result is a much cleaner environment:

**Ubuntu + OpenDesign + Codex CLI + ChatGPT + systemd**

No Windows virtualization, no Docker container, and no duplicated Codex credentials.

For an older laptop, this is a far more practical setup.

More importantly, I now have a documented installation process that I can reproduce, maintain, and troubleshoot in the future.

Sometimes the best technical solution isn't adding another layer. It's removing the unnecessary ones.

---

## References

- [OpenDesign — Official GitHub Repository](https://github.com/nexu-io/open-design)
- [OpenDesign — Quickstart](https://github.com/nexu-io/open-design/blob/main/QUICKSTART.md)
- [OpenDesign — Contributing Guide](https://github.com/nexu-io/open-design/blob/main/CONTRIBUTING.md)
- [OpenDesign Issue #8926 — Project Deletion](https://github.com/nexu-io/open-design/issues/8926)
- [OpenDesign PR #8927 — Project Deletion Fix](https://github.com/nexu-io/open-design/pull/8927)
- [Node.js](https://nodejs.org/)
- [pnpm Documentation](https://pnpm.io/)
- [OpenAI Codex — GitHub](https://github.com/openai/codex)

_This article documents a real installation and troubleshooting session conducted on November 22, 2026. Software versions, commands, and behavior may change in future OpenDesign releases._
