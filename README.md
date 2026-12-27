# Cormak Video AI for Gemini CLI

**Cormak Video AI is an AI video generation extension for Gemini CLI.** Turn a product photo or written brief into an MP4 for an online store, social ad or small-business promotion. Cormak quotes the job, runs it asynchronously and saves the result to your Video Studio account.

[Русский](docs/ru.md) · [Kimi Code edition](kimi/) · [Cormak](https://cormak.app/) · [Video Studio](https://app.cormak.app/video) · [MCP documentation](https://mcp.cormak.app/mcp/video/docs)

## Install and connect

Use a current [Gemini CLI](https://geminicli.com/docs/get-started/installation/) with supported [Gemini authentication](https://geminicli.com/docs/get-started/authentication/). Google discontinued requests for personal Google account sign-in in Gemini CLI in June 2026. API-key authentication and supported enterprise sign-in are available. [Google announcement](https://github.com/google-gemini/gemini-cli/discussions/28017)

```bash
gemini extensions install https://github.com/ecabpro-sudo/cormak-video-ai
gemini
```

In Gemini CLI, run `/mcp auth cormak-video` if sign-in has not started. Log in to Cormak and grant account and Video Studio access. Set a per-request and daily credit limit if you intend to run generation. For a first read-only check, leave spending caps at zero and then run `/cormak-video-ai:models`. Cormak uses browser OAuth. Keep any API key for Gemini itself in the environment as described in Google's authentication guide.

## Commands and examples

| Command | Example |
| --- | --- |
| `/cormak-video-ai:models` | Show current models and supported settings. |
| `/cormak-video-ai:quote` | `8 seconds, vertical, from a product photo, no audio` |
| `/cormak-video-ai:generate` | `Make a vertical product ad for a ceramic cup in natural morning light` |
| `/cormak-video-ai:status` | Supply the Cormak generation ID to retrieve progress and available MP4s. |
| `/cormak-video-ai:credits` | Check AI-credit balance and connection limits. |

For a product photo, ask Cormak to prepare a private browser upload page. Upload the selected photo there, then confirm the upload in Gemini CLI. Ask for the maximum price before generation. Keep the generation ID to return later or refresh an expired MP4 link.

## FAQ

**What is Cormak Video AI?** It connects Gemini CLI to Cormak Video Studio for AI video generation, pricing and result retrieval.

**How do I generate AI videos using Gemini CLI?** Install the extension, connect your Cormak account, describe your video, and approve the quoted maximum. Cormak returns a generation ID for status and MP4 retrieval.

**Can I create product advertising videos with AI?** Yes. Describe the product, shot, aspect ratio and duration for a product demo, social ad or promotional clip. Review the generated creative before using it in a campaign.

**Can I turn product photos into videos?** Yes. Upload a product photo through Cormak's private upload page and use it as the opening frame for image-to-video.

**What AI video generation features does Cormak support here?** Text-to-video, image-to-video, image animation, live model recommendations and private MP4 delivery. Advanced access can enable model selection, extra references and up to four variants when available. Video-to-video editing, motion transfer from an existing clip and face replacement are outside this connector.

## Troubleshooting and support

If a start response is delayed, keep the same request ID and exact arguments. Check generation history before any retry. On a spending or quote error, check the currency, available credits and connection caps in [Cormak MCP settings](https://app.cormak.app/mcp). A quote is free and available model options can change. Generation consumes Cormak credits as reported by the live quote. [Security](SECURITY.md) · [MIT license](LICENSE)
