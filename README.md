# Linux Agent

**Learn once. Execute repeatedly.** A Linux automation research prototype with persistent executable memory. Instead of repeatedly asking a model to solve the same problem, reuse tested Python tools.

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

## Quick experiment

```bash
linux-agent "Проверь свободное место на всех дисках"
linux-agent "Проверь оперативную память"
linux-agent "Проверь температуру процессора"
linux-agent "Проверь температуру процессора"
cat ~/linux-agent/tools/cpu_temperature.py
```

Disk and RAM tools are built in and need no model. Temperature synthesis generates a conversion function, validates restricted Python syntax and three independent fixtures, then saves it. Subsequent invocations reuse it without inference. The host runner collects actual hwmon sensor readings; the model generates the conversion function only. Missing sensors are reported. These Russian command patterns are explicitly routed today.

## Memory architecture

```text
~/linux-agent/
  AGENTS.md           optional general rules
  instructions/      short reusable procedures
  errors/            observed runner errors and prevention
  tools/             reusable Python code
  generated-attempts/ rejected and accepted synthesis responses
  YYYYMMDD-HHMMSS/    experimental shell scripts and logs
```

Memory selection examines filenames first, then reads selected documents. The temperature workflow saves a procedure. Generic instruction promotion is disabled pending independent verification. Memory is advisory, not a security boundary.

## Procedural learning

1. Route known tasks to executable tools.
2. For the supported synthesis task, generate Python source.
3. Extract the function, validate its AST, and test known answers.
4. Save passing candidates and retain rejected responses for debugging.
5. Reuse the saved function with fresh data.

This is external executable memory, not weight training, LoRA or fine-tuning. The distinguishing design goal is to reduce repeated inference by turning useful behavior into tested code. No claim of unprecedented scientific novelty is made.

## Experimental general shell mode

Unknown tasks are rejected by default. On an isolated disposable test machine:

```bash
LINUX_AGENT_ALLOW_SHELL=1 linux-agent "Покажи версию ядра Linux"
```

The model generates Bash, the runner checks syntax, executes commands, feeds output back and retries within a bounded loop. **Not sandboxed:** arbitrary commands run with your user's permissions, including existing noninteractive sudo permissions. Do not run as root, grant broad NOPASSWD access or use production systems or sensitive data. Exit code zero does not establish task success. Logs may contain secrets. Restricted temperature AST validation is not a general-purpose sandbox.

## Experimental evidence

The predecessor was tested on Xeon E5-2697 v4 / RTX 3050 with Qwen3-Coder-30B-A3B-Instruct Q4_K_M. Disk and RAM tools ran without inference. Temperature conversion synthesis passed three fixtures in approximately three seconds; reuse occurred within the same logged second. Eight offline tests passed in the predecessor. These are individual observations, not a general benchmark. This portable adaptation requires its own integration tests.

## Roadmap

- General parameterized tool generation and registration.
- Independent task verification before promotion.
- Isolation, resource limits and permission controls.
- Reliable relevance filtering and memory deduplication.
- Cross-provider tests and reproducible benchmarks.

Run offline tests: `python3 -m unittest -v test_agent`.

Author: Denis Konovalov. Developed with AI assistance.
