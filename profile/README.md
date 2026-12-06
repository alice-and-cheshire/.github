<p align="center"><img src="logo.svg" width="160" alt="Alice &amp; Cheshire: a grin and a glowing ring"></p>

# Alice & Cheshire

Open software for **Yandex Station** smart speakers: replacement firmware that runs on the
speaker, and a self-hosted hub that listens, thinks and answers instead of the cloud.

- **On the speaker** — wake word, echo cancellation, the LED ring and the clock are driven by our
  own processes; no Yandex daemon runs.
- **On your server** — speech recognition and synthesis you host yourself, a voice agent on
  Claude or any OpenAI-compatible model, Home Assistant integration and a web UI.
- **Extensible over MCP** — weather, rates, transport or your own tools are separate
  [Model Context Protocol](https://modelcontextprotocol.io) servers the agent connects to.

## Projects

| Repository | What it is |
|---|---|
| [cheshire](https://github.com/alice-and-cheshire/cheshire) | The firmware for the Station Midi and Mini (1st gen) and the Go hub: agent, providers, MCP, Home Assistant, web UI, Docker Compose |
| [mcp-berlin-transport](https://github.com/alice-and-cheshire/mcp-berlin-transport) | MCP server for Berlin public transport (BVG/VBB) |
| [mcp-berlin-events](https://github.com/alice-and-cheshire/mcp-berlin-events) | MCP server for what is on in Berlin |
| [mcp-anekdot](https://github.com/alice-and-cheshire/mcp-anekdot) | MCP server that tells Russian jokes on a topic |

The speaker talks Russian; code and documentation are in English. Cheshire runs on a speaker
you already have root access to — getting it is out of scope, see
[device access](https://github.com/alice-and-cheshire/cheshire/blob/main/docs/device-access.md).

---

Not affiliated with or endorsed by Yandex. "Yandex", "Yandex Station" and "Alice" are trademarks
of their owners. Everything here is MIT-licensed.
