# What is OpenCode

OpenCode is a CLI assistant: a coding agent that can read a repository, propose changes, run commands/tests, and help complete software engineering tasks. It’s basically an automated teammate, a copilot, in the terminal which can also call tools, apply rules and get skills.

OpenCode is [open source under MIT license](https://github.com/anomalyco/opencode). It provides free of charges LLM (Large Language Model) and is able to plug to plenty of LLM providers.

You can get more details on their [official web site](https://opencode.ai/).

# How to configure OpenCode (CLI)

## Install

First, install the software, using [the command you want](https://opencode.ai/docs).

## Define configuration file

Then, define a configuration file, e.g. `~/.config/opencode/opencode.json` with the content below.

> [!TIP]
> Note here we refer to three Orange tools: **LLMProxy** accessible from outside the company,**OpenRama** only from internal network, and **GitHub Copilot** with the enterprise edition.
> If you are not an Orange employee or subcontractor, prefer apply another provider.
> GitHub Copilot is usable even if not from an Enterprise edition.

> [!CAUTION]
> Always refer to the providers and LLM policies
> and be compliant with your company policies.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "share": "disabled",  
  "provider": {
    "openrama": {
        "npm": "@ai-sdk/openai-compatible",
        "name": "OpenRama",
        "options": {
            "baseURL": "{env:OPENRAMA_API_URL}",
            "apiKey": "{env:OPENRAMA_API_KEY}",
            "timeout": 600000,
            "defaultHeaders": { "x-litellm-modify-params": "true" }
        },
        "models": {
            "devstral-small-2-24b-instruct": { "name": "Mistral AI - Devstral Small 2 Instruct" },
            "gemma-3-12b-instruct": { "name": "Google - Gemma 3" },
            "minimax-m2.5": { "name": "MiniMax - MiniMax M2.5" },
            "qwen3.5-122b": { "name": "Alibaba - Qwen 3.5 122B" },
            "qwen2.5-coder-7b-instruct": { "name": "Alibaba - Qwen 2.5 Coder Instruct" }
        }
    },
    "llm-proxy": {
      "name": "LLMProxy",
      "npm": "@ai-sdk/openai-compatible",
      "models": {
        "openai/gpt-5.3-codex": {
          "name": "OpenAI - GPT 5.3 Codex"
        },
        "openai/gpt-5-nano": {
          "name": "OpenAI - GPT 5 Nano"
        },        
        "vertex_ai/claude-opus-4-7": {
          "name": "Anthropic - Claude Opus 4.7"
        },
        "vertex_ai/claude-sonnet-5": {
          "name": "Anthropic - Claude Sonnet 5"
        },
        "vertex_ai/claude-haiku-4-5": {
          "name": "Anthropic - Claude Haiku 4.5"
        },
        "openai/dall-e-3": {
          "name": "OpenAI - Dall-E 3"
        },
        "vertex_ai/codestral-2": {
          "name": "Mistral - Codestral 2"
        },
        "vertex_ai/gemini-2.5-flash-lite": {
          "name": "Google - Gemini 2.5 Flash Lite"
        }
      },
      "options": {
        "baseURL": "{env:LLMPROXY_API_URL}"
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
- First, there are two endpoints to reach which are a public endpoints for a facade / proxy named. **LLMProxy** based on [liteLLM](https://www.litellm.ai/) and OpenRama based on [vLLM](https://vllm.ai/)
- LLM accessible for OpenCode are listed in this file
- It defines also a configuration for the Figma MCP server (optional)
- Nothing about GitHub Copilot defined here, the available LLM are managed through the Enterprise solution

> [!CAUTION]
> As developers OpenRama is prefered for sovereign LLM and touchy topics,
> otherwise use GitHub Copilot with the accounts provided by the company (i.e. with Europe hosting of data).

> [!TIP]
> You should keep the elements you need, maybe only one proxy and not Figma settings

> [!NOTE]
> For LLMProxy you can create a key only if you are admin of the associated teams, which also defines which LLM can be used

> [!NOTE]
> By default OpenCode will use the first configuration, but you can switch

## Define the API key

In order to use LLMProxy or OpenRama, you will need to define API Keys.

For LLMProxy, you must join a team. Find the one you need through the Dinootoo landing page.

For OpenRama and GitHub Copilot, you can ask for a key in the "tech console".

## Plug to LLMProxy / OpenRama

Then run in your project OpenCode:

```bash
opencode
```

In the interface, write `/connect`. When the providers are listed, look for `LLMProxy` and enter the API key you previously got. Same thing for OpenRama.

Otherwise you can define the configuration file you need, e.g. edit `~/.local/share/opencode/auth.json` and add as many configurations as needed:
```shell
{
  "llm-proxy": {
    "type": "api",
    "key": "sk-..."
   },
  "github-copilot": {
    "type": "oauth",
    "access": "gho_...",
    "refresh": "gho_...",
    "expires": 0,
    "enterpriseUrl": "orange.ghe.com"
  },
  "openrama": {
    "type": "api",
    "key": "sk-..."
  }
}
```
where `key` are your API key. Use suitable names to make the link between authentication and configuration.

> [!NOTE]
> This file can be defined by OpenCode using the `/connect` command.

## Environment variables

In your shell profile, like `~/.zshrc`, you can add your environment variables like:
```shell
# OpenRama
export OPENRAMA_API_URL="..."
export OPENRAMA_API_KEY="..."

# LLMProxy
export LLMPROXY_API_URL="..."
```

Then run `source ~/.zshrc`.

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

<img height="700" alt="OpenCode" src="https://github.com/user-attachments/assets/afbc06a0-bd82-4b8c-bc4d-e26f98419027" />

If you run a new task in *plan* mode, you will be able to see the LLM in use, the proxy and other details.

<img alt="OpenCode-prompt" src="https://github.com/user-attachments/assets/d078e860-e7a7-4c88-9e65-cee4a8373b75" />


