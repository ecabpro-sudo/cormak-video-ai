# Cormak Video AI for Kimi

Cormak Video AI is a Kimi Code CLI plugin for creating MP4 product videos, promotional clips and ad creatives from a text brief or photo. Cormak runs the generation in Video Studio and returns a private result link.

[Русский](docs/ru.md) · [Cormak](https://cormak.app/) · [Video Studio](https://app.cormak.app/video) · [Cormak MCP docs](https://mcp.cormak.app/mcp/video/docs)

## Install in Kimi Code

Open [Kimi Code CLI](https://moonshotai.github.io/kimi-code/en/guides/getting-started.html) and run:

```text
/plugins install https://github.com/ecabpro-sudo/cormak-video-ai/tree/main/kimi
/new
/mcp
```

Use `/mcp-config login plugin-cormak-video-ai:cormak-video` when the server asks for OAuth. Finish browser sign-in, choose the Cormak scopes and set credit caps if you intend to generate video. Keep caps at zero for read-only checks. Kimi handles your model connection independently.

| Command | Example |
| --- | --- |
| `/cormak-video-ai:models` | Discover available video models. |
| `/cormak-video-ai:quote 8 seconds, vertical, image-to-video` | Quote the requested shape. |
| `/cormak-video-ai:generate Animate my backpack photo for a store ad` | Prepare a generation and ask for approval. |
| `/cormak-video-ai:status <generation-id>` | Retrieve status and private MP4 links. |
| `/cormak-video-ai:credits` | Check AI credits and connection limits. |

## FAQ

**Can Kimi Code generate a video from a product photo?** With this plugin, you can upload a photo through a private Cormak browser page and use it as the opening frame of a Cormak video.

**How do I create an AI marketing video in Kimi Code?** Describe the product, motion, framing, duration and desired format. Approve the Cormak credit quote and keep the returned generation ID. Fetch the MP4 when the status is complete.

**Which video capabilities are available?** Text-to-video, image-to-video, image animation, model recommendations, and advanced reference and variation controls when supported. Inspect the current catalog for available models. Motion transfer, face replacement and video editing are outside this connector.

**Is this in Kimi's marketplace?** Install the Cormak plugin with Kimi Code's custom GitHub installation. Kimi marketplace review is a separate process.

[Security](SECURITY.md) · [MIT license](LICENSE)
