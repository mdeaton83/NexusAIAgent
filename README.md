<div align="center">
  <h1>🌌 Nexus AI Agent</h1>
  <p><b>An Autonomous C++ AI Agent Framework Engineered for the Edge</b></p>
</div>

## 📌 Overview

**Nexus** is an advanced, high-performance autonomous AI agent framework built entirely in C++. Engineered from the ground up to thrive in constrained and mobile development environments, Nexus is heavily optimized for AArch64 architectures. It brings desktop-grade AI orchestration, codebase analysis, and tool-use to environments like Termux without sacrificing execution speed or safety. Complete with a Qt-based GUI featuring a slide-out navigation system, Nexus redefines on-device developer assistance.

## ✨ Features That Set Nexus Apart

* **Surgical Context Extraction (`find_in_data`)**
  Instead of blowing up LLM context windows with 10,000-line configuration files, Nexus uses an AST-driven extraction tool. By running flat universal queries on JSON, YAML, TOML, CSS, and HTML, Nexus extracts precise key-value pairs—reducing token consumption from 500KB down to less than 1KB per query.

* **Process-Isolated Execution Sandbox**
  Nexus executes tools in a deeply secure environment using a dedicated `nexus_worker` binary. The sandbox enforces strict, capability-based security levels (`READ_ONLY`, `CONTAINED`, `PRIVILEGED`) along with rigorous CPU time and file-size limits, safeguarding the host system from runaway LLM processes or malicious codebase execution.

* **Native Tree-sitter Codebase Intelligence**
  Built-in support for advanced AST parsing allows Nexus to instantly generate dependency graphs, map call hierarchies, locate symbol usages, and summarize complex interfaces directly on-device.

* **Multi-Provider Resilience**
  Features a robust OpenRouter client with fallback capabilities, seamlessly connecting to bleeding-edge models alongside native Gemini integration.

* **Local Semantic Embeddings**
  Persistent, automatically managed GloVe 50d vector embeddings provide zero-latency semantic codebase search capabilities without relying on external API calls.

## 🛠️ Unique Challenges Overcome

The path to building a high-performance C++ agent on Android/Termux was paved with unique systems-level challenges:

### 1. Android Bionic & Scudo Allocator Deadlocks
**The Problem:** Android's Bionic libc and Scudo allocator are notoriously non-fork-safe in multi-threaded environments. Background threads holding allocator locks during a `fork()` caused the child process to inherit permanently locked mutexes, resulting in immediate `Signal 11` crashes on any heap operation.
**The Nexus Solution:** Re-architected the execution engine using a strict Fork+Exec pattern. The parent process forks and immediately calls `exec()` to launch the standalone `nexus_worker`. This guarantees the Tree-sitter parsers and tool handlers initialize in a pristine, single-threaded memory space with zero inherited locks.

### 2. IPC Pipe Deadlocks
**The Problem:** During master-worker IPC, standard `std::copy` with `istreambuf_iterator` blocked forever. The worker would hang waiting for an EOF on `stdin` that the parent process never sent while awaiting a response.
**The Nexus Solution:** Migrated the entire IPC layer to direct, non-blocking stream parsing. By feeding `std::cin` directly into `nlohmann::json::parse()`, the parser incrementally reads the stream and returns *immediately* when the top-level JSON object closes, entirely bypassing the need for an EOF signal.

### 3. Tree-sitter Query Compilation Failures
**The Problem:** Using multiline raw strings (`R"(...)"`) combined with complex `#eq?` predicates caused fragile Tree-sitter offset compilation errors. Predicates routinely failed due to quote and bracket mismatches across different file formats.
**The Nexus Solution:** Stripped all predicates from the Tree-sitter queries. Nexus now uses flat, universal S-expressions that capture *all* relationships, offloading the complex normalization (stripping quotes, TOML brackets, and whitespace) to a robust C++ filtering engine.

### 4. Termux IPv6 DNS Resolution Hangs
**The Problem:** The libcurl-based OpenRouter client would randomly suffer infinite hangs during API calls due to Termux's notorious IPv6 DNS resolution quirks.
**The Nexus Solution:** Implemented critical fail-safes at the network layer, explicitly forcing `CURL_IPRESOLVE_V4` alongside aggressive low-speed connection limits (aborting if transfer speed drops below 1 byte/sec for 10 seconds).

## 🚀 Getting Started

### Installation

Nexus includes a comprehensive bootstrap script to handle dependencies, environment detection, and workspace generation.

```bash
# Install dependencies, setup environment, and download local embeddings
./setup_nexus.sh

# Launch the Agent GUI (Requires Termux-X11)
./launch_gui.sh
```

### Architecture Overview
* `nexus_gui`: The main Qt-based user interface.
* `nexus_worker`: The standalone process binary that handles sandboxed execution.
* `.nexus_embeddings/`: Persistent directory for GloVe vector data.

---
*Built for the edge. Optimized for AArch64.*
