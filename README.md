# RemoteChat
### Your AI. Your Server. Your Tools.

**RemoteChat is an experimental, open-source web chat interface based on the browser version of [Llama.cpp](https://github.com/ggml-org/llama.cpp), adapted to connect to virtually any compatible OpenAI API server.**

The idea behind RemoteChat is simple: give users the freedom to choose where their AI runs, without being tied to a single model, provider, or inference engine.

Instead of requiring every user to run a large, resource-intensive local AI environment, RemoteChat allows the interface and the model server to operate separately. Users can connect to a lightweight local server, a powerful machine on their network, or a remote inference service — while keeping a familiar and convenient chat experience.

## What is RemoteChat?

RemoteChat builds on the original Llama Chat browser interface and extends it with a local gateway designed to connect compatible AI backends.

The goal is to preserve the convenience and useful interaction features of the original interface while making the backend more flexible.

### Main Features

- **Flexible Model Connectivity:** Connect to local or remote servers that expose an OpenAI-compatible API.
- **Provider Configuration:** Configure API endpoints, API keys, and available models.
- **MCP Integration:** Retains the original MCP integration and adds a local gateway proxy for HTTP-based MCP connections.
- **Streaming Responses:** Supports streamed chat completions through the gateway.
- **Familiar Chat Experience:** Builds on the original Llama Chat interface rather than introducing an entirely new chat environment.
- **Configurable Context Display:** Allows the interface to report a configurable context length for its context-management features.

## Why RemoteChat?

Not everyone needs to run a massive AI model directly on their own computer.

Some users have access to dedicated inference servers, other machines, remote providers, or optimized model runtimes. RemoteChat aims to make these resources accessible through one convenient interface.

The broader vision is to reduce unnecessary local resource consumption while preserving usability, flexibility, and access to advanced AI tools.

**One interface. Different models. Different servers. Your choice.**

## Project Status — Early Alpha

RemoteChat is **not a finished product and is not production-ready**.

It is primarily a functional foundation for developers, experimenters, and AI enthusiasts who want to build, test, modify, and expand a flexible AI chat environment.

Some features may depend on the capabilities and compatibility of the connected model server. Not every backend supports every control or capability offered by the original Llama Chat interface.

There is still significant work ahead, including broader provider compatibility, improved configuration, testing, documentation, and further development.

Contributions, bug reports, ideas, and improvements are welcome.

## Credits and Acknowledgments

- **[ggml-org / llama.cpp](https://github.com/ggml-org/llama.cpp)** — The original project and browser chat interface that serve as the foundation for RemoteChat.
- **OpenAI / ChatGPT** — AI-assisted project planning, architecture discussions, implementation guidance, debugging, code improvements, documentation, and release preparation.
- **The open-source community** — For the tools, libraries, and projects that make work like this possible.

RemoteChat is an independent experimental project built upon the original Llama Chat codebase. Please refer to the upstream project and included licenses for their respective terms.

---

**RemoteChat — Your AI. Your Server. Your Tools.**
