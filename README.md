# LinguaKernel — A Natural Language Operating Shell

> What if your OS didn't have a filesystem browser, process manager, or shell commands — but instead understood **intent**?

LinguaKernel is a ground-up rethinking of the OS interface where the entire interaction model is replaced by natural language. Not a chatbot on top of Linux. Not a wrapper. A new kind of shell where:

- Instead of `ls -la /home`, you say **"what's taking up space here?"**
- Instead of `crontab -e`, you say **"remind my server to clean logs every Sunday night"**
- Instead of `kill -9 PID`, you say **"something's freezing my CPU, deal with it"**

The system interprets intent → generates safe syscalls → executes → explains what it did, in a closed loop.

## What Makes This Different

| Feature | Description |
|---|---|
| **Intent Graph Memory** | Remembers *why* you ran things, not just what — enabling undo, side-effect reasoning, and warnings |
| **Sandboxed Execution** | Every NL command compiles into a proposed action plan you approve/reject before it touches anything |
| **Self-Documenting State** | The OS describes itself in plain English at any moment |
| **ML-Powered Pipeline** | Fine-tuned small LLM maps natural language → restricted DSL → actual OS calls |

## Architecture

```
┌─────────────────────────────────────────────────┐
│                  LinguaKernel                    │
│                                                  │
│   User (NL input)                                │
│       │                                          │
│       ▼                                          │
│   NL Parser (fine-tuned LLM)                     │
│       │                                          │
│       ▼                                          │
│   DSL (structured intermediate representation)   │
│       │                                          │
│       ▼                                          │
│   Sandbox + Approval Layer                       │
│       │                                          │
│       ▼                                          │
│   Syscall Compiler → OS Kernel                   │
│       │                                          │
│       ▼                                          │
│   Result → NL Response to User                   │
└─────────────────────────────────────────────────┘
```

## Project Structure

```
ml-os-pipeline/
├── kernel/              # xv6-based kernel modifications & NL shell (C)
├── dsl/                 # DSL schema, grammar, and syscall compiler
├── nlparser/            # Rule-based baseline + ML-based NL-to-DSL parser
├── model/               # Fine-tuning scripts, training configs, evaluation
├── dataset/             # Synthetic dataset: seed examples, augmentation, validation
├── sandbox/             # Sandboxed execution engine, risk classifier, undo graph
├── state/               # System state collectors and NL state describer
├── tests/               # End-to-end and unit tests
└── docs/                # Architecture docs, DSL spec, blog drafts
```

## Roadmap

- [ ] **Phase 1** — Boot xv6, replace shell with NL REPL
- [ ] **Phase 2** — Design DSL, build rule-based NL→DSL→syscall pipeline
- [ ] **Phase 3** — Bridge NL pipeline to OS (host↔QEMU or Linux-based)
- [ ] **Phase 4** — Generate synthetic NL-to-syscall dataset (5K–10K examples)
- [ ] **Phase 5** — Fine-tune small LLM (Mistral 7B / Phi-3) with QLoRA
- [ ] **Phase 6** — Sandboxed execution, risk classification, undo graph
- [ ] **Phase 7** — Self-describing system state with conversational context
- [ ] **Phase 8** — Demo, write-up, open-source polish

## Tech Stack

- **Kernel**: xv6-riscv (RISC-V) / Linux (Alpine)
- **Languages**: C (kernel), Python (ML pipeline)
- **ML**: HuggingFace Transformers, PEFT (QLoRA), vLLM / llama.cpp
- **Emulation**: QEMU
- **Dataset**: Custom synthetic, LLM-augmented

## License

MIT
