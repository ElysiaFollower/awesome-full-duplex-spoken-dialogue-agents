# Awesome Full-Duplex Spoken Dialogue Agents

A curated list of papers and resources on agentic spoken dialogue systems, with a primary focus on multi-step, streaming, and speech-native tool use in full-duplex interaction. It also covers the interaction mechanisms, robustness, datasets, and evaluation needed to make such systems usable.

## Scope

This list centers on tool-using spoken dialogue agents operating under full-duplex interaction. It prioritizes multi-step tool use, streaming tool execution, speech-native tool invocation and grounding, especially when the system must keep listening, speaking, handling interruptions, or recovering from errors.

A small foundation section includes only widely influential, must-read full-duplex works that establish core interaction mechanisms or data assumptions. Full-duplex papers are not included merely because they mention simultaneous speech; they must either be foundational or directly support agentic tool use, turn-taking and interruption, robustness, data, or evaluation.

Direct supporting work may use a cascaded speech stack or focus on one layer rather than full-duplex operation, but it belongs here only when it contributes a reusable agent/tool interface, grounding method, or evaluation protocol for the target systems. General-purpose ASR, TTS, speech generation, and text-only agent papers are out of scope unless they make such a direct contribution.

## Contents

- [Surveys and Orientation](#surveys-and-orientation)
- [Agentic Tool Use](#agentic-tool-use)
  - [Speech-Native Grounding and Retrieval](#speech-native-grounding-and-retrieval)
  - [Spoken Agent Systems and Action Interfaces](#spoken-agent-systems-and-action-interfaces)
- [Foundational Full-Duplex Systems](#foundational-full-duplex-systems)
- [Interaction Mechanisms](#interaction-mechanisms)
  - [Turn-Taking and Interruption](#turn-taking-and-interruption)
- [Robustness](#robustness)
- [Datasets](#datasets)
- [Evaluation and Benchmarks](#evaluation-and-benchmarks)
  - [Agentic Tool Use](#agentic-tool-use-1)
  - [Full-Duplex Interaction](#full-duplex-interaction)
- [Related Lists](#related-lists)

## Surveys and Orientation

- **A Survey of Full-Duplex Spoken Dialogue Systems: Architectural Hierarchy, Interaction Ontology, and Decision State Machine**. *Jingyu Lu et al.* arXiv 2026. [[Paper](https://arxiv.org/abs/2606.19453)] [[Repository](https://github.com/DuplexLM/DuplexSurvey)]
- **WavChat: A Survey of Spoken Dialogue Models**. *Shengpeng Ji et al.* arXiv 2024. [[Paper](https://arxiv.org/abs/2411.13577)] [[Repository](https://github.com/jishengpeng/WavChat)]

## Agentic Tool Use

### Speech-Native Grounding and Retrieval

- **WavRAG: Audio-Integrated Retrieval Augmented Generation for Spoken Dialogue Models**. *Yifu Chen et al.* ACL 2025. [[Paper](https://aclanthology.org/2025.acl-long.613/)]
- **Stream RAG: Instant and Accurate Spoken Dialogue Systems with Streaming Tool Usage**. *Siddhant Arora et al.* arXiv 2025. [[Paper](https://arxiv.org/abs/2510.02044)]

### Spoken Agent Systems and Action Interfaces

- **AURA: Agent for Understanding, Reasoning, and Automated Tool Use in Voice-Driven Tasks**. *Leander Melroy Maben et al.* arXiv 2025. [[Paper](https://arxiv.org/abs/2506.23049)] [[Code](https://github.com/Sentientia/Aura)]
- **VoxMind: An End-to-End Agentic Spoken Dialogue System**. *Tianle Liang et al.* ACL 2026. [[Paper](https://aclanthology.org/2026.acl-long.459/)] [[Code and Data](https://github.com/MM-Speech/VoxMind)]
- **DuplexSLA: A Full-Duplex Spoken Language Model with Synchronized Speech, Language, and Action**. *Haoyang Zhang et al.* arXiv 2026. [[Paper](https://arxiv.org/abs/2605.20755)] [[Project](https://github.com/hyzhang24/DuplexSLA)]

## Foundational Full-Duplex Systems

- **Generative Spoken Dialogue Language Modeling**. *Tu Anh Nguyen et al.* TACL 2023. [[Paper](https://aclanthology.org/2023.tacl-1.15/)] [[Code and Models](https://github.com/facebookresearch/fairseq/tree/main/examples/textless_nlp/dgslm)]
- **Beyond Turn-Based Interfaces: Synchronous LLMs as Full-Duplex Dialogue Agents**. *Bandhav Veluri et al.* EMNLP 2024. [[Paper](https://aclanthology.org/2024.emnlp-main.1192/)] [[Project](https://syncllm.cs.washington.edu/)]
- **Moshi: A Speech-Text Foundation Model for Real-Time Dialogue**. *Alexandre Defossez et al.* arXiv 2024. [[Paper](https://arxiv.org/abs/2410.00037)] [[Code and Models](https://github.com/kyutai-labs/moshi)]

## Interaction Mechanisms

### Turn-Taking and Interruption

- **Duplex Conversation: Towards Human-like Interaction in Spoken Dialogue Systems**. *Ting-En Lin et al.* KDD 2022. [[Paper](https://dl.acm.org/doi/10.1145/3534678.3539209)]
- **Beyond the Turn-Based Game: Enabling Real-Time Conversations with Duplex Models**. *Xinrong Zhang et al.* EMNLP 2024. [[Paper](https://aclanthology.org/2024.emnlp-main.644/)] [[Code and Data](https://github.com/thunlp/duplex-model)]
- **Language Model Can Listen While Speaking**. *Ziyang Ma et al.* AAAI 2025. [[Paper](https://ojs.aaai.org/index.php/AAAI/article/view/34665)] [[Project](https://ziyang.tech/LSLM/)]

## Robustness

- **Dual-Axis Generative Reward Model Toward Semantic and Turn-taking Robustness in Interactive Spoken Dialogue Models**. *Yifu Chen et al.* ACL 2026. [[Paper](https://aclanthology.org/2026.acl-long.6/)] [[Code](https://github.com/MM-Speech/DualAxisRM)]

## Datasets

- **Fisher English Training Speech**. Linguistic Data Consortium. [[Part 1](https://catalog.ldc.upenn.edu/LDC2004S13)] [[Part 2](https://catalog.ldc.upenn.edu/LDC2005S13)]
- **InteractSpeech: A Speech Dialogue Interaction Corpus for Spoken Dialogue Model**. *Yifu Chen et al.* Findings of EMNLP 2025. [[Paper](https://aclanthology.org/2025.findings-emnlp.424/)] [[Project](https://interactspeech.github.io/)]
- **AgentChat**. MM-Speech. [[Paper](https://aclanthology.org/2026.acl-long.459/)] [[Dataset](https://huggingface.co/datasets/leungtianle/AgentChat)]

## Evaluation and Benchmarks

### Agentic Tool Use

- **VoiceAgentBench: Are Voice Assistants ready for agentic tasks?** *Dhruv Jain et al.* arXiv 2025. [[Paper](https://arxiv.org/abs/2510.07978)] [[Code](https://github.com/ola-krutrim/VoiceAgentBench)] [[Dataset](https://huggingface.co/datasets/krutrim-ai-labs/VoiceAgentBench)]
- **Audio2Tool: Speak, Call, Act - A Dataset for Benchmarking Speech Tool Use**. *Ramit Pahwa et al.* arXiv 2026. [[Paper](https://arxiv.org/abs/2604.22821)] [[Project](https://audio2tool.github.io/)]
- **Full-Duplex-Bench-v3: Benchmarking Tool Use for Full-Duplex Voice Agents Under Real-World Disfluency**. *Guan-Ting Lin et al.* arXiv 2026. [[Paper](https://arxiv.org/abs/2604.04847)] [[Code and Data](https://github.com/DanielLin94144/Full-Duplex-Bench/tree/main/v3)]
- **AICC Bench: Do Full-Duplex Assistants Search When Needed and Deliver Correct Answers in Time?** *Sungguk Cha*. arXiv 2026. [[Paper](https://arxiv.org/abs/2612.30293)] [[Code and Data](https://huggingface.co/datasets/sungguk/aicc-bench)] [[Demo](https://sunggukcha.github.io/aicc-bench/)]
- **τ-Voice: Benchmarking Full-Duplex Voice Agents on Real-World Domains**. *Soham Ray et al.* arXiv 2026. [[Paper](https://arxiv.org/abs/2603.13686)]

### Full-Duplex Interaction

- **Talking Turns: Benchmarking Audio Foundation Models on Turn-Taking Dynamics**. *Siddhant Arora et al.* ICLR 2025. [[Paper](https://arxiv.org/abs/2503.01174)]
- **Full-Duplex-Bench: A Benchmark to Evaluate Full-duplex Spoken Dialogue Models on Turn-taking Capabilities**. *Guan-Ting Lin et al.* ASRU 2025. [[Paper](https://arxiv.org/abs/2503.04721)] [[Code and Data](https://github.com/DanielLin94144/Full-Duplex-Bench)]
- **FD-Bench: A Full-Duplex Benchmarking Pipeline Designed for Full Duplex Spoken Dialogue Systems**. *Yizhou Peng et al.* Interspeech 2025. [[Paper](https://www.isca-archive.org/interspeech_2025/peng25b_interspeech.html)] [[Code and Data](https://github.com/pengyizhou/FD-Bench)]
- **MTR-DuplexBench: Towards a Comprehensive Evaluation of Multi-Round Conversations for Full-Duplex Speech Language Models**. *Zhang He et al.* Findings of ACL 2026. [[Paper](https://aclanthology.org/2026.findings-acl.263/)]
- **Full-Duplex Interaction in Spoken Dialogue Systems: A Comprehensive Study from the ICASSP 2026 HumDial Challenge**. *Chengyou Wang et al.* arXiv 2026. [[Paper](https://arxiv.org/abs/2604.21406)] [[Data and Benchmark](https://github.com/ASLP-lab/HumDial-FDBench)]

## Related Lists

- [Awesome Full-Duplex SDM](https://github.com/Ruiqi-Yan/Awesome-Full-Duplex-SDM)
- [FD-SLMs](https://github.com/elpsykongloo/FD-SLMs)
- [Awesome Spoken Dialogue Systems](https://github.com/snkii/awesome-spoken-dialogue-systems)
- [WavChat](https://github.com/jishengpeng/WavChat)
- [MT-Speech-Dialogue](https://github.com/MM-Speech/MT-Speech-Dialogue)
