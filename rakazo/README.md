# Onda for Rakazo

Ask your bot which posts passed your virality threshold among the Instagram,
YouTube and TikTok accounts you track in [Onda](https://getonda.ru). Onda calls
these posts Hits. Each Hit links back to the original publication.

## Connect

Sign in with your Onda account. You don't need an active paid plan to connect,
check your plan or read your projects. After a plan expires, you can still
read Hits up to its expiration date.

This package connects one hosted MCP server at `https://api.getonda.ru/mcp`.
It does not install the API-key skills from the repository root.

1. In Rakazo, open **Integrations → + → From GitHub**. Paste the folder URL:
   `https://github.com/getondaru/onda/tree/main/rakazo`
2. Choose **Preview**. Expect one server named `onda`, no skills and no skipped
   components. Choose **Connect**.
3. Choose **Sign in** on the server. Enter your email and six-digit code on
   Onda's sign-in page, then review the OAuth permissions below.
   Never paste a code, API key or token into the bot chat.
4. Select a bot and choose **Use in this bot** for Onda.

## Permissions and costs

- `onda.read` lets the bot check your plan and read projects, tracked accounts,
  available Hits and completed transcripts. These reads use no units or minutes.
- `onda.manage` lets the bot add a creator to your tracked accounts with
  `add_target`, optionally in an existing project. Each new creator takes
  one tracking slot on your plan but costs no collection units.
- `onda.spend` lets the bot run Instagram and YouTube collections
  (`run_instagram`, `run_youtube`) using plan units and start Instagram
  transcriptions (`start_instagram_transcript`) using transcription minutes.

Adding creators, running collections and starting transcriptions require an
active paid plan. Ask the bot to get your confirmation before each action.

## Try it without spending plan units

> Check my Onda plan with `get_usage` and show my projects with `list_projects`.
> Don't start a collection or transcription.

Compare the plan and projects with your Onda account. If you already have Hits,
try this next:

> Use `list_hits` to show my five most recent Hits. Include the creator, views,
> views per follower and original link when available. If there are no Hits,
> say so without starting a new collection.

[Privacy](https://getonda.ru/privacy) · [License](../LICENSE)
