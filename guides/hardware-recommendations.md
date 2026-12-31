# Hardware Recommendations

This document helps you choose the right local AI tools based on your hardware.

## Hardware tiers

The model names below are examples from the [Ollama library](https://ollama.com/library), checked on 2026-12-31. Check each model's license before use.

### Basic (8GB RAM, no GPU)
- **Best for**: Small language models (1B-4B parameters)
- **Recommended**: Ollama, llama.cpp
- **Models**: Llama 3.2 3B, Qwen3.5 4B, Gemma 3 4B
- **Use cases**: Simple chat, text generation, basic coding

### Mid-range (16GB RAM, 8GB VRAM)
- **Best for**: Models around 8B parameters
- **Recommended**: Ollama, llama.cpp, LocalAI
- **Models**: Qwen3 8B, Gemma 4 E4B, Llama 3.1 8B
- **Use cases**: Chat, coding help, analysis, RAG

### High-end (32GB RAM, 12-16GB VRAM)
- **Best for**: Models from 12B to 20B parameters
- **Recommended**: Ollama, llama.cpp, vLLM
- **Models**: Gemma 4 12B, Qwen3 14B, gpt-oss 20B (16GB VRAM)
- **Use cases**: Stronger reasoning, coding, longer documents

### Professional (64GB+ RAM, 24GB+ VRAM)
- **Best for**: Models from 24B to 32B parameters entirely in VRAM
- **Recommended**: vLLM, llama.cpp, LocalAI
- **Models**: Qwen3.5 27B, Gemma 4 31B, Qwen3 32B
- **Use cases**: Shared local services, research, demanding coding work
- **70B models**: A 4-bit Llama 3.3 70B is a 43GB download. On a 24GB card, part of it must run from system RAM, which is much slower. Unquantized (FP16) weights are 141GB and need several GPUs.

No suitable GPU? See the [free GPU guide](free-gpu.md).

## GPU considerations

### NVIDIA (CUDA)
- **Best support**: Most local runtimes support CUDA
- **VRAM**: 4GB minimum for small models, 8GB+ recommended
- **Models**: Any GGUF model with CUDA support

### AMD (ROCm)
- **Support**: llama.cpp, vLLM, Ollama (experimental)
- **VRAM**: Same as NVIDIA recommendations
- **Models**: Any GGUF model with ROCm support

### Apple Silicon (MPS)
- **Support**: llama.cpp, Ollama, MLX
- **Memory**: Unified memory architecture
- **Models**: Any GGUF model, optimized for Apple Silicon

### CPU only
- **Support**: All runtimes support CPU inference
- **Performance**: Slower but works on any hardware
- **Models**: Smaller quantized models (Q4, Q5)

## Model selection guide

Download sizes are those of the default quantized versions in the Ollama library on 2026-12-31. The memory column is an estimate: it adds room for a modest context, and long contexts need more.

| Model size | Example | Download | Memory to plan for |
|---|---|---|---|
| 3B | Llama 3.2 3B | 2.0GB | 4GB |
| 8B | Qwen3 8B | 5.2GB | 8GB |
| 14B | Qwen3 14B | 9.3GB | 12GB |
| 20B | gpt-oss 20B | 14GB | 16GB |
| 32B | Qwen3 32B | 20GB | 24GB |
| 70B | Llama 3.3 70B | 43GB | 48GB |

For full speed, that memory must be VRAM, or unified memory on Apple Silicon. A model can also run partly or fully from system RAM, but more slowly.

## Getting started

1. **Check your hardware**: RAM, GPU (if any), storage
2. **Choose a runtime**: See recommendations above
3. **Download a model**: Start with a smaller model for testing
4. **Test performance**: Run a few prompts to see if it meets your needs
5. **Upgrade if needed**: Try larger models if you have sufficient hardware

## Resources

- [Local AI guides](local-ai/)
- [Local runtime resources](../CATALOG.md)
- [Ollama documentation](https://ollama.com/library)
- [llama.cpp documentation](https://github.com/ggml-org/llama.cpp)
