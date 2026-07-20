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
        "baseURL": "https://llmproxy.ai.orange"
      }
    },
    "llm-proxy-4-code": {
      "name": "LLMProxy4Code",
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
- First, there are two endpoints to reach which are a public endpoints for a facade / proxy named **LLMProxy** and **LLMProxy4Code**
- Then they are based on SDK of OpenAI and VertexAI
- And provide here several LLM, here *GPT-5.2 Codex* and *Claude Sonnet 4.5*
- It defines also a configuration for the Figma MCP server (optional)

**LLMProxy** and **LLMProxy4Code** are services based on the [LiteLLM](https://www.litellm.ai/) solution.

> [!CAUTION]
> Note the endpoints for LLMProxy and LLMProxy4Code is for Orange users and requires specific API keys

> [!TIP]
> You should keep the elements you need, maybe only one proxy and not Figma settings

> [!NOTE]
> For LLMProxy you can create a key only if you are admin of the associated teams, which also defines which LLM can be used

> [!NOTE]
> By default OpenCode will use the first configuration, but you can switch

## Define the API key

In order to use LLMProxy or LLMProxy4Code, you will need to define API Keys.

For LLMProxy4Code, to get the key, go to the "Orange tech console", and ask for a "LLM Proxy4Code" license (need managerial validation)
When validated, create your token.

For LLMProxy, you must join a team. Find the one you need through the Dinootoo landing page.

## Plug to LLMProxy / LLMProxy4Code

Then run in your project OpenCode:

```bash
opencode
```

In the interface, write `/connect`. When the providers are listed, look for `LLMProxy` and enter the API key you previously got.

Otherwise you can define the configuration file you need, e.g. edit `~/.local/share/opencode/auth.json` and add as many configurations as needed:
```shell
{
  "llm-proxy-4-code": {
    "type": "api",
    "key": "sk-..."
  },
  "llm-proxy": {
    "type": "api",
    "key": "sk-..."
  }
}
```
where `key` are your API key. Use suitable names to make the link between authentication and configuration.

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


