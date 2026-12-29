---
icon: material/robot-outline
---

# Coding Agents

---

## What Data Can Go Into AI Tools

We have access to four AI tools, and they have different rules about which data you can use with them.

<div class="ai-data-rules" markdown>

| | Children's National Codex | Children's National Claude through Databricks | Children's National Microsoft Copilot | Rokita Lab Claude Team |
|---|---|---|---|---|
| HIPAA-compliant | Yes, **only** with Children's National SSO login | Yes, **only** when connected through our Databricks workspace | Yes, **only** with Children's National SSO login | **No** |
| Sign in with | Children's National SSO login | Children's National SSO login to Databricks | Children's National SSO login | Children's National email address with a personal password (**not** SSO) |
| Protected health information (PHI) | Yes | Yes | Yes | **No** |
| Germline variant data | Yes | Yes | Yes | Only pathogenic/likely pathogenic (P/LP) variants that we would release with a manuscript |
| Raw data files (e.g., FASTQ, BAM/CRAM, germline VCF) | Do not upload; use Codex to write code that runs on the files in AWS, the HPC, or CAVATICA | **No** (except creating MD5 checksums); have Claude write code that you run yourself in AWS, the HPC, or CAVATICA | **No**; do not upload. Raw files stay in AWS, the HPC, or CAVATICA | **No** (except creating MD5 checksums); have Claude write code that you run yourself |
| Code, de-identified summary data, documentation | Yes | Yes | Yes | Yes |

</div>

!!! info "What counts as SSO?"
    **Single sign-on (SSO)** means you sign in with your Children's National credentials: the username and password you use for your other Children's National accounts.
    Signing in with your Children's National **email address** and a personal password you created for that tool is **not** SSO.
    Codex, Copilot, and Claude through Databricks use SSO. The Rokita Lab Claude Team does not.

!!! danger "Codex and Copilot are only HIPAA-compliant when you sign in with your Children's National SSO login"
    The "Yes" answers in the Codex and Copilot columns apply **only** when you sign in with your Children's National single sign-on (SSO) account.
    Codex or Copilot used with a personal account, or without signing in, is **not** HIPAA-compliant; never enter PHI or germline variant data there.
    See [Running Codex Locally](#running-codex-locally) and [Children's National Microsoft Copilot](#childrens-national-microsoft-copilot) for how to sign in correctly.

!!! danger "Claude has two sets of rules, depending on how you connect"
    Claude is HIPAA-compliant **only** when it is connected through our Databricks workspace.
    The same apps signed in to the Rokita Lab Claude Team, or to a personal account, are **not**; never enter PHI or germline variant data there.
    See [Using Claude Through Databricks](#using-claude-through-databricks) for how to connect correctly.

!!! warning "When in doubt, use Codex or Claude through Databricks"
    The Rokita Lab Claude Team is not approved for PHI or full germline variant data.
    If your work touches either of these, use Claude through Databricks or Children's National Codex, which the Children's National AI/ML team maintains for this purpose. See [Using Claude Through Databricks](#using-claude-through-databricks), [Running Codex Locally](#running-codex-locally) or [Running Codex CLI on an Ubuntu EC2 Instance](#running-codex-cli-on-an-ubuntu-ec2-instance) for setup.

!!! danger "Do not let Claude read raw data files"
    This applies to Claude through Databricks **and** the Rokita Lab Claude Team.
    Claude must not open, read, or process raw data files, such as CRAM, BAM, FASTQ, or germline VCF files, even if you never upload them.
    When Claude Code runs on an EC2 instance or the HPC, it can open files there directly, so do not ask it to work on them.
    The only exception is creating MD5 checksums (`md5sum`).
    Somatic VCF files are OK, since we release them openly.
    Instead, ask Claude to write the code, and then run that code yourself outside of Claude.

!!! note "Raw data stays in secure environments"
    Raw data files should only be stored and processed in our secure environments: [AWS](aws.md) (a HIPAA-compliant environment), the [HPC](access.md#high-performance-cluster-hpc), or [CAVATICA](cavatica.md).
    Do not upload raw files to any AI tool.
    Instead, ask the coding agent to write code (for example, a script or workflow), and then run that code on the raw files in one of these environments.

!!! tip "Run bulk deletes yourself"
    Coding agents may refuse, or ask for confirmation, before running bulk cloud deletes such as `aws s3 rm --recursive`.
    Expect to review and run these commands yourself.

---

## Using Claude Code with the Rokita Lab Claude Team

The Rokita Lab Claude Team includes Claude Code, which can be run from the terminal or through the VS Code extension.
The steps below cover installation; see the [Claude Code documentation](https://code.claude.com/docs/en/overview) for everything else.

- Sign in with your Children's National email address. This is not SSO, so this account is **not** HIPAA-compliant. Do not use a personal Claude account.
- You must be added to the lab's Claude Team access group before you can sign in. Contact Jo Lynne Rokita to request access.
- Follow the data rules in [What Data Can Go Into AI Tools](#what-data-can-go-into-ai-tools). Do not let Claude read raw data files, including on an EC2 instance or the HPC.

### Installing Claude Code (Local or EC2)

The installation steps are the same on your local Mac and on an Ubuntu EC2 instance.
Node.js is not required.

```bash
# Install Claude Code (macOS or Linux)
curl -fsSL https://claude.ai/install.sh | bash

# Check the installation
claude --version
```

On a Mac, you can install with Homebrew instead (`brew install --cask claude-code`), but Homebrew installs do not update automatically.
Run `brew upgrade claude-code` to update.

To start Claude Code, change to your project directory and run `claude`:

```bash
cd /path/to/your/project
claude
```

The first time you run `claude`, it asks you to sign in through your browser.
Sign in with your Children's National email address.
On an EC2 instance with no browser, Claude Code prints a sign-in link instead. Open the link in the browser on your local computer, sign in, then copy the code it shows and paste it back into the Claude Code prompt on the instance.
To switch accounts later, type `/login` in a Claude Code session.

Run `claude doctor` if the installation is not working.

### VS Code Extension

Install the [Claude Code extension](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code) from the VS Code Marketplace, or search for "Claude Code" in the Extensions view (`Cmd+Shift+X`).
To open it, open the Command Palette (`Cmd+Shift+P`), type "Claude Code", and select **Open in New Tab**.
If you use VS Code Remote-SSH to work on an EC2 instance, install the extension on the remote host when VS Code asks.

---

## Using Claude Through Databricks

You can also run Claude Code and Claude Desktop through our Databricks workspace.
You sign in to Databricks with your Children's National SSO login, so you don't need an API key.

This is the institutional version of Claude, and it follows the same data rules as Children's National Codex: PHI and germline variant data are allowed, but raw data files are not.
This includes raw files that Claude Code could open directly on an EC2 instance or the HPC (see [What Data Can Go Into AI Tools](#what-data-can-go-into-ai-tools)).

!!! danger "Check your connection before entering PHI"
    Only Claude connected through our Databricks workspace is HIPAA-compliant.
    Start Claude Code with `ug claude`, and run `ug status` to confirm which workspace you are using.
    In Claude Desktop, check that you signed in through Databricks, not with a Claude account.

### Before You Start

You must be in both of these groups:

- The group with a Claude policy exception
- The Databricks Active Directory (AD) group for BTI Bioinformatics

To request access to either group, contact Dr. Rokita.

Then check that you can sign in to the [Databricks workspace](https://adb-4066047606628959.19.azuredatabricks.net/){target="_blank" rel="noopener"} in your browser.
To use Claude Desktop, install the [latest version](https://claude.com/download) first.

### Set Up Claude Code and Claude Desktop

The Unity Gateway command line tool (`ug`) sets up Claude Code and, if it is installed, Claude Desktop.

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/), then use it to install `ug` (see the [Databricks quickstart](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-quickstart)):

    ```bash
    uv tool install unity-gateway
    ug --version
    ```

2. Quit Claude Desktop if it is open, then run:

    ```bash
    ug configure --agents claude --model-location prod_team_brain_tumor_institute.default
    ```

    If you are asked for a workspace, enter `https://adb-4066047606628959.19.azuredatabricks.net`.
    Sign in through your browser when prompted.

3. Start Claude Code from your project directory:

    ```bash
    cd /path/to/your/project
    ug claude
    ```

4. For Claude Desktop, reopen the app and start a conversation in **Code** or **Cowork**.

!!! note "This changes your existing Claude setup"
    By default, `ug configure` also writes machine-wide Claude Code settings, so it may ask for your computer password.
    To undo the setup and restore your earlier settings, run `ug revert`.

For other commands, see the [ug CLI reference](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-ug-cli).

### Set Up Claude Desktop Manually

Use these steps only if `ug` does not work for you.

??? note "Manual setup steps"

    1. In Claude Desktop, go to **Help** → **Troubleshooting** → **Enable Developer Mode**.
    2. Go to **Developer** → **Configure Third-Party Inference**.
    3. Enter these settings exactly as shown, with no trailing slashes. The app may label some of them as deprecated, but they still work.

        | Field | Value |
        |---|---|
        | Inference provider | `Gateway` |
        | Credential kind | `Interactive sign-in` |
        | Gateway base URL | `https://adb-4066047606628959.19.azuredatabricks.net/ai-gateway/anthropic` |
        | Gateway sign-in | `Browser` |
        | Client ID | `https://claude.ai/oauth/claude-code-client-metadata` |
        | Issuer URL | `https://adb-4066047606628959.19.azuredatabricks.net/oidc` |
        | Bearer token | `Access token` |
        | Scopes | `ai-gateway` |
        | Append `offline_access` | Enabled |

    4. Add each model you want to use to the model list, using its full name (`prod_team_brain_tumor_institute.default.<model-name>`). You can find the names in the Databricks workspace. The first model in the list is the default.
    5. Click **Test connection** and sign in through your browser. Do not continue until the test passes.
    6. Click **Apply Changes**, then **Save & Restart**.
    7. When the app reopens, click **Sign in with your organization**, then send a short test message.

### Troubleshooting Claude Through Databricks

| Symptom | Fix |
|---|---|
| `ug` setup is not working | Run `ug doctor` to check your installation and get suggested fixes. |
| A model is missing | Run the `ug configure` command above again. For manual setup, check the model list. |
| Sign-in fails, or you get a 401 error | Check that you are in both groups listed above; if not, contact Dr. Rokita. For manual setup, also check the Client ID, Issuer URL, Bearer token, and Scopes. |
| "Invalid client" error (manual setup) | Use the full Client ID URL, including `https://`. |
| 404 error when you send a message (manual setup) | Check that the base URL ends in `/ai-gateway/anthropic`, not `/v1`, and that the model name is correct. |

---

## Children's National Microsoft Copilot

Full-time staff can request a Microsoft 365 Copilot license by submitting a ServiceNow ticket.
Once you have a license, open Copilot from Outlook in your web browser.

!!! danger "Use only the Children's National SSO version"
    Only Children's National Copilot opened with your Children's National SSO login is HIPAA-compliant.
    Before entering PHI or germline variant data, check that you are signed in with your Children's National SSO login, not a personal account.
    Copilot with a personal Microsoft account, or without signing in, is not HIPAA-compliant.

---

## Running Codex Locally

The AI/ML team at Children's National maintains internal coding agents for our use. 
Follow the guide at [Children's National Codex CLI setup guide](https://aiml-apim-dev.azure-api.net/developer-docs/Coding%20Assistants/codex-cli-setup/) for the supported-user requirements, Codex installation, the `cnh-token.py` authentication script, and the Azure/APIM configuration. 
To request access, see [AI/ML Requests](access.md#aiml-requests).

### Prerequisites

- Codex CLI version 0.146.0 is installed on your computer. (version 0.147 does not work with our Azure models.)
- Python 3.12 or later.
- The `cnh-token.py` script has been downloaded from the Children's National setup guide.
- You are in an approved user group for the Children's National coding-assistant endpoint.
- Optional: VS Code Codex extension

```bash
# Make yourself an admin and install the codex CLI
brew install node
brew install nvm
npm install -g @openai/codex@0.146.0
```

### Open the ChatGPT App

Once Codex is installed, you can open the ChatGPT desktop app from your terminal:

```bash
codex app
```

If the app is not installed yet, this command opens its installer.
To open the app in a specific project, add the path: `codex app /path/to/your/project`.

!!! danger "Check how you are signed in before entering PHI"
    The app follows the same rule as the rest of Codex: it is only HIPAA-compliant with your Children's National SSO login.
    Do not enter PHI or germline variant data if the app is signed in with a personal ChatGPT account.

---

## Running Codex CLI on an Ubuntu EC2 Instance

This guide explains how to authenticate and run Codex CLI on a headless Ubuntu EC2 instance. 
The instance does not need a browser: the browser on your local computer completes the Microsoft sign-in through an SSH port-forwarding tunnel.
The steps below address the EC2-specific authentication flow.


### Prerequisites

- Codex CLI version 0.146.0 is installed on the EC2 instance. (version 0.147 does not work with our Azure models.)
- Python 3.12 or later is available on the instance.
- The `cnh-token.py` script has been downloaded from the Children's National setup guide.
- You can connect to the instance over SSH from your local computer.
- You are in an approved user group for the Children's National coding-assistant endpoint.

### Steps

#### 1. Create a Python virtual environment

Ubuntu may prevent packages from being installed into its system Python
environment because of [PEP 668](https://peps.python.org/pep-0668/). Install the
authentication dependencies in an isolated virtual environment instead.

On the EC2 instance:

```bash
# Install Python 3.12 and venv support if needed.
sudo apt-get update
sudo apt-get install -y python3.12 python3.12-venv

# Create the virtual environment inside ~/.codex.
python3.12 -m venv ~/.codex/venv

# Install the authentication dependencies into the virtual environment.
~/.codex/venv/bin/python -m pip install --upgrade pip
~/.codex/venv/bin/python -m pip install msal msal-extensions

# Verify the dependencies.
~/.codex/venv/bin/python -c "import msal, msal_extensions; print('ok')"
```

Save `cnh-token.py` to `~/.codex/cnh-token.py`, or use another location and
update the path in `~/.codex/config.toml`. The authentication command must use
the virtual environment's Python:

```toml
[model_providers.azure.auth]
command = "/home/<user>/.codex/venv/bin/python"
args = ["/home/<user>/.codex/cnh-token.py"]
timeout_ms = 120000
```

Replace `<user>` with the EC2 instance user, such as `ubuntu` or `ec2-user`.

#### 2. Start authentication on the EC2 instance

Open a terminal connected to the EC2 instance and run:

```bash
~/.codex/venv/bin/python ~/.codex/cnh-token.py
```

On a headless instance, the script reports that no browser was found, publishes
a randomly assigned callback port, prints an `Auth URI`, and waits for the
sign-in callback. Leave this command running.

The easiest way to find the port is the script's published-port message. The
output will look similar to this, where `<PORT>` is different for each
authentication attempt:

```text
Found no browser in current environment. ... published port <PORT> to host network ...
Auth URI: https://login.microsoftonline.com/...&redirect_uri=http%3A%2F%2Flocalhost%3A<PORT>&...
```

Use the number shown after `published port` as the value of `PORT` in the SSH
command below. The `redirect_uri` in the current `Auth URI` should contain the
same number and provides a confirmation:

```text
redirect_uri=http%3A%2F%2Flocalhost%3A<PORT>
```

Use the complete `Auth URI` from the current run. Do not reuse a port, `state`,
or `code_challenge` from an earlier attempt.

#### 3. Forward the current callback port over SSH

Open a second terminal on your local computer. Fill in the port number shown in the current authentication attempt's published-port message. Then ssh forwards that same port to the EC2 instance. `<user>@<ec2-host>` is your host name for the ssh profile that you set up for your EC2 instance e.g. `ubuntu@bti-ec2`

```bash
ssh -N -o ExitOnForwardFailure=yes \
  -L "${PORT}:127.0.0.1:${PORT}" \
  <user>@<ec2-host>
```

Do not replace `PORT` with a port from a previous run. The `-L` option maps the local port to the same callback port on the EC2 instance, and `-N` keeps this terminal dedicated to forwarding. Leave the SSH command running.

If you use an SSH host alias, substitute that alias for `<user>@<ec2-host>`.

#### 4. Sign in from your local browser

1. Copy the entire `Auth URI` printed in the EC2 terminal.
2. Paste it into a browser on your local computer and sign in with your
   Microsoft credentials.
3. The browser redirects to `http://localhost:<PORT>/?code=...`. The SSH tunnel
   sends that callback to the authentication script on the EC2 instance.
4. Wait for the script to exchange the code, cache the token on the instance,
   and exit successfully.

If the browser cannot connect to `localhost:<PORT>`, verify that the SSH
tunnel is still running and that its port came from the current `Auth URI`. If
you restart `cnh-token.py`, it may select a new port; use the new URI and
create the tunnel again with that new port.

After the authentication script exits, the tunnel terminal can be closed.

#### 5. Run Codex CLI

Back on the EC2 instance, change to the project directory and start Codex:

```bash
cd /path/to/your/project
codex
```

The first time Codex runs in a directory, it asks whether you trust the
directory contents. Select **1. Yes, continue** for a directory you own.

Consider running Codex inside `tmux` or `screen` so it continues running after
an SSH disconnect:

```bash
tmux new -s codex
cd /path/to/your/project
codex
```

### Future authentication

`msal-extensions` caches the token on the EC2 instance. Future Codex launches
can reuse or refresh it without opening a browser or creating an SSH tunnel.
Repeat the authentication steps if the refresh token expires or is revoked, or
if the token cache is removed when the instance is rebuilt.

Persist `~/.codex` on storage that survives instance replacement if you want to
retain the configuration and token cache. Treat the cache as sensitive and do
not commit it to a repository.

### Known endpoint compatibility issue

!!! warning
    On the Children's National APIM endpoint, newer Codex CLI version 0.147 may fail with `gpt-5.6-*`
    models and report an error like:

    ```text
    Invalid 'input[0].tools[0].description': empty string ...
    ```

    This appears to be fixed in version 0.148.

If this occurs on every prompt, upgrade your codex to the latest version:

```bash
sudo npm install -g @openai/codex
codex --version
```

Restart Codex after changing the CLI version. If rolling back is not possible,
use `gpt-5.5-aiml` in the top-level `model` setting and in any profile that you
use in `~/.codex/config.toml`:

```toml
model = "gpt-5.5-aiml"
```

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `error: externally-managed-environment` | Packages are being installed into system Python. | Use the virtual environment; do not use `--break-system-packages`. |
| The script says no browser was found and waits | The EC2 instance is headless and is waiting for the callback. | Leave it running, read the published port, start the SSH tunnel, and complete sign-in. |
| The browser cannot reach `localhost:<PORT>` | The tunnel is not running or uses a stale/wrong port. | Use the port from the current published-port message, verify it against the `Auth URI`, and start the tunnel again. |
| Codex appears frozen on launch | The authentication command is waiting for the browser callback. | Complete the sign-in flow or inspect the authentication terminal for errors. |
| `tools[0].description: empty string` appears on every prompt | The CLI and `gpt-5.6-*` model are incompatible with this endpoint. | Install `@openai/codex@0.146` or use `gpt-5.5-aiml`. |
| Codex cannot find `msal` at authentication time | The auth command points to a different Python installation. | Set `command` to the full path `~/.codex/venv/bin/python`. |

Verify the authentication interpreter at any time:

```bash
~/.codex/venv/bin/python -c "import msal, msal_extensions; print('ok')"
```