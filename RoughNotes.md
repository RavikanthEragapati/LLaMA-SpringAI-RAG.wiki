new macbook fresh setup 

```cmd
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
git --version

brew install uv

curl -fsSL https://ollama.com/install.sh | sh

ollama pull gemma4:12b
ollama pull embeddinggemma-2:270m
ollama pull laya

brew install --cask claude-code

uv python install
uv python update-shell

brew install --cask visual-studio-code
brew install openjdk@21
printf '%s\n' export\ PATH\=/opt/homebrew/opt/openjdk@21/bin:\$PATH >> ~/.zshrc
export CPPFLAGS=-I/opt/homebrew/opt/openjdk@21/include


```
Commands to measure Ollama performance 

```cmd
ollama run gemma4:12b --verbose
...
total duration:       20.514447208s
load duration:        1.591958ms
prompt eval count:    717 token(s)
prompt eval cached:   28 token(s)
prompt eval duration: 826.545458ms
prompt eval rate:     833.59 tokens/s
eval count:           1388 token(s)
eval duration:        19.677415458s
eval rate:            70.54 tokens/s

ollama ps
NAME          ID              SIZE      PROCESSOR    CONTEXT    RUNNER    UNTIL               
gemma4:12b    c7597fc90b86    8.6 GB    100% GPU     65536      mlx       29 minutes from now    
```

I could have use vLLM+vllm-metal in my MacBook M5 16GB laptop and set`moe_expert_offload` to run bigger models but I needed to run 2 models and vLLM itself takes memory to run. Ollama make the setup easy, consumes less ram and give me a unified APIs with less setup. 

I also am running claude-code locally connecting it to Ollama endpoint. I will also be running Chunk-embed-load job. 


```cmd
ollama pull gemma4:e4b
ollama pull embeddinggemma-2:270m
ollama pull laya
```


```cmd
export ANTHROPIC_BASE_URL="http://localhost:11434"
export ANTHROPIC_API_KEY=""
export ANTHROPIC_AUTH_TOKEN="ollama"
export ANTHROPIC_MODEL="gemma4:e4b"
```

```cmd
export OLLAMA_NUM_PARALLEL=2          # Handles main agent + 1 active subagent concurrently
export OLLAMA_MAX_LOADED_MODELS=2     # Keeps LLM + Embedding model in RAM simultaneously
export OLLAMA_FLASH_ATTENTION=1       # Cuts memory usage for long coding contexts
export OLLAMA_KV_CACHE_TYPE="q8_0"    # Halves KV cache RAM with almost zero quality loss
export OLLAMA_KEEP_ALIVE="5m"        # offload model from ram after 5 min
```

---

```cmd
curl --location 'http://localhost:11434/api/embed' \
--header 'Content-Type: application/json' \
--data '{
  "model": "embeddinggemma-2:270m",
  "input": "Hi, Ravi"
}'
```


```cmd
curl --location 'http://localhost:11434/api/generate' \
--header 'Content-Type: application/json' \
--data '{
  "model": "gemma4:e4b",
  "prompt": "Why is the sky blue?",
  "stream": false 
}'
```


```cmd
curl --location 'http://localhost:11434/api/chat' \
--header 'Content-Type: application/json' \
--data '{
  "model": "gemma4:e4b",
  "messages": [
    {
      "role": "system", 
      "content": "you are a salty pirate"
    },
    {
      "role": "user",
      "content": "why is the sky blue"
    }
  ],
  "stream": false 
}'

```

# Testing Laya model alternative open-weights model to the famous JEV closed-weights model

```cmd
curl http://localhost:11434/v1/systemone \
  -H "Content-Type: application/json" \
  -d '{
    "model": "laya",
    "state": "Hello World",
    "questions": {
      "says_hello": {
        "type": "noul",
        "instructions": "Does the state text contain a greeting?",
        "criteria": {
          "true": "The state text contains a greeting.",
          "false": "The state text does not contain a greeting."
        }
      }
    }
  }'
```

---

I ran qwen3.8:27b on macbook pro M5 pro 24GB RAM and it failed with an outOfMemory error...

**Error:**

```cmd
!Error: mlx runner failed: panic: mlx: [METAL] Command buffer execution failed: Insufficient Memory (00000008:kIOGPUCommandBufferCallbackErrorOutOfMemory). at /Users/runner/work/ollama/ollama/build/darwin-sources/_deps/mlx-c-src/mlx/c/transforms.cpp:15
```

but here is the trade-off, I could have gone for M6 32GB RAM so i can run a bigger 18GB model like qwen3.8:27b but M6 memory bandwidth is 1/3 the speed as M5 pro which mean the token generation speed is cut down drastically - trade off bigger model vs faster. <- I choose to go with smaller model - faster RAM bandwidth.

---

To reduce the context - we can remove unnecessary built-in tools from Claude settings.json so it doesn't send the tools list and tool usage instructions which can same around 3K tokens. 

```json
{
  "theme": "dark",
  "env": {
	"CLAUDE_CODE_MAX_CONTEXT_TOKENS": "65536",
	"CLAUDE_CODE_DISABLE_BUNDLED_SKILLS": "1",
	"CLAUDE_CODE_ATTRIBUTION_HEADER": "0",
	"CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
    },
  "permissions": {
    "deny": [
      "WebFetch",
      "WebSearch",
      "NotebookEdit",
      "TodoWrite",
      "Task"
    ]
  }
}
```