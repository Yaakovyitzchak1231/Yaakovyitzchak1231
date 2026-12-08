# Yaakov Trout

I build personal AI agents and the tools around them, mostly on [Hermes Agent](https://github.com/NousResearch/hermes-agent). My agent runs my inbox, my phone line, my reminders and my side projects every day, so most of what I build comes from using it for real.

## Usage, last 30 days (Nov 9 to Dec 8, 2026)

Measured with `hermes insights` on my own agent:

| | |
|---|---|
| Total tokens processed | **5.03 billion** (about 4.6B of them cache reads) |
| Fresh input + output tokens | **426 million** (395M in, 31M out) |
| Agent sessions | 2,463 |
| Tool calls | 16,453 |
| Messages I sent it myself | 4,076 |
| Models used | 20+, from frontier to free open-weight |

## Open source

- [agent-room-oss](https://github.com/Yaakovyitzchak1231/agent-room-oss): a private, mobile-first group chat for one person and AI agents from any provider. One Node process and one SQLite file.
- [cheapcart-oss](https://github.com/Yaakovyitzchak1231/cheapcart-oss): turns a grocery list into the cheapest store, comparing per-unit prices across local stores, Walmart, Costco and Amazon, with an AI match judge. Live at [cheapcart.vercel.app](https://cheapcart.vercel.app).
- [pixel-measure-oss](https://github.com/Yaakovyitzchak1231/pixel-measure-oss): an ARCore tape measure for Android, all on-device.
- [awwwards-mcp](https://github.com/Yaakovyitzchak1231/awwwards-mcp): an MCP server that feeds live design specs to AI app builders.

## Private projects (overviews)

- [jev-inbox](https://github.com/Yaakovyitzchak1231/jev-inbox-about): AI triage for every app ping, plus commitments that close themselves on proof. About 87k lines and 216 test files.
- [hermes-steward](https://github.com/Yaakovyitzchak1231/hermes-steward-about): gives an agent a working model of its owner and strict rules for closing commitments.
- [Chaverim SAR](https://github.com/Yaakovyitzchak1231/chaverim-sar-about): search-and-rescue coordination for a volunteer team: live map, street task board, WhatsApp bridge.

## Upstream contributions

- [NousResearch/hermes-agent #160557](https://github.com/NousResearch/hermes-agent/pull/160557): A2A compatibility fix
- [hermes-bot-hq #16](https://github.com/RohanRJ389/hermes-bot-hq/pull/16) (merged): hands prompts to an open Bot Chat instead of starting a second process
- [telnyx-hermes-voice-call #3](https://github.com/team-telnyx/telnyx-hermes-voice-call/pull/3): plugin loading, fail-closed webhook signatures, media-stream DTMF
- [ai-slop-detector #2](https://github.com/FeedHive/ai-slop-detector/pull/2): a new category for hard-to-read syntax
