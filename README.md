# Linux Agent

**Tell Linux what to do. Let the agent learn how to do it.**

Linux Agent is a terminal AI assistant, similar in spirit to Claude Code, but focused on operating Linux. Describe a task in natural language and the agent executes it instead of just explaining which commands to run.

```bash
linux-agent "Проверь свободное место на всех дисках"
linux-agent "Проверь оперативную память"
linux-agent "Проверь температуру процессора"
```

## Core concept — Instruction-First Self-Learning Algorithm

[Full algorithm specification (Russian)](SELF-LEARNING-ALGORITHM.md): Mini-AI searches instructions first, independently checks tools when knowledge is missing or broken, and asks an external LLM to generate only missing recipes and Python scripts. New skills are validated, saved and then executed through the normal instruction-first path. This is the target architecture, not yet fully implemented.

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


## Next development milestone — MCP-backed procedural knowledge

**Planned architecture, not yet implemented.** Replace direct agent-managed memory files with a dedicated knowledge service exposed through Model Context Protocol (MCP). MCP is the interface, not the database itself. The storage engine, semantic retrieval implementation and deployment model will be selected later.

### Request lifecycle

1. Receive a natural-language request and identify the intended operation and relevant parameters.
2. Query the knowledge service through MCP for previously learned operations, instructions, tools and error lessons. Use fast semantic retrieval rather than asking the model to scan memory files. Return relevant records and their applicability conditions.
3. If a suitable verified Python tool exists, execute it with fresh inputs. Preserve a direct execution path without neural inference where routing permits.
4. If a relevant instruction exists, return the previously learned procedure to the agent and use it to complete the request. An instruction may still require model reasoning; do not confuse instruction reuse with inference-free tool execution.
5. If knowledge is missing or inapplicable, solve the task using the model and available execution mechanisms.
6. After execution, assess the actual result and determine whether the task produced new reusable knowledge: a new procedure, command, Python tool, correction or error lesson.
7. Submit the new or improved knowledge through MCP. Validate it, check for duplicates and conflicts, and save it as a new or updated record. Unverified candidates must not become trusted executable knowledge automatically.
8. On the next semantically similar request, retrieve the stored procedure or tool rather than rediscovering the solution. If reuse fails, fall back to reasoning and submit a verified correction.

### Knowledge and executable tools

The service should manage two complementary kinds of procedural knowledge:

- **Instructions:** searchable task descriptions, parameterized steps, commands, prerequisites, expected results and error lessons.
- **Tools:** searchable descriptions of reusable Python programs written by the agent, their source or artifact reference, input/output schemas, applicability conditions, permissions, versions and verification evidence.

The agent should be able to discover a tool semantically, retrieve its interface and invoke it through a controlled execution path. New tools should be tested independently before activation. Existing tools should be updated with version history and rollback support. Semantic similarity alone must not authorize execution; validate parameters, permissions and preconditions.

### Proposed MCP operations (conceptual)

| Operation | Purpose |
| --- | --- |
| `search_knowledge` | Find relevant instructions, tools and lessons by meaning. |
| `get_instruction` | Return the stored procedure and applicability conditions. |
| `get_tool` | Return a tool's interface, version and verification metadata. |
| `execute_tool` | Invoke an approved tool with validated fresh inputs. |
| `submit_learning` | Submit new procedures, tools or corrections for validation and storage. |

These names are illustrative, not a finalized API. The execution service may be separate from the knowledge store. The agent should no longer need to manage knowledge files directly.

### Research and acceptance criteria

- Demonstrate a new task being solved, verified, stored via MCP and reused on a differently worded request.
- Demonstrate both instruction reuse and automatically generated Python tool reuse.
- Measure semantic retrieval latency, task success, incorrect matches, inference calls avoided and end-to-end latency.
- Verify that failed tasks and unsafe or untested tools do not enter trusted memory.
- Preserve existing working functionality while migrating the memory layer.

This is external procedural learning: the system accumulates reusable capabilities without changing model weights. The immediate milestone is to document this architecture; implementation choices and experiments follow separately.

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

## Experimental MCP memory prototype

Run from the repository checkout (Python 3.10+):

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements-mcp.txt
LINUX_AGENT_MCP=1 LINUX_AGENT_ALLOW_SHELL=1 .venv/bin/python linux_agent.py "Покажи версию ядра Linux"
.venv/bin/python memory_server.py list
.venv/bin/python memory_server.py approve RECORD_ID
```

Use shell mode only on an isolated disposable machine. The first semantic request downloads a multilingual MiniLM model. MCP mode retrieves approved instructions and errors and submits candidate instructions after shell execution. Review candidates before approval: exit code zero alone is not independent verification. Existing direct Python tools and error writing still use legacy files; arbitrary tool synthesis, tool execution through MCP, automatic verification and a persistent MCP session are not implemented. The current stdio client starts a server per request, so model initialization overhead is expected. Both repositories share the default database path; override AGENT_MEMORY_DB to isolate them. The standard installer still installs the legacy standalone agent; use the checkout commands above for MCP mode. Integration tests have not yet been run.


## SDL — обучение на истории исправлений
[Дополнение к алгоритму самообучения](SELF-LEARNING-ALGORITHM.md) описывает пошаговый импорт диалога в процедурную память, версионирование инструкций и проверку перед повторным использованием. Проект.


## FNA — постоянная функция, сменяемая рабочая память (16.12.2026)
[Каноническая спецификация FNA/1](https://github.com/denis-linux/AGI/blob/main/FUNCTIONAL-NEUROPROCESSOR-ARCHITECTURE.md). Нейропроцессор сохраняет функцию и базовые навыки; изменяется доступный опыт, не веса. LLM2 управляет памятью: KEEP/EVICT/LOAD, выбор источников, детализация, поиск пробелов. Контроллер проверяет права, оригиналы, закреплённые факты и бюджет. EVICT исключает из prompt, не удаляет архив. Недостаток знаний — запрос памяти; недостаток способности — другой специалист в пределах разрешений. Простой поиск и проверенный скрипт сохраняют программный fast path. Проект, не реализованный runtime.
