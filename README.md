# Linux Agent

**Tell Linux what to do. Let the agent learn how to do it.**

Linux Agent is a terminal AI assistant, similar in spirit to Claude Code, but focused on operating Linux. Describe a task in natural language and the agent executes it instead of just explaining which commands to run.

```bash
linux-agent "Проверь свободное место на всех дисках"
linux-agent "Проверь оперативную память"
linux-agent "Проверь температуру процессора"
```

## Learn once. Execute repeatedly.

The idea is simple:

- **Already learned?** Run the saved Python tool directly. No model inference, no extra tokens.
- **New task?** The goal is for the agent to write a reusable tool, test it, execute it and save it for next time.
- **Made a mistake?** Keep a short lesson so the agent can avoid repeating it.

Over time, the agent should need the AI less often as its library of tools grows. This is self-learning through executable memory, not retraining the neural network.

### A real example

Ask for CPU temperature twice:

```bash
linux-agent "Проверь температуру процессора"
linux-agent "Проверь температуру процессора"
```

In the tested predecessor, the first request generated a Python conversion function and passed three tests in about 3 seconds. The second request reused the saved function without calling the model.

**Current status:** disk and RAM tools already run directly. CPU temperature demonstrates automatic generation and reuse of a Python conversion function; sensor collection is built in. Automatic tool creation for arbitrary new tasks and universal natural-language routing are still in development. General Linux commands are available in experimental shell mode (see below). The currently supported direct command patterns are in Russian.

## Memory

```text
~/linux-agent/
  AGENTS.md       General rules
  tools/          Reusable Python programs
  instructions/   Short step-by-step recipes
  errors/         Lessons from observed mistakes
```

## Install

Linux, Python 3.9+, Git, Bash and standard GNU utilities. No pip dependencies.

```bash
git clone https://github.com/denis-linux/linux-agent.git
cd linux-agent
bash install.sh
export PATH="$HOME/.local/bin:$PATH"
```

The installer checks syntax and runs offline tests. It does not download model weights or install inference servers.

## Backends

HTTP REST with OpenAI-compatible streaming Chat Completions (SSE), not gRPC.

### Local llama.cpp

Install llama.cpp separately and obtain a compatible GGUF model. Start in another terminal:

```bash
llama-server -m /path/to/model.gguf --alias qwen --host 127.0.0.1 --port 8095 -c 8192 -ngl 0 --jinja
```

CPU-only is the portable starting point. Configure GPU offload for your hardware.

```bash
export LINUX_AGENT_BASE_URL=http://127.0.0.1:8095/v1
export LINUX_AGENT_MODEL=qwen
linux-agent "Проверь температуру процессора"
```

Optional automatic local launch: set LINUX_AGENT_GGUF to the model path, LINUX_AGENT_LLAMA_SERVER to the executable, and LINUX_AGENT_LLAMA_ARGS to runtime flags. Requires the default loopback URL.

### Other local servers (e.g. Ollama)

Start your server and download the desired model separately.

```bash
unset LINUX_AGENT_GGUF
export LINUX_AGENT_BASE_URL=http://127.0.0.1:11434/v1
export LINUX_AGENT_MODEL=qwen3:4b
linux-agent "Проверь температуру процессора"
```

### External API

```bash
unset LINUX_AGENT_GGUF
export LINUX_AGENT_BASE_URL=https://api.openai.com/v1
export LINUX_AGENT_MODEL=gpt-4.1-mini
read -rsp 'API key: ' LINUX_AGENT_API_KEY; echo
export LINUX_AGENT_API_KEY
linux-agent "Проверь температуру процессора"
```

Use a model available to your account supporting streaming Chat Completions and the request parameters. Other compatible providers use their own URL, model and key. Never commit API keys. Remote providers may charge and receive task text, selected memory and terminal output. Non-compatible native APIs need adapters. Alternative backends are configurable but not integration-tested yet.

## Experimental general shell mode

Unknown tasks are rejected by default. On an isolated disposable test machine:

```bash
LINUX_AGENT_ALLOW_SHELL=1 linux-agent "Покажи версию ядра Linux"
```

The model generates Bash, the runner checks syntax, executes commands, feeds output back and retries within a bounded loop. **Not sandboxed:** arbitrary commands run with your user's permissions, including existing noninteractive sudo permissions. Do not run as root, grant broad NOPASSWD access or use production systems or sensitive data. Exit code zero does not establish task success. Logs may contain secrets. Restricted temperature AST validation is not a general-purpose sandbox.

## Development

The goal is a model-independent Linux agent that gradually turns new tasks into verified, parameterized programs. General tool synthesis, independent verification, isolation and cross-provider integration tests are next steps.

Run offline tests: `python3 -m unittest -v test_agent`.

Author: Denis Konovalov. Developed with AI assistance.
