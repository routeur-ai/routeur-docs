---
title: Install the routeur.ai Agent
description: Send a machine's AI API traffic through routeur.ai without changing each tool, on a single computer or across an organisation.
section: Get started
prev:
  href: /guides/rate-limits
  label: Limits and quotas
next:
  href: /guides/request-lifecycle
  label: Request lifecycle
---

The routeur.ai Agent runs on a computer and sends its AI API traffic through routeur.ai.
Tools keep working as they are, while routing, DLP, budgets and traces stay in the dashboard.
It is [open source](https://github.com/routeur-ai/routeur-agent) and runs on macOS and Linux.

To connect a single application, changing its base URL is simpler: see the [Quickstart](/guides/quickstart).

## Supported tools

The Agent handles OpenAI-compatible requests, covering some of the most used AI providers, such as OpenAI, Google Gemini, Mistral and DeepSeek.
Text requests to Anthropic are also supported.

AI coding tools such as Claude Code, Codex and Gemini CLI are not supported yet.

The `unsupported` setting controls how the Agent treats a request it cannot send through routeur.ai:

- `direct` sends the request to the provider unchanged, with the tool's own key. routeur.ai policies do not apply and no trace is recorded.
- `block` refuses the request and returns the reason in the error.

The Homebrew install uses `direct` by default.

## Install on a single machine

The install requires [Homebrew](https://brew.sh) and a routeur.ai API key, created under **Settings → API keys** in the dashboard.

### 1. Install the Agent

:::code
```shell
brew install routeur-ai/tap/routeur-agent
```
:::

If Homebrew reports an untrusted tap, run `brew trust --formula routeur-ai/tap/routeur-agent` and repeat the install.

### 2. Add the API key

Open the config file and replace `sk-r-REPLACE-ME` with the API key:

:::code
```shell
nano "$(brew --prefix)/etc/routeur-agent/config.json"
```
:::

### 3. Start the Agent

Check the key, then start the Agent. The service also starts at login.

:::code
```shell
routeur-agent check
brew services start routeur-agent
```
:::

### 4. Point your tools at it

Add this line to `~/.zshrc` or `~/.bashrc`, then open a new terminal:

:::code
```shell
eval "$(routeur-agent env)"
```
:::

This sets `OPENAI_BASE_URL` and `ANTHROPIC_BASE_URL`, which many tools and SDKs read.
For a tool with its own base URL setting, use the address for its provider:

:::code label="base URLs"
```text
OpenAI        http://127.0.0.1:4180/openai/v1
Anthropic     http://127.0.0.1:4180/anthropic
Google Gemini http://127.0.0.1:4180/gemini/v1beta/openai
xAI           http://127.0.0.1:4180/xai/v1
Mistral       http://127.0.0.1:4180/mistral/v1
DeepSeek      http://127.0.0.1:4180/deepseek/v1
Groq          http://127.0.0.1:4180/groq/openai/v1
OpenRouter    http://127.0.0.1:4180/openrouter/api/v1
Together AI   http://127.0.0.1:4180/together/v1
Cohere        http://127.0.0.1:4180/cohere/compatibility/v1
```
:::

## Verify the installation

Send a request through the Agent. The Agent adds the routeur.ai API key, so the command does not include one.

:::code label="test request"
```shell
curl "$OPENAI_BASE_URL/chat/completions" \
  -H "Content-Type: application/json" \
  -d '{"model": "auto", "messages": [{"role": "user", "content": "Say hello."}]}'
```
:::

Then run `routeur-agent status`. The `governed` count goes up by one for each request sent through routeur.ai:

:::code label="part of the status output"
```json
{
  "requests": { "blocked": 0, "direct": 0, "governed": 1 },
  "unsupported": "direct"
}
```
:::

The request also appears in the dashboard, with the machine name in the user agent, for example `routeur-agent/0.1.0 (my-macbook)`.

## Intercept tools with a fixed provider address

Some tools ignore base URL settings.
For these, the Agent can act as the HTTPS proxy for the machine.
Interception creates a certificate authority on the device that can only sign for supported AI providers. All other traffic passes through without being decrypted.

### 1. Turn on interception

Replace the line in the shell profile with:

:::code
```shell
eval "$(routeur-agent env -intercept)"
```
:::

### 2. Restart the Agent

Open a new terminal, then restart the Agent:

:::code
```shell
brew services restart routeur-agent
```
:::

Interception applies to command-line tools that honour `HTTPS_PROXY`.
The built-in `fetch` in Node.js does so from versions 22.21 and 24.0.

:::callout amber
**Command-line HTTPS depends on the Agent.**
With interception enabled, tools that use the proxy cannot connect while the Agent is stopped.
:::

## Install across an organisation

The organisation install runs the Agent as a dedicated system user, which prevents other users from reading the API key.
It cannot be combined with the Homebrew install, as both use port 4180.

### 1. Create the API keys

Create a separate API key for each person or team, so that usage can be attributed.

### 2. Write the config

Create a `config.json` for each API key. Setting `unsupported` to `direct` keeps unsupported tools working during the rollout:

:::code
```json
{
  "api_key": "sk-r-your_routeur_api_key",
  "policy": { "unsupported": "direct" }
}
```
:::

### 3. Download the binary

Download the binary for each platform from the [latest release](https://github.com/routeur-ai/routeur-agent/releases/latest), and verify it against `SHA256SUMS`. For example, on an Apple silicon Mac:

:::code
```shell
base=https://github.com/routeur-ai/routeur-agent/releases/latest/download
curl -fLO "$base/routeur-agent-darwin-arm64" -fLO "$base/SHA256SUMS"
shasum -a 256 --ignore-missing -c SHA256SUMS
```
:::

### 4. Download the installer

Download the source archive from the same release. The installer is in the `deploy/` folder.

### 5. Install on each machine

Distribute the binary, the `deploy/` folder and the config through device management, then run:

:::code
```shell
sudo deploy/install.sh ./routeur-agent-darwin-arm64 ./config.json
```
:::

Append `--intercept` to include tools with a fixed provider address.

### 6. Verify a machine

Open a new terminal on one of the machines and run:

:::code
```shell
sudo routeur-agent check
routeur-agent status
```
:::

### 7. Review and enforce

Entries marked `route=direct` in the Agent log show requests that did not go through routeur.ai. To refuse these requests, set `unsupported` to `block`.

A Windows binary is available, without an installer.

### Update the policy remotely

Set `policy_url` in the config to an HTTPS address that serves a policy file.
Each Agent checks the file every five minutes and keeps the last valid copy.

:::code label="policy file"
```json
{
  "hosts": ["api.openai.com", "api.anthropic.com"],
  "unsupported": "block"
}
```
:::

Omit `hosts` to include every supported provider. An empty list disables the Agent.
The policy file cannot change the gateway address or the API key. It can disable the Agent, so write access should be restricted.

## Limitations

- **Environment variables can be unset.** To enforce the policy, block the provider hosts at the firewall as well.
- **Any program on the machine can send requests through the Agent**, which use the configured API key. Requests from web pages are refused.
- **Requests fail when routeur.ai cannot be reached.** The Agent does not fall back to the provider, even with `direct`.
- **Desktop apps do not read shell settings.** Apps opened from the Dock or a launcher require the system proxy to be set to `http://127.0.0.1:4180/proxy.pac`, and the device certificate authority to be trusted.

## Uninstall

Tools fail when they point at an Agent that is not running. Remove the `eval` line from the shell profile and open a new terminal before uninstalling.

For a Homebrew install, run:

:::code
```shell
brew services stop routeur-agent
brew uninstall routeur-agent
rm -r "$(brew --prefix)/etc/routeur-agent" "$(brew --prefix)/var/routeur-agent"
```
:::

For an organisation install, run `sudo deploy/uninstall.sh`.
If the certificate authority was trusted through device management, the certificate should also be removed from the trust store there.
