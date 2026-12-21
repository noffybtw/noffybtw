# Yaroslav Kostyk

AI Engineer · LLM agents & automation. I build LLM agents and automations and test them like software, with written cases and graders.

Based in Czechia, open to remote roles.

## In daily use

Counts as of 2026-12-20.

- 15 AI agents I built run every day on my own server, in Telegram, each with its own role
- Chrome extension [Subtitle Translator](https://chromewebstore.google.com/detail/subtitle-translator-trans/floomboamhlmkalghefpabefhciknllf) in the Chrome Web Store: 2,000+ installs, 4.8 rating
- Documents agent at a recruitment agency, part-time since September 2026: 100+ documents from templates, 2-3 minutes each instead of about an hour by hand

## How I test agents

- Cases and graders: [agent-eval-harness](https://github.com/noffybtw/agent-eval-harness) runs YAML cases against an agent, grades with rules and an LLM judge, and fails CI when quality drops or a case goes missing. Live results for two prompt versions are in its [docs/RESULTS.md](https://github.com/noffybtw/agent-eval-harness/blob/main/docs/RESULTS.md).
- Prompts in pull requests: [prompt-regression-action](https://github.com/noffybtw/prompt-regression-action) checks recorded model answers against rules and fails the pull request when the prompt changed and the answers were not recorded again. A good and a bad prompt are run through it in the [results](https://github.com/noffybtw/prompt-regression-action/blob/main/docs/RESULTS.md).
- Numbers with a source: each measured number in my repo READMEs points to a row of `docs/RESULTS.md` with the command, the date and the raw file, for example [llm-cost-meter](https://github.com/noffybtw/llm-cost-meter/blob/main/docs/RESULTS.md). Each README also has a "Failure modes and limits" section that says what ran live and what ran only against fakes.
- Tests that break on purpose: in [lying-tests-mutation-check](https://github.com/noffybtw/lying-tests-mutation-check) two tests stay green on code with a bug. The rewritten tests fail on each bug.

## Projects

The badge is the repo's GitHub Actions run.

### Product

| Repo | What it is | CI |
|---|---|---|
| [subtitle-translator-extension](https://github.com/noffybtw/subtitle-translator-extension) | Chrome extension: hover a word in video subtitles and see its translation, on Chrome's on-device translator. 2,000+ installs, 4.8 rating | [![ci](https://github.com/noffybtw/subtitle-translator-extension/actions/workflows/ci.yml/badge.svg)](https://github.com/noffybtw/subtitle-translator-extension/actions/workflows/ci.yml) |
| [clientelo-etf](https://github.com/noffybtw/clientelo-etf) | Czech landing page for retail investors: US ETFs next to their UCITS twins, a fee calculator, an email form. Plain JavaScript | |

### Agents and evaluation

| Repo | What it is | CI |
|---|---|---|
| [agent-eval-harness](https://github.com/noffybtw/agent-eval-harness) | YAML cases, rule and judge graders, one HTML report, a CI gate | [![ci](https://github.com/noffybtw/agent-eval-harness/actions/workflows/ci.yml/badge.svg)](https://github.com/noffybtw/agent-eval-harness/actions/workflows/ci.yml) |
| [prompt-regression-action](https://github.com/noffybtw/prompt-regression-action) | GitHub Action that fails a pull request when a prompt change breaks a case | [![ci](https://github.com/noffybtw/prompt-regression-action/actions/workflows/ci.yml/badge.svg)](https://github.com/noffybtw/prompt-regression-action/actions/workflows/ci.yml) |
| [docs-agent-demo](https://github.com/noffybtw/docs-agent-demo) | A Telegram chat request becomes a checked contract (DOCX and PDF) and a mock e-signature. | [![ci](https://github.com/noffybtw/docs-agent-demo/actions/workflows/ci.yml/badge.svg)](https://github.com/noffybtw/docs-agent-demo/actions/workflows/ci.yml) |
| [rag-over-company-docs](https://github.com/noffybtw/rag-over-company-docs) | Answers from company PDFs with citations. Hybrid keyword and embedding search; retrieval and answers are measured separately | [![ci](https://github.com/noffybtw/rag-over-company-docs/actions/workflows/ci.yml/badge.svg)](https://github.com/noffybtw/rag-over-company-docs/actions/workflows/ci.yml) |
| [mcp-server-toolkit](https://github.com/noffybtw/mcp-server-toolkit) | MCP tool servers in Python: validated input, bounded retry, confirm before delete, bad-sample tests | [![ci](https://github.com/noffybtw/mcp-server-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/noffybtw/mcp-server-toolkit/actions/workflows/ci.yml) |
| [telegram-human-handoff](https://github.com/noffybtw/telegram-human-handoff) | FAQ bot that answers only from its FAQ and hands the chat to a human operator by rule. Live run on a fixed set of test messages | [![ci](https://github.com/noffybtw/telegram-human-handoff/actions/workflows/ci.yml/badge.svg)](https://github.com/noffybtw/telegram-human-handoff/actions/workflows/ci.yml) |
| [ad-traffic-quality-scoring](https://github.com/noffybtw/ad-traffic-quality-scoring) | Scores ad clicks with reason codes and gives each source a verdict by code. Measured on a synthetic test split | [![ci](https://github.com/noffybtw/ad-traffic-quality-scoring/actions/workflows/ci.yml/badge.svg)](https://github.com/noffybtw/ad-traffic-quality-scoring/actions/workflows/ci.yml) |
| [openclaw-guardrail-plugins](https://github.com/noffybtw/openclaw-guardrail-plugins) | Three outbound checks for agent replies: reply length, dead or unsafe links, leaked control tokens | [![ci](https://github.com/noffybtw/openclaw-guardrail-plugins/actions/workflows/ci.yml/badge.svg)](https://github.com/noffybtw/openclaw-guardrail-plugins/actions/workflows/ci.yml) |
| [table-booking-agent](https://github.com/noffybtw/table-booking-agent) | Telegram agent that books a restaurant table by writing to the manager. It asks its owner before it accepts another time | |

### Automation

| Repo | What it is | CI |
|---|---|---|
| [n8n-plus-python-agent](https://github.com/noffybtw/n8n-plus-python-agent) | An n8n workflow sends each new lead to a Python service for LLM qualification, a sheet row and a reply draft. Its checks run through a real n8n, with a fake model | [![ci](https://github.com/noffybtw/n8n-plus-python-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/noffybtw/n8n-plus-python-agent/actions/workflows/ci.yml) |
| [feedback-to-crm-automation-demo](https://github.com/noffybtw/feedback-to-crm-automation-demo) | Customer reviews in, routed tasks out: an LLM classifies, fixed rules set owner and deadline. The offline demo uses scripted model answers | [![ci](https://github.com/noffybtw/feedback-to-crm-automation-demo/actions/workflows/ci.yml/badge.svg)](https://github.com/noffybtw/feedback-to-crm-automation-demo/actions/workflows/ci.yml) |
| [durable-agent-jobs](https://github.com/noffybtw/durable-agent-jobs) | Long agent tasks run as systemd user units that outlive the turn, with one wake per job end. A reliability matrix of failure scenarios is tested on the real systemd user manager | [![ci](https://github.com/noffybtw/durable-agent-jobs/actions/workflows/ci.yml/badge.svg)](https://github.com/noffybtw/durable-agent-jobs/actions/workflows/ci.yml) |

### Small tools

| Repo | What it is | CI |
|---|---|---|
| [llm-cost-meter](https://github.com/noffybtw/llm-cost-meter) | Turns LLM usage logs into cost per model, day and project, from dated price tables | [![ci](https://github.com/noffybtw/llm-cost-meter/actions/workflows/ci.yml/badge.svg)](https://github.com/noffybtw/llm-cost-meter/actions/workflows/ci.yml) |
| [failover-llm-client](https://github.com/noffybtw/failover-llm-client) | One call interface over several LLM providers: retries, failover, a hard call and spending cap | [![ci](https://github.com/noffybtw/failover-llm-client/actions/workflows/ci.yml/badge.svg)](https://github.com/noffybtw/failover-llm-client/actions/workflows/ci.yml) |
| [whisper-stt-benchmark](https://github.com/noffybtw/whisper-stt-benchmark) | Word error rate, speed and memory of faster-whisper sizes on fixed LibriSpeech clips, with bootstrap intervals | [![ci](https://github.com/noffybtw/whisper-stt-benchmark/actions/workflows/ci.yml/badge.svg)](https://github.com/noffybtw/whisper-stt-benchmark/actions/workflows/ci.yml) |
| [lying-tests-mutation-check](https://github.com/noffybtw/lying-tests-mutation-check) | Two tests that pass on broken code, rewritten so they fail, with a mutation run as proof. JavaScript | |
| [telegram-antidelete-userbot](https://github.com/noffybtw/telegram-antidelete-userbot) | Userbot for a personal Telegram account: sends messages deleted for everyone to a private log chat, transcribes voice notes locally | |
| [discord-trading-community-bot](https://github.com/noffybtw/discord-trading-community-bot) | Discord bot for a day-trading server: role gate, tickets, points, economic calendar | |

## How I work

I design the architecture and the acceptance tests and review the result. The code is written with Claude Code agents; the commit trailers name the model.

## Stack

Python, JavaScript and Node.js, pytest and hypothesis, pydantic, FastAPI, aiogram, Telethon, py-cord, SQLite, systemd, n8n, MCP, hybrid search with embeddings, faster-whisper, GitHub Actions. Each one is used in a repo above.

## Links

- Site: https://yaroslavkostyk.space/
- LinkedIn: https://www.linkedin.com/in/yaroslav-kostyk-73773b310/
- Chrome Web Store: https://chromewebstore.google.com/detail/subtitle-translator-trans/floomboamhlmkalghefpabefhciknllf
