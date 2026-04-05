# LinguaKernel: Step-by-Step Implementation Roadmap (Fresher Edition)

---

## Prerequisites — What You Need Before Starting (Weeks 1-3)

Before writing a single line of project code, you need foundational knowledge in three areas. You likely have some of this already, but gaps here will stall you later.

### Skills to shore up

- **C programming** — xv6 is written in C. You need comfort with pointers, memory management, structs, and Makefiles. (Resource: CS:APP or "The C Programming Language" by K&R)
- **How operating systems work** — processes, syscalls, filesystems, scheduling. You don't need to be an expert, but you need the mental model. (Resource: MIT 6.S081 / xv6 book — both free)
- **Python + basic ML** — you'll use Python for the NLP pipeline, dataset generation, and model fine-tuning. Familiarity with PyTorch or HuggingFace Transformers is essential. (Resource: Andrej Karpathy's "Neural Networks: Zero to Hero")
- **Linux command line fluency** — you need to deeply understand what the commands you're replacing actually *do*

### Difficulty: LOW-MEDIUM

- The real difficulty is discipline — spending 3 weeks learning before building feels slow, but skipping this phase is the #1 reason freshers abandon OS projects.

---

## Phase 1 — Get xv6 Running and Understand It (Months 1-2)

### Step 1.1: Set up your dev environment

- Install QEMU (the emulator xv6 runs on)
- Clone the xv6-riscv repo (MIT's RISC-V version)
- Build and boot xv6 successfully
- Run basic commands inside xv6 (`ls`, `cat`, `echo`)

### Step 1.2: Read and trace the xv6 shell

- Read `sh.c` in xv6 — understand how it parses input and calls `exec()`
- Trace a command like `ls` from the shell input all the way to the syscall and back
- Draw the flow on paper: `user types command -> shell parses -> fork() -> exec() -> syscall -> kernel -> result`
- Understand the syscall table (`syscall.c`, `sysfile.c`, `sysproc.c`)

### Step 1.3: Modify the shell (your first real contribution)

- Add a trivial custom command to xv6 (e.g., `hello` prints "Hello from LinguaKernel")
- This proves you can modify, rebuild, and boot a changed kernel/shell

### Step 1.4: Write a simple REPL that replaces the default shell

- Write a new `nlshell.c` that becomes the default shell
- For now, it just reads input and echoes it back
- Later, this REPL will send input to your NL pipeline

```
                  +--------------------------------------------------+
                  |                  Your System                      |
                  |                                                    |
                  |   User types NL ──> nlshell.c (REPL)             |
                  |         |                                          |
                  |         v                                          |
                  |   [Phase 2: NL parser goes here]                  |
                  |         |                                          |
                  |         v                                          |
                  |   fork() + exec() ──> actual syscalls             |
                  |         |                                          |
                  |         v                                          |
                  |   xv6 kernel                                       |
                  +--------------------------------------------------+
```

### Difficulties you WILL face

| Problem | Why it happens | How to get past it |
|---|---|---|
| xv6 won't boot | QEMU version mismatch, wrong toolchain | Use the exact toolchain MIT recommends for xv6-riscv |
| C feels painful | Pointer bugs, segfaults, no helpful error messages | Use GDB with QEMU (`make qemu-gdb`), learn to set breakpoints |
| "I don't understand any of this kernel code" | xv6 is ~6000 lines but dense | Read the xv6 book chapter-by-chapter alongside the code, not separately |
| Scope creep — wanting to jump to the ML part | Excitement, impatience | This phase IS the foundation. Without it, nothing else works |

---

## Phase 2 — Design the DSL and Intent-to-Syscall Mapping (Months 2-4)

This is the brain of the project. You're designing a restricted intermediate language (DSL) that sits between natural language and raw syscalls.

### Step 2.1: Define the scope of supported intents

Start small. Pick 15-20 operations your shell will support:

```
Category         Example intents
─────────────────────────────────────────────────────
Filesystem       "show files here", "delete old logs", "how much space left"
Process mgmt     "what's running", "kill the thing using all my CPU"
Scheduling       "run this every night at 2am"
System info      "how long has this been on", "memory usage"
Networking       "is google reachable", "what ports are open"
```

### Step 2.2: Design the DSL grammar

Define a structured intermediate representation. Example:

```
NL: "what's eating my memory"
DSL: { action: "query", target: "processes", sort_by: "memory", limit: 5 }
Syscall: ps aux --sort=-%mem | head -5  (or equivalent xv6 calls)
```

The DSL should be:

- JSON-structured (easy for an LLM to output)
- Constrained to a fixed schema (prevents hallucinated dangerous commands)
- Mappable to a finite set of syscall sequences

### Step 2.3: Build the DSL-to-syscall compiler (in Python first)

- Write a Python script that takes a DSL JSON and outputs the exact syscall sequence
- Test it with hardcoded DSL inputs
- This is deterministic code, no ML here — just a mapping engine

### Step 2.4: Build a rule-based NL-to-DSL parser (no ML yet)

- Use keyword matching, regex, and simple heuristics to map NL to DSL
- "show files" -> `{ action: "list", target: "files" }`
- This gives you an end-to-end working pipeline before any ML is involved
- **This is critical** — you need a working baseline to compare your ML model against

### Difficulties you WILL face

| Problem | Why it happens | How to get past it |
|---|---|---|
| DSL design paralysis | Infinite ways to design it, no "right" answer | Start with 10 commands. You can always extend the schema later |
| Ambiguity in NL | "delete this" — delete what? | Define a context model (current directory, last command, etc.) |
| xv6 has very few syscalls | It's a teaching OS, not Linux | You'll likely need to add custom syscalls or work at a higher abstraction (user-space utilities) |
| Connecting Python to xv6 | xv6 doesn't run Python | This is a BIG architectural decision — see Phase 3 |

---

## Phase 3 — Bridge the NL Pipeline to the OS (Months 4-6)

This is the hardest architectural decision of the project. xv6 can't run Python or an LLM. You have two paths:

### Option A: Split architecture (RECOMMENDED for freshers)

```mermaid
flowchart LR
    subgraph host ["Host Machine (Linux/Mac)"]
        NL_REPL["NL Input REPL"]
        LLM["LLM / NL Parser"]
        DSL_Compiler["DSL-to-Syscall Compiler"]
    end
    subgraph qemu ["QEMU (xv6)"]
        Shell["nlshell.c"]
        Kernel["xv6 Kernel"]
    end
    NL_REPL -->|"raw text"| LLM
    LLM -->|"DSL JSON"| DSL_Compiler
    DSL_Compiler -->|"syscall commands via serial/pipe"| Shell
    Shell -->|"executes"| Kernel
    Kernel -->|"result"| Shell
    Shell -->|"result back"| NL_REPL
```

- The NL parsing and LLM run on the host machine
- Commands are sent to xv6 over a serial/pipe connection to QEMU
- Results come back the same way
- **This is practical and demo-able**

### Option B: Ditch xv6, build on Linux directly

- Replace xv6 with a minimal Linux environment (Alpine in a container)
- Your NL shell replaces bash as the default shell
- You lose the "I built on a microkernel" angle but gain access to real syscalls, Python, networking
- **Easier to build, slightly less impressive, but still very strong**

### Step 3.1: Choose your architecture (A or B)

### Step 3.2: Build the communication bridge

- For Option A: serial port communication between host and QEMU
- For Option B: your Python REPL directly calls `os.system()` / `subprocess`

### Step 3.3: Get end-to-end working

- Type NL -> get DSL -> get syscall -> execute on OS -> return result
- Even if the NL parser is rule-based, this is a HUGE milestone

### Difficulties you WILL face

| Problem | Why it happens | How to get past it |
|---|---|---|
| Serial communication with QEMU is flaky | Buffering, encoding, timing issues | Use virtio-serial or a shared file-based approach instead |
| "Should I abandon xv6?" | You realize xv6 is very limited | Option B is completely valid. Recruiters care about the NL-to-syscall pipeline, not which kernel you used |
| End-to-end integration bugs | Many moving parts, hard to debug | Build each piece with its own test harness first |

---

## Phase 4 — Synthetic Dataset Generation (Months 5-7)

No existing dataset maps natural language to OS commands in your DSL format. You build one. **This alone is a publishable contribution.**

### Step 4.1: Define your data format

```json
{
  "nl_input": "what's using all my disk space",
  "intent": "query_disk_usage",
  "dsl": { "action": "query", "target": "disk", "sort_by": "size", "limit": 10 },
  "syscall": "du -sh * | sort -rh | head -10"
}
```

### Step 4.2: Seed with manual examples (100-200)

- Write these by hand for each of your 15-20 supported intents
- Include variations: formal, casual, misspelled, vague

### Step 4.3: Use an LLM to augment (scale to 5,000-10,000)

- Prompt GPT-4 / Claude to generate paraphrases of your seed examples
- Use structured prompting to ensure output matches your DSL schema
- Filter and validate programmatically (does the DSL parse? does the syscall execute?)

### Step 4.4: Add adversarial / edge cases

- Ambiguous inputs: "delete everything" (should trigger a safety warning)
- Out-of-scope inputs: "write me a poem" (should be rejected gracefully)
- Multi-step intents: "find large files and delete them" (chained actions)

### Difficulties you WILL face

| Problem | Why it happens | How to get past it |
|---|---|---|
| LLM-generated data has subtle errors | Hallucinated syscalls, wrong DSL fields | Build a validator that checks every generated example against your schema |
| Distribution is unbalanced | 500 examples for "list files", 20 for "check network" | Track counts per intent, resample |
| "Is 5,000 examples enough?" | Uncertainty about dataset size | For a fine-tuned small model on a constrained task, 3K-10K high-quality examples is solid |
| Data quality > quantity | Tempting to just generate 50K noisy examples | Spend time on validation. 5K clean examples beat 50K noisy ones |

---

## Phase 5 — Fine-Tune the LLM (Months 7-9)

### Step 5.1: Choose your base model

- **Recommended**: Mistral 7B, Phi-3 Mini (3.8B), or Llama 3 8B
- Smaller models are fine — your task is constrained (NL -> fixed DSL schema)
- You will use **LoRA / QLoRA** fine-tuning (not full fine-tuning — too expensive)

### Step 5.2: Set up training infrastructure

- You'll need a GPU. Options:
  - Google Colab Pro ($10/month, T4/A100 access)
  - Kaggle (free P100 GPUs, 30 hrs/week)
  - Lambda Labs / RunPod (pay-per-hour cloud GPUs)
- Use HuggingFace Transformers + PEFT library for LoRA

### Step 5.3: Format training data for instruction tuning

```
<|system|> You are a syscall compiler. Convert natural language to a structured DSL.
<|user|> what's eating my memory
<|assistant|> {"action":"query","target":"processes","sort_by":"memory","limit":5}
```

### Step 5.4: Train and evaluate

- Train with LoRA (rank 16-64, learning rate ~2e-4, 3-5 epochs)
- Evaluation metrics:
  - **Exact match accuracy**: does the DSL output exactly match the ground truth?
  - **Schema validity rate**: does the output parse as valid DSL?
  - **Intent accuracy**: even if DSL is slightly different, is the intent correct?
- Compare against your rule-based baseline from Phase 2

### Step 5.5: Integrate the fine-tuned model into the pipeline

- Replace the rule-based parser with model inference
- Use `vllm` or `llama.cpp` for fast local inference
- Measure latency — the shell should feel responsive (under 2 seconds per command)

### Difficulties you WILL face

| Problem | Why it happens | How to get past it |
|---|---|---|
| GPU access | Fine-tuning needs at least 16GB VRAM | QLoRA on Colab/Kaggle works on free-tier GPUs with 4-bit quantization |
| Model outputs invalid JSON | LLMs don't always respect structure | Use constrained decoding (e.g., `outlines` library) to force valid JSON output |
| Overfitting on small dataset | 5K examples is not a lot | Use dropout, early stopping, and hold out 15% for validation |
| "My model is worse than the regex parser" | Common with small datasets or bad hyperparams | This is normal early on. Iterate on data quality first, then hyperparams |
| Training takes forever / crashes | OOM errors, CUDA issues | Use gradient checkpointing, reduce batch size, use 4-bit QLoRA |

---

## Phase 6 — Sandboxed Execution and Safety (Months 8-10)

This is what separates your project from a "dangerous bash wrapper."

### Step 6.1: Build the approval/rejection loop

- Before executing any syscall, display the proposed action to the user:

```
You: "clean up old logs"
LinguaKernel: I'll run: rm /var/log/*.log.old (removes 12 files, ~340MB)
[approve / reject / modify]
```

### Step 6.2: Classify command risk levels

- **Safe** (read-only): list files, check disk, show processes -> auto-execute
- **Moderate** (state-changing): create/move files, install packages -> ask once
- **Dangerous** (destructive): delete files, kill processes, modify permissions -> require explicit approval + confirmation

### Step 6.3: Build the undo graph (Intent Graph Memory)

- Log every executed action with:
  - What was done (the syscall)
  - Why it was done (the original NL intent)
  - What changed (before/after state snapshot)
  - Timestamp
- Allow "undo last thing" as a first-class command
- This is a DAG (directed acyclic graph) stored in memory/file

### Difficulties you WILL face

| Problem | Why it happens | How to get past it |
|---|---|---|
| Not all commands are reversible | `rm` has no undo, `kill` can't resurrect a process | For destructive ops, snapshot state before executing (e.g., copy file before deleting) |
| State snapshots are expensive | Can't snapshot entire filesystem for every command | Only snapshot affected files/directories, use copy-on-write where possible |
| Risk classification is hard | "delete temporary files" — is that safe or dangerous? | Start conservative (everything is "moderate"), tune down over time |

---

## Phase 7 — Self-Describing System State (Months 10-12)

### Step 7.1: Build system state collectors

- Gather: running processes, disk usage, scheduled tasks, recent actions, network status
- Store as structured data (JSON)

### Step 7.2: Build the NL state describer

- Feed structured state data to your model with a "describe" prompt
- Output: "Your system is running 4 processes. One scheduled task (log cleanup) failed 3 hours ago. Disk is 73% full, mostly from /data/models."

### Step 7.3: Enable conversational context

- "What failed?" -> knows you're referring to the failed task it just mentioned
- This requires a simple context window (last 5-10 exchanges)

---

## Phase 8 — Polish, Demo, and Write-Up (Months 12-18)

### Step 8.1: Build a demo

- Record a 3-5 minute video showing end-to-end usage
- Show: NL input -> plan display -> approval -> execution -> undo -> system description
- This video IS your resume item

### Step 8.2: Write a technical blog post / paper

- Sections: motivation, architecture, DSL design, dataset, model, evaluation, future work
- Post on your blog, arXiv (if rigorous enough), or Medium
- This is what recruiters and interviewers will read

### Step 8.3: Open source it

- Clean README, architecture diagram, setup instructions
- GitHub repo with CI, clear commit history

---

## Honest Difficulty Summary Across the Entire Project

```mermaid
flowchart TD
    subgraph difficulty ["Difficulty Map"]
        P1["Phase 1: xv6 Setup\n(MEDIUM)"]
        P2["Phase 2: DSL Design\n(MEDIUM-HIGH)"]
        P3["Phase 3: Bridge Architecture\n(HIGH - hardest decisions)"]
        P4["Phase 4: Dataset Generation\n(MEDIUM)"]
        P5["Phase 5: Model Fine-Tuning\n(HIGH - most debugging)"]
        P6["Phase 6: Sandboxing + Safety\n(MEDIUM-HIGH)"]
        P7["Phase 7: Self-Describing State\n(MEDIUM)"]
        P8["Phase 8: Polish + Demo\n(LOW-MEDIUM)"]
    end
    P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> P7 --> P8
```

### The 5 Biggest Risks for a Fresher

1. **Getting stuck on xv6 for months** — Set a hard deadline. If xv6 isn't working by month 2, switch to Option B (Linux-based). The NL pipeline is the star, not the kernel.
2. **Never reaching the ML part** — The systems work (Phases 1-3) can consume all your time. Timebox it. A working rule-based pipeline on Linux is better than an incomplete xv6 setup.
3. **GPU access for training** — Budget $10-30/month for Colab Pro or use Kaggle's free GPUs. Don't let infrastructure block you.
4. **Perfectionism on DSL design** — Your DSL will change. Ship v1 with 10 commands, iterate. Don't design for 200 commands upfront.
5. **Working in isolation** — Post progress on Twitter/LinkedIn monthly. Write short blog posts per phase. This builds your portfolio AND forces clarity in your thinking.

---

## Recommended Weekly Time Commitment

- **15-20 hours/week** if you're also studying/working
- **25-30 hours/week** if this is your primary focus
- Block dedicated "deep work" sessions (3-4 hour chunks) — OS and ML work requires sustained focus
