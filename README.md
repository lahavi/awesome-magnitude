# Awesome Magnitude [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources, guides, and tools for Magnitude, the local inference engine by magnitudedev.

Magnitude is an open-source inference engine from the YC-backed startup magnitudedev that spreads models across your GPU, RAM, and SSD so large mixture-of-experts models run on everyday Macs and PCs. It measures your machine, compiles and tunes kernels for each model on your exact hardware, and streams experts from RAM and SSD. It runs on Apple Silicon, NVIDIA, AMD, Intel, or just a CPU, and connects in one click to coding agents such as Pi, OpenCode, Hermes, Codex, and Claude Code. The repository was opened in June 2026, launched publicly at the end of September 2026, and is licensed under Apache 2.0.

> [!WARNING]
> Download Magnitude only from the official site or repository. Copies of the repository that offer their own installer downloads have appeared on GitHub, and some third-party articles link installers hosted elsewhere. Also note that installs send a hardware profile and an install ID to magnitude.dev with each update check, which the developers have acknowledged and are documenting; see the Security and Privacy section.

This list is community-maintained and not affiliated with magnitudedev. It does not cover magnitudedev's earlier Magnitude browser agent.

## Contents

- [Official Resources](#official-resources)
  - [Documentation](#documentation)
- [Guides and Tutorials](#guides-and-tutorials)
- [Benchmarks and Reviews](#benchmarks-and-reviews)
- [Deep Dives](#deep-dives)
- [Security and Privacy](#security-and-privacy)
- [Videos](#videos)
- [News and Discussion](#news-and-discussion)
- [Community Projects](#community-projects)

## Official Resources

- [Magnitude](https://github.com/magnitudedev/magnitude) - The official repository with the engine, desktop app, CLI, and integrations.
- [magnitude.dev](https://magnitude.dev) - The official site with installers for macOS, Windows, and Linux.
- [Documentation](https://docs.magnitude.dev) - The official documentation site.
- [Benchmarks](https://magnitude.dev/benchmarks) - The vendor's prefill and decode tables by model and hardware, updated with each release.
- [Model catalog](https://magnitude.dev/models) - The models Magnitude supports and what each needs.
- [magnitudedev on Hugging Face](https://huggingface.co/magnitudedev) - Official GGUF models, including the draft models used for speculative decoding.
- [Docker image](https://hub.docker.com/r/magnitudedev/magnitude) - The official container image.

### Documentation

- [Get started](https://docs.magnitude.dev/get-started) - Installing the app, picking a recommended model, and connecting an agent.
- [Install on macOS](https://docs.magnitude.dev/installation/macos) - The macOS installer.
- [Install on Windows](https://docs.magnitude.dev/installation/windows) - The Windows installer.
- [Install on Linux](https://docs.magnitude.dev/installation/linux) - Linux packages for x64 and ARM64.
- [CLI-only install](https://docs.magnitude.dev/installation/cli-only) - Installing only the command-line tool, without the desktop app.
- [Docker](https://docs.magnitude.dev/installation/docker) - Running the engine in a container.
- [Hardware](https://docs.magnitude.dev/hardware) - Supported machines, what Magnitude measures, and what affects speed.
- [Models](https://docs.magnitude.dev/models) - Choosing a model for your machine.
- [Integrations](https://docs.magnitude.dev/integrations/overview) - Connecting Pi, OpenCode, Hermes, OpenClaw, Codex, Claude Code, oh-my-pi, Cline, and other agents.
- [API](https://docs.magnitude.dev/api/overview) - The local API and its endpoints.
- [Network access](https://docs.magnitude.dev/api/network-access) - Exposing the API to other machines on your network.
- [Windows and WSL](https://docs.magnitude.dev/api/windows-wsl) - Reaching the Windows app from agents inside WSL with mirrored or NAT networking.
- [Configuration file](https://docs.magnitude.dev/reference/configuration-file) - Every setting in the configuration file.
- [Troubleshooting](https://docs.magnitude.dev/troubleshooting) - Fixes for common install and runtime problems.
- [FAQ](https://docs.magnitude.dev/faq) - Common questions, including what stays on your machine.

## Guides and Tutorials

- [Stop guessing which local model to run](https://blog.dailydoseofds.com/p/stop-guessing-which-local-model-to) - A hands-on setup on a 16 GB M5 Mac with the model recommendations, Pi integration, and an offline test.
- [How does Magnitude beat llama.cpp?](https://academy.codearia.com/en/articles/magnitude-local-inference-engine-vs-llama-cpp) - Claude Code setup steps, plus a critique of the benchmark's KV-cache and file-format choices.
- [Magnitude cheatsheet](https://devhints.io/magnitude) - A command reference for the CLI.
- [cn-deploy-magnitude](https://github.com/fisheeplife-beep/cn-deploy-magnitude) - A step-by-step deployment companion for Windows with pinned versions and checksum verification, in Chinese.
- [Magnitude local LLM specs](https://wikidocs.net/blog/@bamtiuniverse/40252/) - Turns the vendor's speed figures into the wait per answer and lists the real requirements, in Korean.
- [Magnitude install and RTX 3060 benchmarks](https://computingforgeeks.com/magnitude-inference-engine-install/) - CLI, Docker, and systemd setup with measured Qwen4 35B-A3B speeds and VRAM on a 12 GB card, plus a check of a reported performance issue.
- [Run a 35B local model on laptop-sized memory](https://travis.media/blog/run-35b-local-model-laptop-magnitude/) - Memory limits, model loading, and an isolated Claude Code setup on an RTX 3080, with speeds under an 8 GB VRAM cap and a coding task compared with Claude Sonnet.

## Benchmarks and Reviews

- [Five local inference engines on an M1 Max](https://lilting.ch/en/articles/m1-max-llm-engine-benchmark) - Magnitude against llama.cpp, Ollama, uzu, and Locals on the same GGUF, with speculative decoding and concurrency results.
- [Magnitude against llama.cpp on the same GGUFs](https://github.com/randomm/strix-halo-optimize/pull/2) - A Strix Halo comparison of decode, prefill, concurrency, and correctness, with the test harness.
- [Magnitude's 2x claim on a 16 GB Mac](https://zenn.dev/amu_lab/articles/magnitude-vs-llamacpp-16gb-mac-benchmark) - An M5 test where llama.cpp came out ahead, with notes on the memory reserve and speculative decoding, in Japanese.
- [Comparing Magnitude with Strata on a GPU server](https://note.com/loyal_tulip3406/n/n20b50b34e26b) - Two RTX 5060 Ti machines with the same 78 GB model, including concurrency and a model larger than RAM, in Japanese.
- [Trying Magnitude and going back to Strata](https://note.com/elpa1919/n/n32ba7d9d27fd) - A 64 GB Mac mini M4 Pro running an 84 GB model, with speed, swap, and answer quality, in Japanese.
- [magnitude-mac-mini-m4-benchmark](https://github.com/lcx0cd/magnitude-mac-mini-m4-benchmark) - An independent audit on a 16 GB Mac mini M4 that separates copy-friendly decode gains from end-to-end results and checks weight hashes, in Chinese.
- [low-vram-llm-bench](https://github.com/PalomoAn/low-vram-llm-bench) - Ollama against Magnitude on a 4 GB RX 560X, with coding and agent tasks.
- [qwen4-35b-a3b-local-benchmark](https://github.com/nicefellow1234/qwen4-35b-a3b-local-benchmark) - Compares llama.cpp, Magnitude, and Strata on a 12 GB RTX 3080 Ti, with setup scripts.
- [GLM 5.3 Flash on one DGX Spark](https://github.com/outsmartchad/glm-5-3-flash-single-dgx-spark-magnitude) - Setup, method, and raw data for a 321B MoE model on a single DGX Spark.
- [Qwen3.8 Flash Next on one DGX Spark](https://github.com/outsmartchad/qwen38-flash-next-single-dgx-spark-magnitude) - The same format for Qwen3.8 Flash Next.
- [local-llm-bench](https://github.com/igrbtn/local-llm-bench) - A reproducible multi-engine suite with M5 Pro results for Magnitude streaming experts from SSD.
- [m5-ultra-512-benchmarks](https://github.com/LazyLocalLLM/m5-ultra-512-benchmarks) - Raw benchmark rows from a 512 GB Mac Studio M5 Ultra across several engines.
- [Magnitude reads faster, Strata writes faster](https://www.williamsoutherland.com/tech/magnitude-reads-faster-strata-writes-faster/) - Qwen4 35B-A3B on a 12 GB RTX 3060 at three prompt lengths, with each engine's own weights and with the same file.
- [Magnitude and llama.cpp on four CPU cores](https://zenn.dev/matsushima_a/articles/day-071-magnitude-llamacpp-cpu-benchmark) - A source build tested without a GPU, showing how mismatched methods reverse the result and which Llama GGUFs failed to load, in Japanese.
- [Magnitude vs Ollama on a 24 GB Mac mini](https://agentinfraguide.com/benchmarks/magnitude-vs-ollama-mac-mini) - Warm response, first load, and reload with the same Gemma 4 12B file on an M4 Pro, with downloadable raw timings.

## Deep Dives

- [The arithmetic of SSD expert streaming](https://gurkanozkan.ai/writing/ssd-expert-streaming/) - Bandwidth math showing how much of each token's reads must already be in RAM or VRAM.
- [Llama.cpp alternatives for running local agents](https://stackness.dev/blog/llama-cpp-alternatives-for-running-local-agents-ds4-magnitude-and-strata-against-llama-cpp-vllm-and) - A sourced comparison of Magnitude, Strata, and ds4 against llama.cpp, vLLM, and Ollama.
- [A self-tuning inference engine bids to be your agent's local backend](https://www.developersdigest.tech/blog/magnitude-self-tuning-local-inference-engine-2026) - Switching costs and a roundup of community criticism.
- [A YC startup betting generic AI kernels leave speed on the table](https://luonghongthuan.com/en/blog/magnitude-hardware-tuned-inference-engine/) - A critical read of the benchmark method and the risks.
- [Can Magnitude's 2x claim be reproduced?](https://aimanavo.com/c/murai72/a/hMT1BhZ8EuGFCA) - Which official figures are near 2x, the KV-cache mismatch, and how to reproduce them with llama-bench, in Japanese.
- [How practical are models that don't fit in memory?](https://stamp.team/blog/magnitude-local-llm/) - Expert streaming, prefetch, and cache misses on a Mac, and how to measure your own workload, in Japanese.
- [Magnitude promises to run 180B MoEs beyond VRAM](https://dev.to/mayconvm/magnitude-promete-rodar-moes-de-180b-alem-da-vram-2gl) - The cost of cache misses and the VRAM floor, in Portuguese.
- [Expert streaming pull request](https://github.com/magnitudedev/magnitude/pull/240) - The merged design for the memory tiers and layer-major prefill, with streamed against resident speeds on M4 Pro, RTX 3090, and GB10.
- [A 552B model on a 48 GB Mac is a guessing problem](https://dev.to/ianwieds/a-552b-model-on-a-48-gb-mac-isnt-a-memory-problem-its-a-guessing-problem-509n) - A reading of the source showing how speculative-decoding guesses drive expert prefetch, and why prefill is the catch for agents.

## Security and Privacy

- [Install ID and hardware profile sent with update checks](https://github.com/magnitudedev/magnitude/issues/479) - An issue documenting what the hourly update check sends, with the developers' response.
- [Malicious chat template in a GGUF file crashes the service](https://github.com/magnitudedev/magnitude/issues/482) - A crafted model file that crashed the inference service, fixed in 0.3.26.
- [Magnitude review: self-tuning kernels and a root-owned admission gate](https://platform-monkey.com/reviews/magnitude-inference-engine-review) - An strace of the Linux package showing how the service depends on an installer-created lock.

## Videos

- [This open-source engine claims 2x faster than llama.cpp](https://www.youtube.com/watch?v=90itFOj7jfo) - Better Stack explains per-device tuning, then races it against llama.cpp on Apple Silicon.
- [Forget Ollama, use Magnitude for local AI](https://www.youtube.com/watch?v=499fq5Ebybs) - Shows how the speedup shrinks on a 64K prompt end to end.
- [Magnitude's free AI engine, with one big catch](https://www.youtube.com/watch?v=VUNP48Php4c) - Explains the kernels, separates vendor figures from tests, and covers routing coding agents through it.
- [Magnitude vs Ollama, the fair test](https://www.youtube.com/watch?v=XdWShl4gXoY) - Local Bench Lab reruns the vendor's 11-model DGX Spark comparison on version 0.2.15, adding everyday prompts and answer quality.

## News and Discussion

- [Launch HN: Magnitude (YC S25)](https://news.ycombinator.com/item?id=49911995) - The launch thread, where the founders explain kernel autotuning and commenters post counter-measurements.
- [Expert streaming launch](https://x.com/tomgreenwald/status/2125348896805175791) - A co-founder explains the VRAM, RAM, and SSD tiers.
- [Magnitude uses your SSD to run AI models bigger than your memory](https://www.theneuron.ai/news/magnitude-uses-your-ssd-to-run-ai-models-bigger-than-your-memory/) - The Neuron.
- [Qwen4 runs at 710 tokens per second on an RTX 5090](https://wccftech.com/alibabas-free-qwen4-ai-now-runs-at-a-blistering-710-tokens-per-second-on-an-rtx-5090-while-even-the-rtx-3060-manages-77/) - Wccftech.
- [Magnitude, an inference engine that optimizes for your hardware](https://gigazine.net/gsc_news/en/20261001-magnitude/) - GIGAZINE.
- [Magnitude released, up to 2x faster](https://pc.watch.impress.co.jp/docs/news/2145716.html) - PC Watch, in Japanese.
- [Magnitude: local AI with GPU, RAM, and SSD against the cloud](https://revistacloud.com/magnitude-ia-local-empresas-gpu-ram-ssd-frente-nube/) - Revista Cloud, with a local-versus-cloud cost comparison, in Spanish.

## Community Projects

- [magnitude-subagent](https://github.com/BVDTRIP/magnitude-subagent) - An MCP server that hands coding, read-only, and chat tasks from Codex, Claude, Cursor, OpenCode, or Cline to local Magnitude models.
- [hermes-magnitude](https://github.com/TamsiBesson/hermes-magnitude) - A Hermes Agent plugin that runs Magnitude in the background, recommends models, and switches Hermes to them.
- [devbridge-ai-provider-magnitude](https://github.com/DevMahbubHussain/devbridge-ai-provider-magnitude) - Connects the WordPress AI Client to Magnitude's API, with tool calling and image input.
- [l9s](https://github.com/JongoDB/l9s) - A terminal UI and OpenAI-compatible proxy for local LLMs, with an experimental mode that runs Magnitude behind it.
- [Unraid template](https://github.com/0x1917/unraid-templates/blob/master/templates/my-magnitude.xml) - An Unraid Community Apps template for the official image, with notes for NVIDIA, AMD, Intel, and CPU-only setups.
- [magnitude (akio-outori)](https://github.com/akio-outori/magnitude) - A Strix Halo port for Vulkan, with benchmarks against stock Magnitude.
- [magnitude-apu](https://github.com/tang30000/magnitude-apu) - Adds a KV-cache mode that keeps hot windows on the GPU and stores the middle of long contexts as INT4 in host RAM.
- [tsunami](https://github.com/lucasgelfond/tsunami) - WebGPU, WebNN, and iOS/Core ML backends built on Magnitude's runtime, including draft models on the Apple Neural Engine.
- [omarchy-local-llm](https://github.com/osszoi/omarchy-local-llm) - An Omarchy bar widget that finds, downloads, configures, and runs models on Magnitude or Basalt.

## Related Lists

- [awesome-strata](https://github.com/lahavi/awesome-strata) - Strata, another local engine for large mixture-of-experts models, often benchmarked against Magnitude.

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md) first.
