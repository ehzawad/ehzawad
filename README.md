## Hi, I'm Emrul Hasan Zawad

**AI Engineer / FDE** · Agent harnesses, post-training & speech AI · Dhaka, Bangladesh

AI/ML engineer with 5+ years of experience working directly with government, banking, and enterprise clients. I gather requirements on site, build and deploy AI systems in the client’s environment, train their teams to use them, and stay on for support. Most of my work is in speech recognition, LLM fine-tuning, and agents. I'm currently a Machine Learning Engineer at Genweb2.

### Bengali speech recognition: open models, edge builds & quantization
[Rumble](https://huggingface.co/ehzawad/Rumble-2-Flash-bn) · [Slim](https://huggingface.co/ehzawad/Voxtral-Mini-Slim-bn) · [Whistle](https://huggingface.co/ehzawad/whistle-bn-BD) · [Benchmark](https://huggingface.co/datasets/ehzawad/bengali-stt-benchmark-testsets)

- Released Bengali ASR models that beat the Kaggle-winning Bengali.AI Whisper-medium on all 5 test sets and, unlike Whisper, don’t invent text when the audio is silent.
- Cut Voxtral Mini to 10 of its 30 decoder layers with a new 16k-token Bengali tokenizer (1.8B, about 4× faster), and fine-tuned Cactus [Whistle](https://huggingface.co/ehzawad/whistle-bn-BD) for Bangla: an autoregressive model that runs natively on CPU at 30 MB (18 MB in [2-bit](https://huggingface.co/ehzawad/whistle-bn-BD-2bit)).
- Quantized my fine-tuned [Voxtral-Small-24B](https://huggingface.co/ehzawad/Voxtral-Small-24B-2507-bn-BD) into [32 builds](https://huggingface.co/collections/ehzawad/voxtral-small-24b-bn-bd-quantized) (NVFP4, FP8, GPTQ/AWQ, GGUF, bitsandbytes); the NVFP4 build runs on a 20 GB GPU instead of 80 GB with almost no accuracy loss.
- Released [IndicF5](https://huggingface.co/ehzawad/indicf5-bangla-tts) and [Orpheus](https://huggingface.co/ehzawad/orpheus-bangla-emotional-tts) Bengali TTS models with SNAC decoding and long-text chunking.

### Post-training, quantization & vision
[Inkling](https://huggingface.co/ehzawad/inkling-small-terminal-agent) · [EfficientThink](https://huggingface.co/ehzawad/Qwen3.8-27B-EfficientThink) · [ThinkingCap EXL3](https://huggingface.co/ehzawad/ThinkingCap-Qwen3.8-27B-EXL3-2.50bpw-Opt) · [uncertainty-jnr](https://github.com/ehzawad/uncertainty-jnr)

- Post-trained Inkling-Small on the Tinker API with teacher-distilled SFT followed by GRPO-style RL, so it uses 61% fewer tokens and 30% fewer tool calls than the base model with no drop in accuracy.
- Trained Qwen3.8-27B with GRPO and difficulty-aware rewards to think about 25% less at roughly the same accuracy.
- Quantized BottleCap’s ThinkingCap-Qwen3.8-27B, a model tuned to reason with fewer tokens, from 55.6 GB to 11.5 GB with 2.5-bit EXL3 while keeping its outputs close to the original.
- Adapted a CVPR 2025 workshop method for reading jersey numbers in sports video: a spatial transformer finds the number, a frozen PARseq reads it, and Dirichlet uncertainty flags predictions it is unsure of.

### Agent harnesses & orchestration
[antigravity-council](https://github.com/ehzawad/antigravity-council) · [codex-council](https://github.com/ehzawad/codex-council) · [Audio pipeline](https://github.com/ehzawad/audio-pipeline)

- Built council harnesses (antigravity-council, codex-council, [claude-coterie](https://github.com/ehzawad/claude-coterie)) where a Claude Code or Codex host runs CLI agents in parallel, each with its own role and permissions, in isolated git worktrees with self-checks.
- Built a streaming voice gateway (ASR, LLM, TTS) over WebRTC and Asterisk, with barge-in and Redis sessions.

### Publication
N. A. Khan, **E. H. Zawad**, and R. M. Rahman. “[Bengali paper classification using ensemble machine learning algorithms](https://doi.org/10.1504/IJKESDP.2022.127625).” *International Journal of Knowledge Engineering and Soft Data Paradigms*, 7(2), 77–94, 2022.

[Hugging Face](https://huggingface.co/ehzawad) · [LinkedIn](https://www.linkedin.com/in/ehzawad) · [ehza.me](https://ehza.me)
