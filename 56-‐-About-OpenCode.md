# What is OpenCode

OpenCode is a CLI assistant: a coding copilot that can read a repoistory, propose changes, run commands/tests, and help complete software engineering tasks. It’s basically an automated teammate in the terminal.

OpenCode is [open source under MIT license](https://github.com/anomalyco/opencode). It provides free of charges LLM (Large Language Model) and is able to plug to plenty of LLM providers.

You can get more details on their [official web site](https://opencode.ai/).

# How to configure OpenCode (CLI)

## Install

First, install the software, using [the command you want](https://opencode.ai/docs).

## Define configuration file

Then, define a configuration file, e.g. `~/.config/opencode/opencode.json` with the following content:
```json
{
  "$schema": "https://opencode.ai/config.json",
  "share": "disabled",
  "provider": {
    "llm-proxy": {
      "name": "LLMProxy",
      "npm": "@ai-sdk/openai-compatible",
      "models": {
        "openai/gpt-5.2-codex": {
          "name": "GPT-5.2 Codex"
        }
      },
      "options": {
        "baseURL": "https://api.llmproxy-code.ai.orange"
      }
    }
  },
  "disabled_providers": [],
  "mcp": {
    "figma": {
      "type": "local",
      "command": [
        "npx",
        "-y",
        "figma-developer-mcp",
        "--stdio"
      ],
      "enabled": true,
      "timeout": 15000
    }
  }
}
```

You may notice several things:
- First, the endpoint to reach is a public endpoint for a facade / proxy named ***LLMProxy**
- Then it is based on the SDK of OpenAI
- And provides here only one LLM, i.e. *GPT-5.2 Codex*
- It defines also a configuration for the Figma MCP server (optional)

**LLMProxy** is a service based on the [LiteLLM](https://www.litellm.ai/) solution.

> [!CAUTION]
> Note this endpoint for LLMProxy is our Orange users and requires a specific API key

## Define the API key

In order to use LLMProxy, you will need to define an API Key.
To get it, go to the "Orange tech console", and ask for a "LLM Proxy4Code" license (need managerial validation)
When validated, create your token.

## Plug to LLMProxy

Then run in your project OpenCode:

```bash
opencode
```

In the interface, write `/connect`. When the providers are listed, look for `LLMProxy` and enter the API key you previously got.

Otherwise you can define the configuration file you need, e.g. edit `~/.local/share/opencode/auth.json` and add:
```shell
{
  "llm-proxy": {
    "type": "api",
    "key": ""
  }
}
```
where `key` is your API key.

## Plug to Figma (optional)

In your Figma profile (use web browser), create a new personal token (with only read permissions).

Then, in your bash file (e.g. here `~/.zshrc`), add a new line defining the API key in environment variable:

```bash
export FIGMA_API_KEY=""
```

Then source your file, like:
```
source ~/.zshrc
```

Download the Figma desktop app, and connect to it with your account.

Enable the MCP server feature, e.g. from one of your projects.

Then exit OpenCode, and open it again:

```shell
opencode
```

# Result

Here is what you should have with OpenCode 1.3.13 on a directory *ouds-ios* on Git branch *develop* with a *GPT-5.2 Codex* LLM used provided by *LLMProxy*. In you connected Figma, 1 MCP status should appear.

<img width="794" height="642" alt="OpenCode" src="https://github.com/user-attachments/assets/afbc06a0-bd82-4b8c-bc4d-e26f98419027" />

