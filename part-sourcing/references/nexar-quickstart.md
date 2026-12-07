# Octopart API quickstart

Octopart part data is available through the Nexar Supply API. You need a Nexar
account and access to an app with the **Supply** scope. An existing Altium 365
sign-in can create your Nexar account automatically.
[Nexar signup guide](https://support.nexar.com/support/solutions/articles/101000450648-introduction-to-the-nexar-api)

## Get Nexar credentials

1. Sign in to the Nexar Portal. If your team already uses Nexar, ask for an
   invitation to its organization. Otherwise, create an organization when
   prompted. [Nexar Portal](https://portal.nexar.com)
2. Under **Apps**, open the **Evaluation** app if available, or choose
   **Create App** and select **Supply**. Check the app's part allowance before
   testing. If it has no quota, check **Manage supply plan**.
   [Nexar application setup](https://support.nexar.com/support/solutions/articles/101000436377-creating-an-application)
3. Open your app's **Authorization** tab and find **Credentials**. Save the
   Client ID and Client Secret in your secret manager.
   [Where to find the credentials](https://support.nexar.com/support/solutions/articles/101000452099/)

## Run a lookup in Codex

Install the `part-sourcing` skill and make Python 3.10 or later available to
Codex. Supply `NEXAR_CLIENT_ID` and `NEXAR_CLIENT_SECRET` through the environment
that runs the helper. On Windows you can also use the Bitwarden-backed
launcher. Keep credential values out of chat and Git. The helper obtains its
own OAuth access token.
[Install the skill](../../README.md#install-in-codex) · [Set up credentials](credentials.md)

With those variables available, run this from the `hw-skills` repository root:

```sh
python part-sourcing/scripts/part_sourcing.py nexar --part STM32F091CBT6 --manufacturer STMicroelectronics --quantity 100 --country US --currency USD
```

Or ask Codex after installing the skill:

> Use the part-sourcing skill to check Nexar for stock and pricing on 100
> STMicroelectronics STM32F091CBT6 in the US, in USD.

Start with one exact manufacturer and part number. Nexar counts returned parts
against your quota, including repeated lookups. The helper prints JSON by
default. Keep any saved Nexar results, including copies in chats or logs, within
the 24-hour retention limit.
[Query limits and data retention](providers.md#nexar--octopart)

## Use your Nexar credentials in ChatGPT on the web

For a web chat integration, connect an MCP server that exposes a part lookup
tool and uses the Nexar credentials on the server. Custom MCP access depends
on your ChatGPT plan and workspace permissions. Account for chat and tool-log
retention before returning Nexar data through the connection.
[Connecting a custom MCP server in ChatGPT](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)
