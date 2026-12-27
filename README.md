# Git AI Summary

[![Follow on X](https://img.shields.io/twitter/follow/FrankBria18044?style=social)](https://x.com/FrankBria18044)

> Find out what changed in a git repo, using the AI provider of your choice.

You pulled a few dozen commits into your fork or checkout. What's new, what changed, and what might break?
`git-ai-summary` collects the commits since your last sync, trims their diffs to the parts that matter,
and asks an AI model to summarize them. It works with nine providers, including a local Ollama model,
so you can keep everything on your machine.

```text
$ ./git-ai-summary.py --dry-run --provider ollama --since HEAD~3
Analyzing commits from HEAD~3 to HEAD...
Found 3 commits to analyze.

=== DRY RUN MODE ===

Provider: ollama
Model: llama3.1:8b

Estimated token count:
  Input tokens: 595
  Output tokens (estimated): 500

⚠ Pricing data not available for model 'llama3.1:8b'
  (No cost - using local or proxy provider)

Prompt length: 2,327 characters

============================================================
Prompt that would be sent to AI:
============================================================

Analyze the following git commits and provide a summary focused on features.
...
### Commit 1: chore(deps): group Dependabot security updates per ecosystem (#6)
...
```

*A dry run on this repo: no API call, no key needed. Without `--dry-run`, the prompt goes to the provider
and the summary prints instead.*

## Quick start

Requirements: Python 3.8+, git, and either an API key for a hosted provider or a local
[Ollama](https://ollama.com) install.

```bash
git clone https://github.com/frankbria/git-ai-summary.git
cd git-ai-summary
make setup                 # creates ./venv and installs requirements
cp .env.example .env       # then add your API key and choose DEFAULT_AI_PROVIDER
source activate.sh

# inside any git repo:
/path/to/git-ai-summary/git-ai-summary.py --provider anthropic
```

There's also an installer that puts a `git-ai-summary` command on your PATH, but it has a known limitation.
See [Installation](#installation).

## Features

- **Nine providers**: OpenAI, Anthropic, OpenRouter, Google Gemini, Cohere, Mistral, Ollama (local),
  LiteLLM (Python, HTTP proxy or CLI mode) and Simon Willison's [`llm`](https://llm.datasette.io) CLI.
- **Guesses a starting point**: with no `--since`, it starts at the first parent of the commit your last
  `git pull` left you on (from the reflog). After a pull that made a merge commit, that covers what the pull
  brought in. After a fast-forward of several commits, it covers only the newest of them. With no pull in the
  reflog, it uses the first parent of the last merge commit, and failing that, `HEAD~10` (ten first-parent
  steps back, so merges can bring in more commits). Pass `--since` for an exact range.
- **Trimmed diffs**: each commit's prompt entry carries its message, file stats and the added lines
  that matter, capped at 50 diff lines per commit.
- **Dry run**: `--dry-run` shows the prompt, an estimated token count and, for models it has pricing
  for, an estimated cost, without calling the API.
- **Checks before you spend**: `--validate-config` and `--health-check` confirm your provider, model and key.
- **Clipboard**: copy the prompt (`--copy`) or the summary (`--output-copy`) with `pbcopy` or `xclip`.
- **Retries**: rate limits (HTTP 429) and server errors are retried with exponential backoff.
- **Layered config**: a project `.env` can override your global one.

## Installation

### Local virtual environment (recommended)

```bash
make setup           # or: python3 -m venv venv && ./venv/bin/pip install -r requirements.txt
source activate.sh
./git-ai-summary.py --help
```

### The installer (known limitation)

```bash
./install.sh
```

The installer checks for Python 3.8+, git, disk space and write access, builds a virtual environment, and
links `~/bin/git-ai-summary` to `git-ai-summary-wrapper.sh`. It adds `~/bin` to your PATH in your shell's
config (bash, zsh or fish) and copies `.env.example` to `~/.config/git-ai-summary/.env` if that file
doesn't exist yet. If a step fails, it removes its staging folder and stops. It doesn't restore a venv or
link it had already replaced. Details: [INSTALL.md](INSTALL.md).

> [!WARNING]
> The installer builds the venv in a temporary folder and then moves it into the repo. A moved venv keeps
> the old folder's paths in its `activate` script and its `bin/` scripts. The wrapper sources `activate` and
> then runs plain `python`, so the installed command may not use the venv's packages. Until the installer
> builds the venv in place, the local setup above is the reliable route.

If you do use it, reload your shell (or open a new one) so `~/bin` is on your PATH, and add your API key
to `~/.config/git-ai-summary/.env`.

## Usage

```bash
# Summarize changes since your last sync, with your default provider
./git-ai-summary.py

# Pick a provider and model
./git-ai-summary.py --provider openai --model gpt-4o

# A specific range
./git-ai-summary.py --provider anthropic --since HEAD~20 --until HEAD

# Ask for a different focus (the default is "features")
./git-ai-summary.py --provider anthropic --focus security

# Save the summary to a file, and copy it to the clipboard
./git-ai-summary.py --provider openai --output report.md --output-copy
```

### Options

| Option | What it does |
|---|---|
| `--provider NAME` | `openai`, `anthropic`, `ollama`, `openrouter`, `gemini`, `cohere`, `mistral`, `litellm` or `llm`. Overrides `DEFAULT_AI_PROVIDER`. |
| `--model NAME` | Model to use. Overrides the provider's model in `.env`. |
| `--since REF` | Commit to start from. Default: auto-detected (see Features). |
| `--until REF` | Commit to end at. Default: `HEAD`. |
| `--focus TEXT` | What the summary should focus on, such as `features`, `security` or `performance`. Default: `features`. |
| `--output FILE`, `-o` | Save the summary to a file instead of printing it. |
| `--copy` | Copy the prompt to the clipboard. If `--provider` or `DEFAULT_AI_PROVIDER` is set, it then also sends the prompt to that provider (see below). |
| `--output-copy` | Copy the summary to the clipboard. |
| `--dry-run` | Show the prompt and estimates. No API call. |
| `--validate-config` | Check the configuration and required variables. |
| `--health-check` | Check configuration, key and provider setup. |
| `--version`, `-v` | Print the version. |

### Using the prompt in a chat app

`--copy` doesn't stop the API call. When `--provider` or `DEFAULT_AI_PROVIDER` is set, the tool copies the
prompt and then sends it to that provider anyway, even if the copy failed. That sends your commits and
diffs to the provider and may cost money. With neither set, it prints the prompt and stops. Even then, the
default provider (`anthropic`) must pass the key check at startup.

The safe way to get the prompt without calling any API is a dry run with a keyless provider. The prompt
goes to stdout and the details to stderr:

```bash
./git-ai-summary.py --dry-run --provider ollama > prompt.txt
```

More clipboard workflows: [CLIPBOARD_GUIDE.md](CLIPBOARD_GUIDE.md).

## Configuration

Copy `.env.example` to `.env` and fill in the provider you use:

```env
DEFAULT_AI_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...
```

The tool loads the first `.env` it finds, in this order:

1. The current directory
2. The root of the current git repo
3. `~/.config/git-ai-summary/.env`
4. The tool's install folder

If none of these exists, it falls back to python-dotenv's default search, which can find a `.env` in a
folder above the tool's own. Variables already set in your shell always win over values in a `.env` file.

| Provider | Required | Optional (defaults in `.env.example`) |
|---|---|---|
| `openai` | `OPENAI_API_KEY` | `OPENAI_MODEL`, `OPENAI_BASE_URL` |
| `anthropic` | `ANTHROPIC_API_KEY` | `ANTHROPIC_MODEL`, `ANTHROPIC_BASE_URL` |
| `openrouter` | `OPENROUTER_API_KEY` | `OPENROUTER_MODEL`, `OPENROUTER_BASE_URL`, `OPENROUTER_SITE_URL`, `OPENROUTER_APP_NAME` |
| `gemini` | `GOOGLE_API_KEY` | `GEMINI_MODEL`, `GEMINI_BASE_URL` |
| `cohere` | `COHERE_API_KEY` | `COHERE_MODEL`, `COHERE_BASE_URL` |
| `mistral` | `MISTRAL_API_KEY` | `MISTRAL_MODEL`, `MISTRAL_BASE_URL` |
| `ollama` | none | `OLLAMA_MODEL` (`llama3.1:8b`), `OLLAMA_BASE_URL` (`http://localhost:11434`) |
| `litellm` | depends on mode | `LITELLM_MODE` (`python`, `http` or `cli`), `LITELLM_MODEL`, `LITELLM_BASE_URL`, `LITELLM_API_KEY` |
| `llm` | none (keys live in `llm`) | `LLM_MODEL`, `LLM_EXTRA_ARGS` |

Global settings:

| Variable | Default | Meaning |
|---|---|---|
| `AI_TIMEOUT_SECONDS` | `30` | Request timeout |
| `AI_MAX_RETRIES` | `2` | Retries on rate limits and server errors |
| `AI_LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING` or `ERROR` |

The LiteLLM Python mode and the `llm` provider need their packages: `make install` adds both to the venv.

## Troubleshooting

**`Configuration error: Provider '...' requires ..._API_KEY to be set`**
The provider you selected (or `DEFAULT_AI_PROVIDER`, which defaults to `anthropic`) has no key. Add it to
`.env`, or pass `--provider ollama` to use a local model.

**Ollama connection failed**

```bash
curl http://localhost:11434/api/version   # is it running?
ollama serve                              # start it
ollama pull llama3.1:8b                   # get the model
```

**`Could not copy to clipboard (pbcopy/xclip not found)`**
Install `xclip` on Linux. macOS has `pbcopy`. Other clipboard tools aren't supported yet; use `--output FILE` instead.

**Rate limits**
The tool retries with backoff. Raise `AI_MAX_RETRIES` or `AI_TIMEOUT_SECONDS` if you keep hitting them.

**Following a request through retries**
Set `AI_LOG_LEVEL=DEBUG`. Each run's log lines carry a short correlation ID.

## Documentation

| Doc | What's in it |
|---|---|
| [QUICKSTART.md](QUICKSTART.md) | Short setup walkthrough |
| [INSTALL.md](INSTALL.md) | Installation scenarios and troubleshooting |
| [CLIPBOARD_GUIDE.md](CLIPBOARD_GUIDE.md) | Clipboard workflows |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Design decisions |
| [REQUIREMENTS.md](REQUIREMENTS.md), [PRD.md](PRD.md) | Requirements and roadmap |
| [TESTING.md](TESTING.md) | Testing strategy |
| [CHANGELOG.md](CHANGELOG.md) | Release history |

## Contributing

Issues and pull requests are welcome. The whole tool is one file, `git-ai-summary.py`.

```bash
make setup       # venv + dependencies
make test        # smoke test: runs the script's --help
make check       # runs check_setup.sh
mypy git-ai-summary.py   # type check (install mypy first)
```

There's no unit test suite yet. `test/run_install_tests.sh` checks the installer in clean Ubuntu
containers (bash and zsh) and needs Docker.

## License

No license file yet.
