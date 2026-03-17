# cap

**The official CLI for the Capacity Labs AI ecosystem.**
```bash
npm install -g @capacitylabs/cap
# or
pip install capacitylabs
```

---

## What it does

`cap` gives you direct command-line access to the full Capacity Labs
model family - Apex, Hollow (offline), domain experts, and all tools - with streaming output, session memory, and full API parity.

## Quick start
```bash
# Authenticate
cap auth login

# Ask anything
cap ask "explain transformer attention in plain english"

# Use a domain expert
cap ask --model apex-legal "summarise this contract" < contract.pdf

# Offline mode (uses Hollow automatically when no internet)
cap ask "draft a project brief for a data pipeline"

# Pipe input
cat report.txt | cap ask "what are the key risks here"
```

## Installation

| Method | Command |
|--------|---------|
| npm | `npm install -g @capacitylabs/cap` |
| pip | `pip install capacitylabs` |
| Homebrew | `brew install capacity-labs/tap/cap` |
| Direct binary | [Releases page](https://github.com/capacity-labs/cap/releases) |

## Commands

| Command | Description |
|---------|-------------|
| `cap ask` | Send a prompt, get a response |
| `cap auth` | Manage authentication |
| `cap config` | View and set configuration |
| `cap models` | List available models |
| `cap memory` | Inspect and manage Atlas memory |
| `cap version` | Show version info |

## Configuration
```bash
# Set default model
cap config set model apex

# Set API endpoint (for Bastion self-hosted)
cap config set endpoint https://your-bastion-host/api

# View all config
cap config list
```

Full documentation at [docs.capacitylabs.co/cap](https://docs.capacitylabs.co/cap)

## Contributing

Issues and PRs welcome.
See [CONTRIBUTING.md](https://github.com/capacity-labs/.github/blob/main/CONTRIBUTING.md)

## License

Apache 2.0 — see [LICENSE](./LICENSE)

---

*[Capacity Labs Inc.](https://capacitylabs.co) · [docs](https://docs.capacitylabs.co) · [API](https://capacitylabs.co/api)*
