# Complete Guide to Running Local LLMs with Ollama (2025)

> Stop paying for AI APIs. Run powerful language models on your own machine for FREE.

---

## Table of Contents

1. [What Are Local LLMs?](#what-are-local-llms)
2. [What is Ollama?](#what-is-ollama)
3. [Why Use Local LLMs?](#why-use-local-llms)
4. [Installation Guide](#installation-guide)
5. [Understanding Model Sizes & Requirements](#understanding-model-sizes--requirements)
6. [Popular Models Comparison](#popular-models-comparison)
7. [Getting Started with Ollama](#getting-started-with-ollama)
8. [Replace Cursor with Continue Extension](#replace-cursor-with-continue-extension)
9. [Practical Usage Examples](#practical-usage-examples)
10. [Troubleshooting](#troubleshooting)
11. [Advanced Configuration](#advanced-configuration)

---

## What Are Local LLMs?

**Local Large Language Models (LLMs)** are AI models that run entirely on your own computer instead of relying on cloud services like OpenAI, Claude, or Google's APIs.

### Key Characteristics:

- **Offline Operation**: Work without internet connection
- **Data Privacy**: Your code and data never leave your machine
- **No Subscription Fees**: Free to use after initial setup
- **Customizable**: Full control over model parameters
- **GDPR Compliant**: Perfect for sensitive enterprise work

### Common Use Cases:

- Code completion and generation
- Chat-based coding assistance
- Documentation generation
- Code refactoring and optimization
- Learning programming concepts
- Building AI applications

---

## What is Ollama?

**Ollama** is an open-source tool that makes running LLMs on your local machine incredibly simple. Think of it as Docker for AI models.

### Key Features:

✅ **One-Command Installation**: Get started in seconds
✅ **Model Management**: Easy pulling, updating, and switching between models
✅ **API Server**: Built-in HTTP API on `localhost:11434`
✅ **GPU Acceleration**: Automatic detection and use of NVIDIA/AMD GPUs
✅ **Quantization Support**: Runs models efficiently with reduced memory
✅ **Cross-Platform**: macOS, Windows (with WSL), and Linux support

### How It Works:

```
You → Ollama → Local Model → Response
     (API)      (on disk)
```

No external API calls, no data transmission, no monthly fees.

---

## Why Use Local LLMs?

### 1. **Cost Savings**

| Service | Monthly Cost |
|---------|-------------|
| Cursor Pro | $20/month |
| GitHub Copilot | $10/month |
| ChatGPT Plus | $20/month |
| **Ollama** | **$0** |

**Annual savings: $600+**

### 2. **Privacy & Security**

- Code stays on your machine
- No telemetry or data collection
- Perfect for proprietary projects
- GDPR/HIPAA compliant

### 3. **No Rate Limits**

- Unlimited requests
- No throttling
- No "usage exceeded" errors

### 4. **Offline Capability**

- Work on flights
- Remote areas with poor internet
- Network outages won't stop you

### 5. **Learning & Experimentation**

- Test different models
- Customize prompts freely
- Build AI applications without API costs

---

## Installation Guide

### macOS

**Option 1: Direct Download**
```bash
# Download from ollama.com
# Double-click installer and follow prompts
```

**Option 2: Homebrew**
```bash
brew install --cask ollama
```

### Windows

**Requirements**: Windows 10/11 with WSL2 enabled

```bash
# Download installer from ollama.com
# Run installer
# Ensure NVIDIA/AMD drivers are updated for GPU support
```

### Linux

**One-line install (Ubuntu/Debian/Fedora/RHEL):**

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

**Manual install:**

```bash
# Download binary
curl -L https://ollama.com/download/ollama-linux-amd64 -o ollama
chmod +x ollama
sudo mv ollama /usr/local/bin/
```

### Verify Installation

```bash
ollama --version
# Should output: ollama version 0.x.x

ollama serve
# Server starts on http://localhost:11434
```

**Note**: Ollama usually starts automatically as a background service after installation.

---

## Understanding Model Sizes & Requirements

### Rule of Thumb: Memory Requirements

**Formula**: 1 billion parameters ≈ 1-1.5 GB RAM/VRAM

| Model Size | Quantization | RAM Needed | VRAM (GPU) | Best For |
|-----------|--------------|------------|-----------|----------|
| 1.5B | Q4_0 | 2-3 GB | 2 GB | Low-end hardware |
| 3B | Q4_0 | 4 GB | 4 GB | Basic tasks |
| 7B-8B | Q4_0 | 6-8 GB | 6-8 GB | **Recommended for most users** |
| 13B-14B | Q4_0 | 10-12 GB | 12-16 GB | Power users |
| 32B | Q4_0 | 20-24 GB | 24 GB | High-end systems |
| 70B | Q4_0 | 40-50 GB | 48 GB | Workstation/Server |

### Quantization Explained

Quantization reduces model size while maintaining quality:

- **Q4_0**: 4-bit quantization, smallest size, fast (recommended)
- **Q5_0**: 5-bit, better quality, slightly larger
- **Q8_0**: 8-bit, best quality, larger size
- **fp16**: Full precision, massive size, usually unnecessary

**Example**: `llama3:8b` vs `llama3:8b-q4_0`
- Full model: ~16 GB
- Q4_0: ~4.7 GB (3x smaller, minimal quality loss)

### Hardware Recommendations

**Minimum Setup (Budget)**
- CPU: Modern quad-core (Intel i5/AMD Ryzen 5)
- RAM: 8 GB
- Model: 3B-7B with Q4_0
- Speed: Slow but usable

**Recommended Setup (Sweet Spot)**
- CPU: 6-8 cores
- RAM: 16 GB
- GPU: 8 GB VRAM (NVIDIA GTX 1070/RTX 3060, AMD RX 6600)
- Model: 7B-13B with Q4_0
- Speed: Excellent for coding

**Enthusiast Setup**
- RAM: 32 GB+
- GPU: 16-24 GB VRAM (RTX 4090, A6000)
- Model: 32B-70B
- Speed: Professional-grade performance

---

## Popular Models Comparison

### Best Models for Coding (2025)

| Model | Size | Strengths | Best Use Case |
|-------|------|-----------|---------------|
| **qwen2.5-coder** | 7B | Code completion, multiple languages | Tab autocomplete, inline edits |
| **deepseek-coder-v2** | 16B | Advanced reasoning, refactoring | Complex refactoring tasks |
| **deepseek-r1** | 8B-70B | Reasoning, problem-solving | Architecture decisions |
| **codestral** | 22B | Code generation, multilingual | Full file generation |
| **starcoder2** | 15B | Fast, efficient coding | Quick completions |

### Best General-Purpose Models

| Model | Size | Strengths | Best Use Case |
|-------|------|-----------|---------------|
| **llama3.2** | 3B-70B | Balanced, fast, accurate | General chat, docs |
| **mistral** | 7B | Efficient, good reasoning | Low VRAM systems |
| **gemma2** | 9B-27B | Google-backed, versatile | Mixed workloads |
| **phi3** | 3.8B | Small but powerful | Resource-constrained systems |

### Specialized Models

| Model | Size | Purpose |
|-------|------|---------|
| **llama3.2-vision** | 11B-90B | Image understanding |
| **nomic-embed-text** | 137M | Text embeddings/RAG |
| **all-minilm** | 23M | Fast embeddings |

---

## Getting Started with Ollama

### Step 1: Pull Your First Model

```bash
# Recommended starter (fast, balanced)
ollama pull llama3.2:3b

# For coding
ollama pull qwen2.5-coder:7b

# For general use
ollama pull mistral:7b

# For advanced coding
ollama pull deepseek-r1:8b
```

**Download times**: 3B model (~2 GB) = 2-5 minutes on average broadband

### Step 2: Run Interactively

```bash
ollama run llama3.2:3b
```

**Example conversation:**

```
>>> Write a Python function to calculate factorial

def factorial(n):
    if n == 0 or n == 1:
        return 1
    return n * factorial(n - 1)

>>> Explain how binary search works

Binary search is an efficient algorithm for finding a target value
in a sorted array...

>>> /bye
```

**Useful commands in chat mode:**
- `/bye`: Exit chat
- `/clear`: Clear conversation
- `/set parameter value`: Adjust settings

### Step 3: Use via API

**HTTP API** (runs on port 11434):

```bash
curl http://localhost:11434/api/generate \
  -d '{
    "model": "llama3.2:3b",
    "prompt": "Explain recursion in one sentence"
  }'
```

**Python example:**

```python
import requests
import json

response = requests.post(
    "http://localhost:11434/api/generate",
    json={
        "model": "qwen2.5-coder:7b",
        "prompt": "Write a FastAPI endpoint for user authentication",
        "stream": False
    }
)

print(response.json()["response"])
```

### Step 4: Manage Models

```bash
# List installed models
ollama list

# Remove a model
ollama rm llama3.2:3b

# Update a model
ollama pull llama3.2:3b

# Show model details
ollama show llama3.2:3b

# Check running models
ollama ps
```

---

## Replace Cursor with Continue Extension

### Why Continue + Ollama vs Cursor?

| Feature | Cursor Pro | Continue + Ollama |
|---------|-----------|-------------------|
| **Cost** | $20/month | **FREE** |
| **Privacy** | Cloud-based | **100% local** |
| **Offline** | ❌ No | ✅ Yes |
| **Customization** | Limited | **Full control** |
| **Rate Limits** | Yes | **Unlimited** |
| **Models** | Fixed | **Any model** |

**Verdict**: Continue + Ollama is unbeatable for privacy, cost, and control.

---

### Installation: VS Code + Continue

#### Step 1: Install Continue Extension

1. Open VS Code
2. Go to Extensions (`Cmd+Shift+X` / `Ctrl+Shift+X`)
3. Search for "**Continue**"
4. Install the extension by Continue Dev
5. Restart VS Code

#### Step 2: Configure Continue for Ollama

**Location**: `.continue/config.json` (in your home directory or project root)

**Complete configuration:**

```json
{
  "models": [
    {
      "title": "Qwen 2.5 Coder 7B (Local)",
      "provider": "ollama",
      "model": "qwen2.5-coder:7b",
      "apiBase": "http://localhost:11434"
    },
    {
      "title": "DeepSeek R1 8B (Local)",
      "provider": "ollama",
      "model": "deepseek-r1:8b",
      "apiBase": "http://localhost:11434"
    },
    {
      "title": "Llama 3.2 3B (Local)",
      "provider": "ollama",
      "model": "llama3.2:3b",
      "apiBase": "http://localhost:11434"
    }
  ],
  "tabAutocompleteModel": {
    "title": "Qwen Coder Autocomplete",
    "provider": "ollama",
    "model": "qwen2.5-coder:7b",
    "apiBase": "http://localhost:11434"
  },
  "embeddingsProvider": {
    "provider": "ollama",
    "model": "nomic-embed-text",
    "apiBase": "http://localhost:11434"
  }
}
```

#### Advanced Configuration (config.yaml)

**For power users**: Continue also supports a more powerful `config.yaml` format with role-based models, tool use, and fine-grained control.

**Location**: `.continue/config.yaml`

**Complete example:**

```yaml
name: Anshuman's Local Assistant
version: 0.0.1
schema: v1

models:
  # 🔵 Primary chat + agent (tool-use enabled so Agent Mode works)
  - name: Qwen2.5 Coder 7B (Chat/Agent)
    provider: ollama
    model: qwen2.5-coder:7b
    roles: [chat, edit]   # edit as a fallback too
    capabilities: [tool_use]  # ensure function calling for Agent Mode
    chatOptions:
      baseSystemMessage: "You are a helpful coding assistant. Prefer concise, actionable answers with code."
    defaultCompletionOptions:
      temperature: 0.2
      maxTokens: 2048

  # 🟢 Fast general chat (nice fallback)
  - name: Llama 3.1 (Chat)
    provider: ollama
    model: llama3.1:latest
    roles: [chat, edit]
    capabilities: [tool_use]   # Llama 3.1 tool calling is supported via Continue
    defaultCompletionOptions:
      temperature: 0.2
      maxTokens: 2048
    promptTemplates:
      chat: llama3             # good formatting for Llama-family chats

  # 🟠 Editing-only model (snappy, code-focused)
  - name: Mistral 7B (Edit)
    provider: ollama
    model: mistral:7b
    roles: [edit]
    defaultCompletionOptions:
      temperature: 0.1
      maxTokens: 1200

  # 🟣 Autocomplete (tab completions). Qwen Coder works well here.
  - name: Qwen2.5 Coder 7B (Autocomplete)
    provider: ollama
    model: qwen2.5-coder:7b
    roles: [autocomplete]
    autocompleteOptions:
      disable: false
      maxPromptTokens: 1024
      debounceDelay: 200
      modelTimeout: 200
      maxSuffixPercentage: 0.2
      prefixPercentage: 0.3
      onlyMyCode: true

  # 🔵 Alternative "reasoning" chat (optional switcher in the UI)
  - name: DeepSeek R1 8B (Alt Chat)
    provider: ollama
    model: deepseek-r1:8b
    roles: [chat]
    defaultCompletionOptions:
      temperature: 0.2
      maxTokens: 2048

  # 🧠 GPT-OSS 20B (optional heavyweight)
  - name: GPT-OSS 20B (Alt Chat)
    provider: ollama
    model: gpt-oss:20b
    roles: [chat]
    defaultCompletionOptions:
      temperature: 0.2
      maxTokens: 2048

  # 🧩 Small/light chat fallback
  - name: Gemma 3 4B (Alt Chat)
    provider: ollama
    model: gemma3:4b
    roles: [chat]
    defaultCompletionOptions:
      temperature: 0.2
      maxTokens: 1024

  # 🔎 Embeddings for local vector ops (if/when Continue uses them)
  - name: Nomic Embed Text
    provider: ollama
    model: nomic-embed-text:latest
    roles: [embed]

context:
  - provider: file
  - provider: code
  - provider: diff
  - provider: terminal
  - provider: web
```

**What this config does:**

| Model | Role | Purpose |
|-------|------|---------|
| Qwen 2.5 Coder 7B | Chat/Agent/Autocomplete | Primary workhorse with tool use |
| Llama 3.1 | Chat/Edit | Fast general fallback |
| Mistral 7B | Edit | Quick inline edits |
| DeepSeek R1 8B | Chat | Advanced reasoning |
| GPT-OSS 20B | Chat | Heavy tasks (if you have VRAM) |
| Gemma 3 4B | Chat | Lightweight fallback |
| Nomic Embed | Embeddings | Codebase context/RAG |

**Key features:**
- **Roles**: Automatically use different models for chat/edit/autocomplete
- **Tool use**: Enables Agent Mode with function calling
- **Temperature**: Lower (0.1-0.2) for code, higher (0.7-1.0) for creative tasks
- **Context providers**: File, code, diff, terminal, web integration

**To use**: Save as `config.yaml` instead of `config.json`. Continue will auto-detect and use it.

---

#### Step 3: Verify Setup

1. Open Continue sidebar (usually on the left)
2. Check dropdown menu for your models
3. Test with a simple prompt: "Hello, are you working?"

---

### Continue Features & Shortcuts

#### 1. **Inline Code Editing**

**Shortcut**: `Cmd+I` / `Ctrl+I`

- Select code
- Press shortcut
- Type instruction: "Add error handling"
- Accept or reject changes

#### 2. **Chat with Code**

**Shortcut**: `Cmd+L` / `Ctrl+L`

Ask questions about your codebase:
```
"Where is user authentication handled?"
"Explain how the database connection works"
"Find all API endpoints"
```

#### 3. **Slash Commands**

Type `/` in Continue chat:

- `/edit`: Transform selected code
- `/comment`: Add documentation
- `/fix`: Fix bugs in selection
- `/test`: Generate unit tests
- `/cmd`: Generate shell commands

**Example workflow:**

```
1. Select function
2. Type: /test
3. AI generates unit tests
4. Accept into new file
```

#### 4. **Tab Autocomplete**

Works like GitHub Copilot:
- Start typing
- Suggestions appear in gray
- Press `Tab` to accept

**Pro tip**: Use a coding-specialized model (Qwen-Coder, DeepSeek-Coder) for better completions.

#### 5. **Codebase Context (RAG)**

Continue indexes your project automatically:

```
Ask: "How does authentication work in this project?"

Continue searches your files and provides context-aware answers.
```

**First time**: It will download embeddings model (~100MB)

---

### Optimal Model Strategy

**Best practice**: Use different models for different tasks

```json
{
  "models": [
    {
      "title": "Fast Coder (autocomplete)",
      "model": "qwen2.5-coder:7b"
    },
    {
      "title": "Reasoning (architecture)",
      "model": "deepseek-r1:14b"
    },
    {
      "title": "General (chat/docs)",
      "model": "llama3.2:3b"
    }
  ]
}
```

**Switch models** based on task complexity.

---

## Practical Usage Examples

### Example 1: Code Generation

**Prompt in Continue chat:**
```
Create a FastAPI endpoint for user registration with:
- Email validation
- Password hashing (bcrypt)
- JWT token generation
- SQLAlchemy model
```

**Model**: `deepseek-coder-v2:16b`

**Result**: Complete, production-ready code with imports, error handling, and validation.

---

### Example 2: Refactoring

**Select messy code**, then use `/edit`:

```
Refactor this to use async/await and add proper error handling
```

**Model**: `qwen2.5-coder:7b`

**Result**: Clean, modern code with try-catch blocks and async patterns.

---

### Example 3: Documentation

**Select function**, use `/comment`:

```
Add comprehensive docstring with parameters, return types, and examples
```

**Model**: `llama3.2:3b` (faster for simple tasks)

**Result**: Proper docstrings with examples.

---

### Example 4: Bug Fixing

**Select buggy code**, use `/fix`:

```python
# Buggy code
def divide(a, b):
    return a / b
```

**Prompt**: Fix this function

**Result**:
```python
def divide(a: float, b: float) -> float:
    """Safely divide two numbers.

    Raises:
        ValueError: If divisor is zero
    """
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b
```

---

### Example 5: Learning/Explanation

**Right-click code** → "Explain with Continue"

```python
@lru_cache(maxsize=128)
def fibonacci(n):
    if n < 2:
        return n
    return fibonacci(n-1) + fibonacci(n-2)
```

**AI Explanation**:
```
This function calculates Fibonacci numbers using:
1. Memoization via @lru_cache to avoid recalculation
2. Recursive approach with base case (n < 2)
3. Cache size of 128 recent results

Time complexity: O(n) with cache, O(2^n) without
```

---

## Troubleshooting

### Model Not Found

**Error**: `Error: model 'llama3:8b' not found`

**Fix**:
```bash
# Check exact name in library
ollama list

# Pull the correct model
ollama pull llama3.2:3b

# Check available tags
ollama.com/library/llama3.2
```

---

### Out of Memory (OOM)

**Error**: System freezes or crashes during model loading

**Fix 1**: Use smaller model
```bash
ollama pull llama3.2:3b  # Instead of 70b
```

**Fix 2**: Use more aggressive quantization
```bash
ollama pull llama3.2:3b-q4_0  # Instead of q8_0
```

**Fix 3**: Close other applications
```bash
# Check memory usage
htop  # Linux/Mac
taskmgr  # Windows

# Free up RAM before running
```

---

### Slow Performance

**Issue**: Model takes 30+ seconds to respond

**Fix 1**: Check if GPU is being used
```bash
# NVIDIA
nvidia-smi

# AMD
rocm-smi

# If not detected, reinstall GPU drivers
```

**Fix 2**: Use smaller/faster model
```bash
# Faster alternatives
ollama pull phi3:3.8b        # vs llama3.2:70b
ollama pull mistral:7b       # vs llama3.2:70b
```

**Fix 3**: Adjust temperature/context
```json
{
  "model": "llama3.2:3b",
  "options": {
    "num_ctx": 2048,  // Reduce from 4096
    "num_predict": 512  // Limit response length
  }
}
```

---

### Continue Not Connecting

**Error**: "Failed to connect to Ollama"

**Fix 1**: Verify Ollama is running
```bash
curl http://localhost:11434/api/tags

# Should return list of models
# If error, start Ollama:
ollama serve
```

**Fix 2**: Check config.json
```json
{
  "apiBase": "http://localhost:11434"  // NOT https
}
```

**Fix 3**: Firewall/antivirus blocking port 11434
```bash
# Temporarily disable and test
# Or allow port 11434 in firewall settings
```

---

### Windows GPU Not Working

**Issue**: Ollama using CPU despite having NVIDIA GPU

**Fix**:
1. Update NVIDIA drivers: https://www.nvidia.com/download/index.aspx
2. Ensure CUDA is installed
3. Restart Ollama service
4. Check with:
```bash
nvidia-smi
# Should show GPU usage when model runs
```

---

### Context Too Long

**Error**: "Context length exceeded"

**Fix**: Reduce input or use long-context model
```bash
# Long-context variants
ollama pull llama3.2:3b-instruct-128k

# Or reduce context in config
{
  "options": {
    "num_ctx": 2048  // Default is 4096
  }
}
```

---

## Advanced Configuration

### Custom Model Parameters

Create a `Modelfile`:

```dockerfile
FROM llama3.2:3b

# Set temperature (creativity)
PARAMETER temperature 0.7

# Set context window
PARAMETER num_ctx 4096

# Set top-p sampling
PARAMETER top_p 0.9

# Custom system prompt
SYSTEM You are an expert Python developer specializing in FastAPI and async programming.
```

**Load custom model:**
```bash
ollama create my-python-expert -f Modelfile
ollama run my-python-expert
```

---

### API Integration Examples

#### JavaScript/Node.js

```javascript
const axios = require('axios');

async function askOllama(prompt) {
  const response = await axios.post('http://localhost:11434/api/generate', {
    model: 'llama3.2:3b',
    prompt: prompt,
    stream: false
  });
  return response.data.response;
}

askOllama('Explain async/await in JavaScript').then(console.log);
```

#### Python (Streaming)

```python
import requests
import json

def chat_stream(prompt):
    response = requests.post(
        'http://localhost:11434/api/generate',
        json={'model': 'llama3.2:3b', 'prompt': prompt},
        stream=True
    )

    for line in response.iter_lines():
        if line:
            chunk = json.loads(line)
            print(chunk['response'], end='', flush=True)

chat_stream("Write a Python decorator for timing functions")
```

---

### Running Multiple Models Simultaneously

**Keep models loaded in memory:**

```bash
# Terminal 1
ollama run llama3.2:3b

# Terminal 2 (new session)
ollama run qwen2.5-coder:7b

# Both remain in memory for fast switching
```

**Check loaded models:**
```bash
ollama ps
```

---

### Environment Variables

```bash
# Set model storage location
export OLLAMA_MODELS=/path/to/models

# Set number of parallel requests
export OLLAMA_NUM_PARALLEL=4

# Set max loaded models
export OLLAMA_MAX_LOADED_MODELS=2

# Restart Ollama for changes to take effect
```

---

## Quick Reference Card

### Essential Commands

```bash
# Pull model
ollama pull <model>:<tag>

# Run interactive chat
ollama run <model>

# List models
ollama list

# Remove model
ollama rm <model>

# Show model info
ollama show <model>

# Check running models
ollama ps

# Stop Ollama server
ollama stop
```

### Model Naming Convention

```
model-name:size-variant-quantization

Examples:
llama3.2:3b          # 3 billion params, default quant
llama3.2:70b-q4_0    # 70B with Q4 quantization
qwen2.5-coder:7b-instruct  # 7B instruction-tuned
```

### Keyboard Shortcuts (Continue)

| Action | Shortcut |
|--------|----------|
| Inline edit | `Cmd/Ctrl + I` |
| Open chat | `Cmd/Ctrl + L` |
| Accept suggestion | `Tab` |
| Reject suggestion | `Esc` |

---

## Recommended Workflows

### Workflow 1: Daily Coding (8GB VRAM)

1. **Pull models:**
```bash
ollama pull qwen2.5-coder:7b  # Main coding
ollama pull llama3.2:3b       # Quick questions
```

2. **Configure Continue:**
- Autocomplete: `qwen2.5-coder:7b`
- Chat: `llama3.2:3b` (faster)

3. **Usage:**
- Let autocomplete handle simple completions
- Use chat for explanations and documentation
- Switch to Qwen for complex refactoring

---

### Workflow 2: Power User (16GB+ VRAM)

1. **Pull models:**
```bash
ollama pull deepseek-r1:14b      # Advanced reasoning
ollama pull qwen2.5-coder:7b     # Fast coding
ollama pull nomic-embed-text      # Embeddings
```

2. **Configure Continue:**
- Autocomplete: `qwen2.5-coder:7b`
- Chat/Architecture: `deepseek-r1:14b`
- Embeddings: `nomic-embed-text`

3. **Usage:**
- Autocomplete for day-to-day
- DeepSeek R1 for architectural decisions
- Full codebase context with RAG

---

### Workflow 3: Budget Setup (CPU Only, 8GB RAM)

1. **Pull models:**
```bash
ollama pull phi3:3.8b         # Small, efficient
ollama pull llama3.2:3b-q4_0  # Heavily quantized
```

2. **Configure Continue:**
- Use only one model at a time
- Disable autocomplete (too slow on CPU)
- Use chat-only mode

3. **Usage:**
- Ask questions in chat
- Generate code snippets
- Avoid large context windows

---

## FAQ

**Q: Can I use Ollama with other IDEs?**
A: Yes! Continue also supports JetBrains IDEs (PyCharm, IntelliJ, etc.). There are also plugins for Neovim, Emacs, and Sublime.

**Q: Does this work offline?**
A: Yes, 100%. After downloading models, no internet needed.

**Q: How do I update Ollama?**
A: Rerun the installer or `brew upgrade ollama` on macOS.

**Q: Can I fine-tune models?**
A: Ollama doesn't support fine-tuning directly, but you can import custom GGUF models.

**Q: What's the best model for beginners?**
A: Start with `llama3.2:3b` or `phi3:3.8b` - small, fast, and capable.

**Q: Do I need a GPU?**
A: No, but it's highly recommended for better speed. CPU works but is slower.

**Q: How much electricity does this use?**
A: Depends on hardware. GPU: ~100-300W during inference. CPU: ~50-150W. Still cheaper than API costs over time.

**Q: Can I use this for production applications?**
A: Yes, but ensure you have adequate hardware and consider response latency requirements.

**Q: Are there legal restrictions?**
A: Check each model's license. Most are open-source (Apache 2.0, MIT, etc.) but some have restrictions on commercial use.

---

## Resources & Links

- **Ollama Official**: https://ollama.com
- **Ollama GitHub**: https://github.com/ollama/ollama
- **Model Library**: https://ollama.com/library
- **Continue Extension**: https://continue.dev
- **Continue Docs**: https://docs.continue.dev

---

## YouTube Optimization Guide

### Recommended Title Options (SEO-Optimized)

**Option 1 (Click-focused):**
```
Run AI Models FREE on Your PC - Replace Cursor & Save $240/Year! (Ollama 2025)
```

**Option 2 (Search-optimized):**
```
Free Local LLMs Tutorial: Ollama + Continue Extension (Replace Cursor AI in 2025)
```

**Option 3 (Balanced):**
```
Stop Paying for AI! Run Local LLMs FREE with Ollama (Cursor Alternative 2025)
```

**Option 4 (Direct benefit):**
```
Replace Cursor with FREE Local AI - Complete Ollama Setup Guide (2025)
```

**RECOMMENDED**: **Option 1** - High CTR potential with specific savings mentioned

---

### Description Template

```
🔥 Stop paying $20/month for Cursor! Learn how to run powerful AI coding assistants on your own computer for FREE using Ollama and the Continue extension.

⏱️ TIMESTAMPS:
00:00 - Why pay for AI when you can run it free?
01:30 - What are Local LLMs?
03:15 - What is Ollama & why it's amazing
05:00 - Installation (Mac, Windows, Linux)
07:20 - Understanding model sizes & requirements
10:00 - Best models for coding in 2025
13:30 - Replace Cursor with Continue extension
18:00 - Practical coding examples
22:00 - Troubleshooting & optimization
25:00 - Hardware requirements explained

💾 MODELS COVERED:
✅ Qwen 2.5 Coder - Best for autocomplete
✅ DeepSeek R1 - Advanced reasoning
✅ Llama 3.2 - General purpose
✅ Mistral - Fast & efficient
✅ And more!

💻 WHAT YOU'LL LEARN:
• Install Ollama in under 5 minutes
• Choose the right model for your hardware
• Set up Continue extension in VS Code
• Replace Cursor/Copilot completely FREE
• Run AI offline with full privacy
• Save $240+/year on AI subscriptions

🎯 HARDWARE REQUIREMENTS:
Minimum: 8GB RAM, any modern CPU
Recommended: 16GB RAM, 8GB GPU (NVIDIA/AMD)
Ideal: 32GB RAM, RTX 4090 or similar

🔗 RESOURCES:
📥 Complete guide (text version): [link to GitHub/blog]
🔧 Config files: [link]
📚 Ollama library: https://ollama.com/library
🔌 Continue extension: https://continue.dev

💡 BONUS:
• Full privacy - your code never leaves your machine
• No rate limits or usage caps
• Works 100% offline
• GDPR compliant
• Customize everything

#ollama #localllm #ai #cursor #vscode #programming #freesoftware #machinelearning #coding #devsecops

---

🙋 QUESTIONS? Drop them in the comments!
👍 LIKE if this saved you money!
🔔 SUBSCRIBE for more dev tools & tutorials!

---

⚡ Related tutorials:
• Best VS Code extensions for 2025
• GitHub Copilot alternatives
• Docker for developers
```

---

### Tags (Max 500 characters)

```
ollama, local llm, free ai, cursor alternative, continue extension, vs code ai, github copilot alternative, deepseek r1, qwen coder, llama 3, free coding assistant, ai programming, machine learning, run llms locally, privacy ai, offline ai, save money coding, developer tools 2025, vscode extensions, free cursor, no subscription ai
```

---

### Thumbnail Strategy

**Based on your existing thumbnail, add:**

**Text overlays:**
- "100% FREE"
- "Save $240/Year"
- "No Subscription!"
- "Privacy First"

**Visual elements:**
- Strike-through on Cursor logo with price
- Checkmark on Ollama logo
- VS Code logo
- Money/savings icon
- "2025" badge

**Color scheme:**
- Green (money saved/success)
- Red strike-through on paid services
- High contrast text

**Face/emotion:**
- Excited/happy expression
- Pointing at "FREE" text
- Hold up hand showing "$0"

**Split design idea:**
```
LEFT SIDE:          |  RIGHT SIDE:
Cursor: $20/mo ❌   |  Ollama: $0 ✅
Copilot: $10/mo ❌  |  Continue: $0 ✅
                    |  "SAME FEATURES"
```

---

### Target Audience Keywords

- Developers tired of subscriptions
- Privacy-conscious programmers
- Students with limited budget
- Indie developers
- Startup founders saving costs
- DevOps engineers
- Security researchers
- Open-source contributors

---

### Engagement Tactics

**Pin this comment:**
```
👇 What's YOUR setup? Drop your specs below!

Mine:
💻 RAM: 16GB
🎮 GPU: RTX 3060 (8GB)
⚡ Model: qwen2.5-coder:7b
💰 Money saved: $240/year

What model works best for you? Let's help each other!
```

**Mid-roll CTA (in description):**
```
⏸️ PAUSE HERE: Have you installed Ollama yet?
Drop "Done ✅" in comments when you complete the setup!
```

---

### SEO Keywords (For Reference)

**High-volume, low-competition:**
- "ollama tutorial 2025"
- "free cursor alternative"
- "local llm vs code"
- "run ai models locally"
- "continue extension setup"

**Long-tail (easier to rank):**
- "how to replace cursor with free alternative"
- "run deepseek r1 locally free"
- "ollama continue extension tutorial"
- "free ai coding assistant no subscription"
- "privacy focused local llm setup"

---

### Optimal Upload Strategy

**Best days**: Tuesday, Wednesday, Thursday
**Best times**: 2-4 PM EST (when developers take afternoon breaks)
**Video length**: Aim for 15-25 minutes (sweet spot for retention + watch time)
**Publishing tips**:
- Upload as "unlisted" first
- Add to playlists
- Schedule for peak time
- Cross-post to Reddit (r/programming, r/vscode, r/MachineLearning)
- Share in developer Discord servers
- Tweet with relevant hashtags

---

*Guide last updated: January 2025*
*Ollama version: 0.5.x*
*Models tested: Llama 3.2, Qwen 2.5, DeepSeek R1, Mistral 7B*

---

**Want to contribute?** This guide is open-source. Submit improvements, corrections, or new model recommendations!

---

**Did this guide help you?** Consider:
- ⭐ Starring the repo
- 📢 Sharing with developer friends
- 💬 Contributing your tips in discussions
- ☕ Buying me a coffee (if you saved money!)

---

*Your privacy matters. Your money matters. Your freedom to code matters.*

**Welcome to the future of local AI development. 🚀**
