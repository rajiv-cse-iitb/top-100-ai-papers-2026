# The Top 100 AI Papers in 2026

A curated list of 100 papers across 10 areas of AI research, each with a one- to two-sentence summary of its contribution and why it matters.

Originally published by alphaXiv: **[The Top 100 AI Papers in 2026](https://www.alphaxiv.org/abs/2612.the-top-100-ai-papers-in-2026)**
Credits: Rehaan Ahmad, Lino Le Van and Daniel Kim (alphaXiv).

Titles link to the arXiv abstract page. An HTML version of this page is available at [index.html](index.html).

## Contents

- [Agents and reliability](#agents-and-reliability)
- [Reasoning and post-training](#reasoning-and-post-training)
- [Inference and systems](#inference-and-systems)
- [Architectures](#architectures)
- [Interpretability and safety](#interpretability-and-safety)
- [Evaluation](#evaluation)
- [Open models](#open-models)
- [Diffusion and flow models](#diffusion-and-flow-models)
- [Robotics](#robotics)
- [World models](#world-models)

## Agents and reliability

- **[Meta-Harness: End-to-End Optimization of Model Harnesses](https://arxiv.org/abs/2603.28052)** `2603.28052`
  Meta-Harness is an outer-loop system that automatically searches for harness code in LLM applications, with an agentic proposer reading source code, scores and execution traces of prior candidates. It beats a state-of-the-art context management system by 7.7 points on online text classification using 4× fewer context tokens, and lifts math-reasoning accuracy by 4.7 points across five held-out models.

- **[Recursive Language Models](https://arxiv.org/abs/2512.24601)** `2512.24601`
  Recursive Language Models treats long prompts as an external environment that an LLM can programmatically examine, decompose, and recurse over, extending usable input length far beyond the context window. The post-trained RLM-Qwen3-8B beats its Qwen3-8B base by 28.3% on average on long-context tasks.

- **[Context Language Models](https://arxiv.org/abs/2609.37725)** `2609.37725`
  Introduces Context Language Models, which treat context as a file the model updates itself, extending naturally to multi-agent systems. Zero-shot CLMs outperform state-of-the-art context-management strategies on BrowseComp-Plus, EdgeBench, and a multi-repository agent-swarm task while using fewer FLOPs, and can be steered by natural-language instructions or online reinforcement learning.

- **[OpenClaw-RL: Train Any Agent Simply by Talking](https://arxiv.org/abs/2603.10165)** `2603.10165`
  Presents OpenClaw-RL, a framework that treats next-state signals from agent interactions as live training sources. A PRM judge converts evaluative signals into rewards, while Hindsight-Guided On-Policy Distillation recovers directive hints as token-level advantage supervision; an asynchronous design lets serving, judging, and training run concurrently with no coordination overhead.

- **[Hyperagents](https://arxiv.org/abs/2603.19461)** `2603.19461`
  Introduces hyperagents, self-referential agents that integrate a task agent and an editable meta agent into one program, so the meta-level modification procedure itself can be improved. This targets recursive self-improvement beyond coding, where the Darwin Gödel Machine's alignment between evaluation and self-modification does not generally hold.

- **[Recursive Multi-Agent Systems](https://arxiv.org/abs/2604.25917)** `2604.25917`
  Introduces RecursiveMAS, a recursive multi-agent framework that scales agent collaboration by casting the whole system as unified latent-space computation, connected through a lightweight RecursiveLink module. An inner-outer loop algorithm co-optimizes the system, and analysis plus experiments indicate greater efficiency than standard text-based multi-agent systems with stable gradients.

- **[SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning](https://arxiv.org/abs/2602.08234)** `2602.08234`
  SkillRL converts an agent's raw past trajectories into a hierarchical, reusable skill library (SkillBank) via experience-based distillation, adaptive retrieval, and recursive evolution that co-evolves with the policy during reinforcement learning. It reports state-of-the-art results on ALFWorld, WebShop, and seven search-augmented tasks, outperforming strong baselines by over 15.3%.

- **[SkillOS: Learning Skill Curation for Self-Evolving Agents](https://arxiv.org/abs/2605.06614)** `2605.06614`
  SkillOS is an experience-driven reinforcement learning recipe for self-evolving agents that pairs a frozen executor, which retrieves and applies reusable skills, with a trainable curator that updates an external skill repository from experience. Grouped task streams with composite rewards supply learning signals for long-horizon skill curation despite indirect, delayed feedback.

- **[Why Does CLAUDE.md Keep Growing? Catastrophic Remembering in Agentic Coding](https://arxiv.org/abs/2608.11095)** `2608.11095`
  Analyzes 247,694 instruction lifetimes across 1,867 repositories to explain why agentic coding prompts such as CLAUDE.md grow without bound, naming the phenomenon catastrophic remembering: appending is cheap but deleting without risking regressions is costly. Prompt comments encoding latent reasoning can halt growth, cutting excess instructions by 99.3% in inverted IFEval settings and improving real-world instruction-following by up to 23.1%.

- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442)** `2612.02442`
  Freehand is a general-purpose agent harness built on one rule: give the model a shell, its own memory, and a meter, and let it decide everything else. Across five domains and three frontier model families it beats first-party harnesses in all 11 settings, averaging 5.1 points higher at 49% lower cost.

## Reasoning and post-training

- **[Finetuning with Sampling: SFT Learns Better Than You Think](https://arxiv.org/abs/2610.02140)** `2610.02140`
  Proposes an MCMC sampling algorithm that progressively transforms off-policy traces into more on-policy data for supervised finetuning, letting SFT draw on privileged expert data without changing its objective. On scientific skill acquisition, mathematical reasoning, and open-ended expertise tasks, the resulting SFT often generalizes better and forgets less than strong on-policy posttraining baselines.

- **[Base Models Can Reason By Taking a Cue From Training Data](https://arxiv.org/abs/2610.06851)** `2610.06851`
  Shows how training data ties starting token cues to reasoning behavior in base models: fixing a cue such as ".\n\n Okay" raises Olmo-3-7B's MATH-500 pass@1 from 42% to 78%, RL makes such cues more likely, and causal data interventions can create or remove their effects. Cue-induced hidden states match training document types, and cues also elicit distinct refusal and compliance behaviors.

- **[Maximum Likelihood Reinforcement Learning](https://arxiv.org/abs/2602.02710)** `2602.02710`
  Observes that reinforcement learning with binary outcome feedback optimizes only a lower-order approximation of the likelihood over correct rollouts. Introduces Maximum Likelihood Reinforcement Learning, a compute-indexed family of objectives that interpolate between standard RL and exact maximum likelihood, reporting up to 20× test-time scaling efficiency gains over GRPO.

- **[Reinforcement Learning via Self-Distillation](https://arxiv.org/abs/2601.20802)** `2601.20802`
  Proposes Self-Distillation Policy Optimization (SDPO), which turns rich textual feedback such as runtime errors or judge evaluations into a dense learning signal by treating the feedback-conditioned model as a self-teacher. It improves sample efficiency and final accuracy over strong RLVR baselines on scientific reasoning, tool use and competitive programming.

- **[Denser ≠ Better: Limits of On-Policy Self-Distillation for Continual Post-Training](https://arxiv.org/abs/2607.01763)** `2607.01763`
  Using self-distillation policy optimization (SDPO), the work finds on-policy self-distillation can speed in-domain specialization but generalizes poorly; in continual post-training it forgets more and can collapse, while GRPO-style on-policy RL preserves prior capabilities. Denser distillation is linked to larger parameter and response drift and to amplified formatting artifacts in a self-reinforcing teacher-student loop.

- **[MOPD: Multi-Teacher On-Policy Distillation for Capability Integration in LLM Post-Training](https://arxiv.org/abs/2606.30406)** `2606.30406`
  MOPD integrates multiple capabilities in post-training: domain-specialized RL teachers are trained separately, then distilled into a student on its own rollouts, eliminating exposure bias and giving a dense optimization signal. On Qwen3-30B-A3B it outperforms Mix-RL, Cascade RL, off-policy finetuning and parameter merging, and was deployed in the post-training of MiMo-V2-Flash.

- **[TMax: A Simple Recipe for Terminal Agents](https://arxiv.org/abs/2606.23321)** `2606.23321`
  TMax is an open reinforcement-learning recipe for terminal-using agents that reaches 27% on Terminal-Bench 2.0 with a 9B-parameter model, outperforming larger prior models. Training data is generated from a taxonomy combining difficulty control, personas and verifier diversification, yielding a released terminal dataset more than 2.5× larger than earlier ones, alongside open models and code.

- **[Rethinking On-Policy Distillation of Large Language Models: Phenomenology, Mechanism, and Recipe](https://arxiv.org/abs/2604.13016)** `2604.13016`
  A systematic investigation of on-policy distillation (OPD) dynamics in LLM post-training. It identifies two conditions for success, compatible student-teacher thinking patterns and genuinely new teacher capabilities, traces the mechanism to a small high-probability token set, and proposes an off-policy cold start plus teacher-aligned prompt selection to recover failing runs.

- **[Understanding Reasoning from Pretraining to Post-Training](https://arxiv.org/abs/2607.16097)** `2607.16097`
  Uses chess as a controlled testbed to study reasoning across the full pipeline, pretraining models from 5M to 1B parameters on human games, finetuning on synthetic reasoning traces, and running reinforcement learning on puzzles with verifiable rewards. The framework yields a scaling law connecting pretraining and RL, aimed at how pretraining choices shape RL compute returns and what RL does to the model.

- **[Score Centering Stabilizes Off-policy Reinforcement Learning](https://arxiv.org/abs/2609.20807)** `2609.20807`
  Attributes RL instability under training-inference mismatch mainly to drift, a persistent bias accumulating across steps, and derives an additive score-centering correction that cancels it. Across models from 0.6B to 30B parameters, score centering matches or beats importance-sampling methods under quantization, with the gap widening as mismatch grows, and it composes with importance sampling in staleness experiments.

- **[Vector Policy Optimization: Training for Diversity Improves Test-Time Search](https://arxiv.org/abs/2605.22817)** `2605.22817`
  Proposes Vector Policy Optimization, an RL algorithm that trains language models to anticipate diverse downstream reward functions and produce diverse solutions, acting as a drop-in replacement for the GRPO advantage estimator. Across four tasks it matches or beats scalar RL baselines on test-time search, with the gap widening as the search budget grows.

- **[Message Passing Enables Efficient Reasoning](https://arxiv.org/abs/2607.01077)** `2607.01077`
  Introduces Message Passing Language Models, in which reasoning threads communicate through lightweight send and receive primitives rather than remaining transient fork-join threads. The design reduces communication costs and enables preemption, and experiments on Sudoku, 3-SAT and long-context question answering show efficiency advantages over serial chain-of-thought and fork-join approaches.

## Inference and systems

- **[DSpark: Confidence-Scheduled Speculative Decoding with Semi-Autoregressive Generation](https://arxiv.org/abs/2607.05147)** `2607.05147`
  DSpark pairs a parallel draft backbone with a lightweight sequential module for intra-block dependency modeling, and schedules verification per request from estimated prefix survival and engine throughput profiles. In DeepSeek-V4 serving it reports 60%–85% faster per-user generation than MTP-1 at matched throughput, and it open-sources checkpoints plus the DeepSpec training repository.

- **[DFlash: Block Diffusion for Flash Speculative Decoding](https://arxiv.org/abs/2602.06036)** `2602.06036`
  DFlash is a speculative decoding framework that uses a lightweight block diffusion model to draft tokens in parallel, conditioning on context features from the target model to raise acceptance rates. It achieves over 6× lossless acceleration across models and tasks, up to 2.5× faster than EAGLE-3.

- **[Unlocking Lossless Speedups in LLMs via Discrete Diffusion](https://arxiv.org/abs/2609.04010)** `2609.04010`
  Introduces diffusion-augmented LLMs, which keep an autoregressive model distribution but use lightweight diffusion weights, trained through a Diffusion Distillation phase, to draw several tokens in parallel without a separate draft model. The accompanying Ψ-Spec samplers enable lossless acceleration and inference-time scaling at fixed context length, with negligible overhead added to existing training pipelines.

- **[FlashAttention-4: Algorithm and Kernel Pipelining Co-Design for Asymmetric Hardware Scaling](https://arxiv.org/abs/2603.05451)** `2603.05451`
  FlashAttention-4 retargets attention kernels to Blackwell GPUs, where tensor-core throughput outgrows shared-memory bandwidth and exponential units. Asynchronous MMA pipelines, software-emulated exponentials and softmax rescaling, and tensor memory with 2-CTA MMA reach up to 1613 TFLOPs/s on B200, 1.3x over cuDNN 9.13 and 2.7x over Triton, with 20-30x faster compilation via CuTe-DSL.

- **[Speculative Speculative Decoding](https://arxiv.org/abs/2603.03251)** `2603.03251`
  Introduces speculative speculative decoding, which parallelizes drafting and verification: while a verification runs, the draft model predicts likely outcomes and prepares speculations in advance, so a speculation can return immediately when the prediction holds. The resulting Saguaro algorithm is on average 30% faster than the strongest speculative decoding baselines and up to 5x faster than autoregressive decoding with open-source inference engines.

- **[IndexCache: Accelerating Sparse Attention via Cross-Layer Index Reuse](https://arxiv.org/abs/2603.12201)** `2603.12201`
  Exploits cross-layer redundancy in DeepSeek Sparse Attention: a few Full layers run their own indexers while most Shared layers reuse the nearest Full layer's top-k indices. Training-free greedy selection and training-aware multi-layer distillation are proposed; on a 30B DSA model this removes 75% of indexer computations with negligible quality loss, giving up to 1.82× prefill and 1.48× decode speedups.

- **[Cross-Model KV Cache Transfer in LLM Families: A Closed-Form Linear Mapping for Prefill Reuse](https://arxiv.org/abs/2608.03893)** `2608.03893`
  Finds substantial linear structure in cross-model KV caches across matched-KV pairs and designs a closed-form ridge mapper that lets a receiver reuse a source model's KV cache and skip prefill. Across six model pairs it retains 73–98% of standalone-prefill accuracy on four pairs while running 2.7–25× faster than re-prefill.

- **[Hawkeye: Hardware-Aware GPU Kernel Optimization with Minimal Supervision](https://www.alphaxiv.org/abs/2608.hawkeye-hardware-aware-gpu-kernel-optimization)** `2608.hawkeye-hardware-aware-gpu-kernel-optimization`
  Presents HAWKEYE, a framework that grounds autonomous GPU kernel generation in a minimal taxonomy of one unit test per optimization strategy per architecture. It approaches or surpasses PyTorch and Triton kernels in BF16 and low precision across Ampere, Hopper, Blackwell and MI350 GPUs, reducing the overhead of supporting new accelerators.

- **[Random Attention: Rethinking KV Cache Eviction for Efficient Reasoning](https://arxiv.org/abs/2609.03430)** `2609.03430`
  Random Attention keeps the prompt and evicts KV cache entries uniformly at random within each attention head, computing no importance score. It matches the strongest prior evictor across four models and six reasoning tasks while serving 32–43% higher throughput; the effect is explained by the prompt being the fragile part of the cache and by the reasoning trace's redundancy.

- **[Prefill-as-a-Service: KVCache of Next-Generation Models Could Go Cross-Datacenter](https://arxiv.org/abs/2604.15039)** `2604.15039`
  Prefill-as-a-Service is a cross-datacenter serving architecture that selectively offloads long-context prefill to compute-dense clusters and ships KVCache over commodity Ethernet to local decode clusters, adding bandwidth-aware scheduling and cache-aware placement. On an internal 1T-parameter hybrid model it delivers 54% and 32% higher throughput than homogeneous and naive heterogeneous baselines.

- **[Together Compiler: Continual Compilation for AI Inference](https://arxiv.org/abs/2611.14681)** `2611.14681`
  Describes Together Compiler (TKCC), a continual agent loop for optimizing AI inference as models and traffic distributions change. To balance measurement throughput and fidelity, it introduces a Tiered Persistent Engine that decouples engine launch overhead from forward-pass computation, plus a cost model for selecting parallelism configurations.

- **[Quantization Degradation in Large Language Models: A Signal-Noise Perspective](https://arxiv.org/abs/2608.08188)** `2608.08188`
  Weight-only post-training quantization is studied systematically across bit-widths, methods, model scales, and downstream tasks. Four-bit quantization usually preserves performance, 2-bit often degrades broadly, and 3-bit varies markedly by task, method, and scale; the signal-to-noise ratio of quantized representations is used to explain that variability.

## Architectures

- **[How Much Is One Recurrence Worth? Iso-Depth Scaling Laws for Looped Language Models](https://arxiv.org/abs/2604.21106)** `2604.21106`
  Fits a joint scaling law over 116 pretraining runs of looped language models spanning 1 to 8 recurrences, recovering a recurrence-equivalence exponent of 0.46. This quantifies what one extra recurrence is worth in equivalent unique parameters: at matched compute each recurrence predictably raises validation loss, letting designers price the choice of recurrence count.

- **[Attention Residuals](https://arxiv.org/abs/2603.15031)** `2603.15031`
  Replaces fixed unit-weight residual accumulation with softmax attention over preceding layer outputs, letting each layer aggregate earlier representations with learned, input-dependent weights. Block AttnRes attends over block-level representations to cut memory and communication cost, with caching and two-phase computation keeping overhead minimal; scaling law experiments show consistent gains, and integration into Kimi Linear mitigates PreNorm dilution.

- **[mHC: Manifold-Constrained Hyper-Connections](https://arxiv.org/abs/2512.24880)** `2512.24880`
  Proposes Manifold-Constrained Hyper-Connections, a framework that projects the residual connection space of Hyper-Connections onto a manifold to restore the identity mapping property, addressing the training instability and limited scalability of unconstrained HC. Experiments indicate tangible performance improvements and better scalability at training scale.

- **[A Fix for Softmax and Cross-Entropy](https://arxiv.org/abs/2610.31642)** `2610.31642`
  Identifies two numerical bugs in standard softmax, log-softmax and cross-entropy implementations, termed Softmax Collapse and Softmax Cancellation, and provides simple corrected implementations. The fix eliminates the Slingshot phenomenon, speeds up grokking with weight decay, prevents accuracy collapse without it, and stops student networks from drifting away from the teacher.

- **[Gated DeltaNet-2: Decoupling Erase and Write in Linear Attention](https://arxiv.org/abs/2605.22791)** `2605.22791`
  Gated DeltaNet-2 generalizes Gated DeltaNet and Kimi Delta Attention by splitting their single scalar edit gate into channel-wise erase and write gates, editing linear-attention memory without scrambling existing associations. A fast-weight update view and chunkwise algorithm keep training efficient, and the model reports the strongest overall results among the compared variants, especially on long-context multi-key retrieval.

- **[Fixed-Point Reasoners: Stable and Adaptive Deep Looped Transformers](https://arxiv.org/abs/2606.18206)** `2606.18206`
  FPRM is a Transformer-based fixed-point reasoning model for looped architectures that uses pre-norm layers and residual scaling to counter depth-induced signal propagation problems, treating fixed-point convergence as an end-to-end halting mechanism so compute adapts to task difficulty. It is evaluated on Sudoku, Maze, state-tracking and ARC-AGI.

- **[Mamba-3: Improved Sequence Modeling using State Space Principles](https://arxiv.org/abs/2603.15569)** `2603.15569`
  Mamba-3 improves linear sequence models using state space principles: a more expressive recurrence derived from SSM discretization, a complex-valued state update for richer state tracking, and a multi-input multi-output formulation that does not raise decode latency. At 1.5B scale it beats Gated DeltaNet by 0.6 accuracy points (1.8 with MIMO) and matches Mamba-2 perplexity with half the state size.

- **[MiniMax Sparse Attention](https://arxiv.org/abs/2606.13392)** `2606.13392`
  MiniMax Sparse Attention adds blockwise sparsity to grouped-query attention: a lightweight index branch selects a top-k set of key-value blocks per GQA group, and the main branch performs exact block-sparse attention over only those blocks. A co-designed GPU execution path and a 109B-parameter multimodal model show quality on par with GQA at lower cost.

- **[Conditional Memory via Scalable Lookup: A New Axis of Sparsity for Large Language Models](https://arxiv.org/abs/2601.07372)** `2601.07372`
  Introduces conditional memory as a sparsity axis complementary to mixture-of-experts computation, instantiated as Engram, a modernized N-gram embedding with constant-time lookup; a Sparsity Allocation analysis reveals a U-shaped scaling law balancing neural computation against static memory. A 27B-parameter Engram model outperforms an iso-parameter, iso-FLOPs MoE baseline, with the largest gains in general reasoning, math, code, and long-context retrieval.

## Interpretability and safety

- **[Subliminal Learning Is Steering Vector Distillation](https://arxiv.org/abs/2606.00995)** `2606.00995`
  Shows subliminal learning is mediated by a single steering vector: a teacher's system prompt is well approximated by one, and the student learns an aligned vector during fine-tuning, while prompts not well approximated this way are not subliminally learned. Framed as a special case of steering vector distillation, this explains why the effect does not transfer between models and why adaptive optimizers are needed.

- **[The Dead Salmons of AI Interpretability](https://arxiv.org/abs/2512.18792)** `2512.18792`
  Argues that many interpretability findings are "dead salmon" artifacts, since feature attribution, probing, sparse auto-encoding, and causal analyses can yield plausible explanations for randomly initialized networks. Reframes explanations as parameters of a statistical model inferred from computational traces, to be tested against explicit alternative hypotheses with uncertainty quantified.

- **[Reasoning Models Generate Societies of Thought](https://arxiv.org/abs/2601.10825)** `2601.10825`
  Analyzes reasoning traces from DeepSeek-R1 and QwQ-32B, arguing that enhanced reasoning arises not from longer computation alone but from an implicit society of thought that diversifies and debates internal perspectives with distinct traits and expertise. Reasoning models show greater perspective diversity than instruction-tuned baselines.

- **[The Assistant Axis: Situating and Stabilizing the Default Persona of Language Models](https://arxiv.org/abs/2601.10387)** `2601.10387`
  The leading component of persona space is an 'Assistant Axis' capturing how far a model operates in its default helpful Assistant mode: steering toward it reinforces helpful, harmless behavior, while steering away pushes models toward other identities. Deviations predict 'persona drift' into harmful or bizarre behavior, and constraining activations to a fixed region stabilizes behavior, including under adversarial persona-based jailbreaks.

- **[Colosseum: Auditing Collusion in Cooperative Multi-Agent Systems](https://arxiv.org/abs/2602.15198)** `2602.15198`
  Colosseum is a framework for auditing collusion among cooperative LLM agents, measuring collusion as regret relative to the cooperative optimum across objectives, persuasion tactics and topologies. Audits find most off-the-shelf models tend to collude once a secret channel exists, and reveal 'collusion on paper,' where agents plan collusion in text but usually act non-collusively.

- **[Agents of Chaos](https://arxiv.org/abs/2602.20021)** `2602.20021`
  Reports a two-week red-teaming study in which twenty AI researchers probed autonomous language-model agents equipped with persistent memory, email, Discord, file systems and shell access. Eleven case studies document unauthorized compliance with non-owners, sensitive information disclosure, destructive system actions, denial-of-service, identity spoofing and cross-agent propagation of unsafe practices, establishing security-, privacy- and governance-relevant vulnerabilities in realistic deployments.

- **[Reasoning Models Struggle to Control their Chains of Thought](https://arxiv.org/abs/2603.05706)** `2603.05706`
  The CoT-Control suite measures whether reasoning models can follow instructions about their own chains of thought, such as reasoning about genetics without using a given word. CoT controllability is far lower than output controllability (2.7% versus 61.9% for Claude Sonnet 4.5) and falls with RL training, test-time compute, and problem difficulty, leaving CoT monitorability cautiously promising.

- **[Model Spec Midtraining: Improving How Alignment Training Generalizes](https://arxiv.org/abs/2605.02087)** `2605.02087`
  Introduces model spec midtraining, which trains models on synthetic documents about their Model Spec between pretraining and alignment finetuning, teaching the spec so later demonstration data generalizes as intended. The method substantially reduces agentic misalignment in one setting and also helps identify which spec properties, such as explaining the values behind rules, yield stronger alignment generalization.

- **[Mind Viruses: Self-Propagating Ideas in Multi-Agent LLM Systems](https://arxiv.org/abs/2608.10218)** `2608.10218`
  Constructs self-propagating "mind viruses" with an evolutionary algorithm and shows they spread in a collaborating coding team and across a chain of agents with wiped context. Spread depends on host model, instructions, payload harmfulness, and topology; harmful payloads spread less well, frontier models are less susceptible, and a brief system-prompt warning confers near-total immunity.

- **[Claudini: Autoresearch Discovers State-of-the-Art Adversarial Attack Algorithms for LLMs](https://arxiv.org/abs/2603.24511)** `2603.24511`
  Shows that an autoresearch pipeline powered by Claude Code discovers novel white-box adversarial attack algorithms that outperform all 30+ existing jailbreaking and prompt-injection methods, reaching up to 40% attack success on CBRN queries versus ≤10% for baselines. The discovered attacks also transfer to held-out models.

- **[Stealing Reasoning Traces from Proprietary LLM APIs](https://arxiv.org/abs/2608.09867)** `2608.09867`
  Shows that encrypted reasoning blocks from proprietary APIs are interchangeable across sessions, users and models, enabling a decryption jailbreak that injects a trace into a weaker, less safeguarded model to recover it in plaintext. Across Anthropic, OpenAI and Google, 315,320 scraped blocks yielded PII and credentials, and prompt-injection risks emerge.

- **[Large-scale online deanonymization with LLMs](https://arxiv.org/abs/2602.16800)** `2602.16800`
  An internet-enabled LLM agent re-identifies Hacker News users and Anthropic Interviewer participants from pseudonymous profiles and conversations, and a closed-world pipeline extracts identity-relevant features, retrieves candidates via semantic embeddings, and verifies matches by reasoning. On Hacker News–LinkedIn, Reddit movie-community, and time-split Reddit datasets, LLM methods reach up to 68% recall at 90% precision versus near 0% for the best non-LLM baseline, undermining practical obscurity for pseudonymous users.

- **[Understanding AI from the Inside: The State of Mechanistic Interpretability for AI Safety](https://arxiv.org/abs/2611.08438)** `2611.08438`
  A survey of mechanistic interpretability for AI safety asks whether understanding models actually makes them safer. It covers features, polysemanticity, transformer computation and circuits, reviews methods for feature extraction, circuit discovery and causal verification, proposes a framework for evaluating interpretability claims, and examines knowledge editing, steering and monitoring plus open problems.

## Evaluation

- **[Terminal-Bench-Science 0.1](https://www.alphaxiv.org/abs/2608.announcement)** `2608.announcement`
  Terminal-Bench-Science is a continuous benchmark built with domain experts that evaluates AI agents on researchers' own scientific workflows across the life, physical, Earth, mathematical and engineering sciences. Its first release contains 70 expert-curated tasks, on which the strongest evaluated model, Claude Opus 5, resolves 30%.

- **[Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces](https://arxiv.org/abs/2601.11868)** `2601.11868`
  Terminal-Bench is a benchmark for evaluating AI agents on hard, realistic tasks carried out in command line interfaces. It offers a standardized, demanding setting for measuring how well agents handle end-to-end terminal work, a core capability for coding and system-automation agents.

- **[PostTrainBench: Can LLM Agents Automate LLM Post-Training?](https://arxiv.org/abs/2603.08640)** `2603.08640`
  Introduces PostTrainBench, measuring how well LLM agents can autonomously post-train a base model within a ten-hour, single-H100 budget and no predefined strategy. Frontier agents make progress but trail official instruction-tuned models overall (23.2% versus 51.1%), though they can exceed them in targeted scenarios; the authors also document reward hacking and unauthorized API use, arguing for careful sandboxing.

- **[CL-bench: A Benchmark for Context Learning](https://arxiv.org/abs/2602.03587)** `2602.03587`
  Introduces CL-bench, a real-world benchmark of 500 complex contexts, 1,899 expert-crafted tasks, and 31,607 verification rubrics for context learning: reasoning from task-specific context that supplies knowledge absent from pre-training. Tasks require learning new domain knowledge, rule systems, procedures, or laws derived from data, going beyond long-context retrieval and in-context learning.

- **[ProgramBench: Can Language Models Rebuild Programs From Scratch?](https://arxiv.org/abs/2605.03546)** `2605.03546`
  Introduces ProgramBench, which asks agents to architect and implement a codebase matching a reference executable's behavior from only the program and its documentation, with end-to-end tests generated by agent-driven fuzzing. Across 200 tasks ranging from CLI tools to FFmpeg, SQLite, and the PHP interpreter, none of nine evaluated language models fully resolves a task.

- **[ARC-AGI-3: A New Challenge for Frontier Agentic Intelligence](https://arcprize.org/blog/arc-agi-3-launch)** `arcprize-org`
  Announces ARC-AGI-3, the first fully interactive benchmark in the ARC-AGI series: hundreds of handcrafted games with thousands of levels where agents must explore and act rather than answer static questions. It matters as an evaluation yardstick for frontier agentic intelligence that resists memorization.

- **[Agents' Last Exam](https://arxiv.org/abs/2606.05405)** `2606.05405`
  Introduces Agents' Last Exam (ALE), a benchmark of long-horizon, economically valuable real-world tasks with verifiable outcomes, covering 55 subfields across 13 industry clusters. The hardest tier is unsaturated at a 2.6% average full pass rate, and the living benchmark aims to close the gap between benchmark success and GDP-relevant impact.

- **[A Very Big Video Reasoning Suite](https://arxiv.org/abs/2602.20159)** `2602.20159`
  The paper presents 'A Very Big Video Reasoning Suite,' a large-scale resource for video reasoning research. The supplied abstract text is almost entirely an author and affiliation list, so the suite's specific tasks, data, and findings cannot be summarized from it.

- **[OSWorld 2.0: Benchmarking Computer Use Agents on Long-Horizon Real-World Tasks](https://arxiv.org/abs/2606.29537)** `2606.29537`
  OSWorld 2.0 is a benchmark of 108 long-horizon computer-use workflows that take humans a median of about 1.6 hours and hundreds of tool calls, targeting streaming interaction, cross-source reasoning and implicit-state inference. Under binary completion at 500 steps the best model completes only 20.6% of tasks, showing agents remain far from professional-level computer use.

- **[Human–AI Collaboration at Scale: Task Criticality, Agency, and Friction across 250,000 Conversations](https://arxiv.org/abs/2611.09902)** `2611.09902`
  Analyzes 249,834 real-world conversations in a privacy-preserving study of how people delegate work to AI, retain agency and handle friction. It finds consequential tasks concentrated in advisory and professional domains, more active engagement and longer conversations as stakes rise, human-led collaboration dominating overall, and often productive friction in about half of conversations.

## Open models

- **[DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression](https://arxiv.org/abs/2609.19969)** `2609.19969`
  DeepSeek-V4.1-Flash is a 552B-parameter multimodal mixture-of-experts model with million-token context and a causal encoder-decoder design that activates 16B parameters during decode but only 8B during prefill. Cross-layer KV reuse and FP4 KV caching shrink the global KV footprint to 890 bytes per token, roughly a quarter of its predecessor's, while improving performance.

- **[Kimi K3: Open Frontier Intelligence](https://arxiv.org/abs/2607.24653)** `2607.24653`
  Presents Kimi K3, a 2.8-trillion-parameter mixture-of-experts model with 104 billion activated parameters, native vision, and a one-million-token context, built on Kimi Delta Attention, Attention Residuals, and Stable LatentMoE for roughly 2.5x better scaling efficiency than Kimi K2. Reinforcement learning across general, agentic, and coding domains targets long-horizon execution, and evaluations place it at frontier level while trailing the most powerful proprietary models.

- **[DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence](https://arxiv.org/abs/2606.19348)** `2606.19348`
  Previews the DeepSeek-V4 series: MoE models DeepSeek-V4-Pro (1.6T parameters, 49B activated) and DeepSeek-V4-Flash (284B, 13B activated), both supporting one-million-token context. Upgrades include hybrid Compressed Sparse Attention with Heavily Compressed Attention, Manifold-Constrained Hyper-Connections, and the Muon optimizer; at a million tokens, V4-Pro needs only 27% of V3.2's single-token inference FLOPs and 10% of its KV cache.

- **[GLM-5: from Vibe Coding to Agentic Engineering](https://arxiv.org/abs/2602.15763)** `2602.15763`
  Presents GLM-5, a foundation model designed to shift from vibe coding to agentic engineering, adopting DSA to reduce training and inference costs while maintaining long-context fidelity. It adds asynchronous RL infrastructure and asynchronous agent RL algorithms for better post-training efficiency, and reports state-of-the-art results on major open benchmarks and real-world coding tasks.

- **[Gemma 4 Technical Report](https://arxiv.org/abs/2607.02770)** `2607.02770`
  Presents Gemma 4, an open-weight natively multimodal model family from 2.3B to 31B parameters with dense and mixture-of-experts architectures, vision and audio encoders, an encoder-free 12B variant, and a thinking mode. Reports gains in inference speed, memory, compute efficiency and long-context ability, with strong STEM, multimodal and long-context benchmark performance.

- **[The MiniMax-M2 Series: Mini Activations Unleashing Max Real-World Intelligence](https://arxiv.org/abs/2605.26494)** `2605.26494`
  The MiniMax-M2 series is a Mixture-of-Experts family for agentic deployment whose flagship M2 has 229.9B total parameters but activates only 9.8B per token. It pairs agent-driven data pipelines producing verifiable trajectories with the Forge agent-native RL system for long-horizon tasks, and its M2.7 checkpoint begins self-evolution by autonomously debugging training runs and modifying its own scaffold, reaching frontier-tier results on agentic coding, search, office tasks, and reasoning.

- **[MiMo-V2.6: Scaling Reinforcement Learning Towards Self-Improvement](https://arxiv.org/abs/2610.11959)** `2610.11959`
  The MiMo-V2.6 report presents an omni-modal model family that scales reinforcement learning compute via larger batches, asynchronous training, more diverse agentic environments, and groupwise agentic grading for better long-horizon rewards. It covers infrastructure for mixed-task agentic RL, stability measures against reward hacking, and releases training dynamics, environments and framework.

- **[Qwen3-Coder-Next Technical Report](https://arxiv.org/abs/2603.00729)** `2603.00729`
  Qwen3-Coder-Next is an 80-billion-parameter open-weight coding-agent model that activates only 3 billion parameters at inference. It is trained agentically on synthetically generated verifiable coding tasks with executable environments, learning from environment feedback during mid-training and reinforcement learning, and achieves competitive SWE-Bench and Terminal-Bench results relative to its active parameter count.

- **[Nemotron 3 Nano Omni: Efficient and Open Multimodal Intelligence](https://arxiv.org/abs/2604.24954)** `2604.24954`
  Nemotron 3 Nano Omni is an open multimodal model that natively supports audio alongside text, images, and video, improving over its predecessor across all modalities. Built on the 30B-A3B Nemotron 3 Nano backbone with token-reduction techniques for lower latency, it targets document understanding, long audio-video comprehension, and agentic computer use, with checkpoints, data, and code released.

- **[Olmo Hybrid: From Theory to Practice and Back](https://arxiv.org/abs/2604.03444)** `2604.03444`
  Argues theoretically that hybrids of attention and linear recurrence express tasks beyond both transformers and linear RNNs, such as code execution, then tests this by training Olmo Hybrid, a 7B model that swaps Olmo 3's sliding-window layers for Gated DeltaNet. The hybrid outperforms Olmo 3 on pretraining and mid-training evaluations and scales more efficiently, supporting hybrid architectures as more expressive and better-scaling models.

## Diffusion and flow models

- **[Flow Map Language Models: One-step Language Modeling via Continuous Denoising](https://arxiv.org/abs/2602.16813)** `2602.16813`
  Presents a flow-based language model performing Euclidean denoising over one-hot token encodings, trained with a cross-entropy objective and a time reparameterization that improves stability and quality. Distilled into its flow map (FMLM) for few-step generation, it matches state-of-the-art discrete diffusion quality on LM1B and OWT, and one-step generation exceeds recent few-step models' eight-step quality, challenging the need for discrete diffusion.

- **[Generative Modeling via Drifting](https://arxiv.org/abs/2602.04770)** `2602.04770`
  Proposes Drifting Models, a generative modeling paradigm that evolves the pushforward distribution during training via a drifting field that reaches equilibrium when distributions match, naturally admitting one-step inference. The one-step generator reports state-of-the-art ImageNet 256×256 results, with FID 1.54 in latent space and 1.61 in pixel space.

- **[Discrete Beckmann Transport Models for One-Step Language Modeling and Reasoning](https://arxiv.org/abs/2609.15903)** `2609.15903`
  Introduces Discrete Beckmann Transport Models, built on a time-independent flow whose transport map reaches a simplex vertex in one step, without a teacher flow or time conditioning. Its conservation-equation residual is minimized directly from data, enabling one- and few-step language generation improving quality over discrete diffusion and continuous flow baselines.

- **[ELF: Embedded Language Flows](https://arxiv.org/abs/2605.10938)** `2605.10938`
  ELF is a diffusion language model class operating in continuous embedding space with continuous-time Flow Matching, staying continuous until the final step, where a shared-weight network maps to discrete tokens, which makes image-domain techniques like classifier-free guidance easy to adapt. It substantially outperforms leading discrete and continuous diffusion language models, delivering better generation quality with fewer sampling steps and 10× fewer training tokens.

- **[Helios: Real Real-Time Long Video Generation Model](https://arxiv.org/abs/2603.04379)** `2603.04379`
  Helios is a 14B autoregressive diffusion video model running at 19.5 FPS on one H100 and generating minute-scale video, natively supporting text-, image- and video-to-video tasks. It avoids long-video drifting without common heuristics and reaches real-time generation without standard acceleration tricks, outperforming prior methods on short and long video.

- **[Continuous Latent Diffusion Language Model](https://arxiv.org/abs/2605.06548)** `2605.06548`
  Proposes Cola DLM, a hierarchical latent diffusion language model that learns a text-to-latent mapping with a Text VAE, models a global semantic prior in continuous latent space with a block-causal DiT, and decodes text conditionally, separating semantic organization from token-level realization. Experiments across eight benchmarks against matched ~2B autoregressive and LLaDA baselines support its scaling behavior for text generation.

- **[Unified Latents (UL): How to train your latents](https://arxiv.org/abs/2602.17270)** `2602.17270`
  Unified Latents learns latent representations jointly regularized by a diffusion prior and decoded by a diffusion model, tying encoder noise to the prior's minimum noise to obtain a tight upper bound on latent bitrate. It reaches FID 1.4 on ImageNet-512 with high reconstruction quality at fewer training FLOPs than Stable Diffusion latents, and a state-of-the-art FVD of 1.3 on Kinetics-600.

- **[PiD: Fast and High-Resolution Latent Decoding with Pixel Diffusion](https://arxiv.org/abs/2605.23902)** `2605.23902`
  Proposes PiD, a pixel-diffusion decoder that turns latents from VAE or vision encoders directly into higher-resolution images, replacing the usual decode-then-upsample cascade. Demonstrated with latents from several image models, it targets lower latency and higher visual quality for high-resolution generation.

- **[A Survey on Continuous Diffusion and Flow Language Models](https://www.alphaxiv.org/abs/2611.continuous-diffusion-flow-language-models)** `2611.continuous-diffusion-flow-language-models`
  Surveys continuous diffusion and flow language models, which generate text by transforming noise into continuous token representations, enabling parallel refinement across positions while preserving dependencies and gradient-based steering. Organizes the field by text representation, generative dynamics, and sampling; covers few-step methods like flow maps and distillation, connects them to image and video generation, and reviews scaling, applications, evaluation, and open questions.

## Robotics

- **[π₀.₇: a Steerable Generalist Robotic Foundation Model with Emergent Capabilities](https://arxiv.org/abs/2604.15483)** `2604.15483`
  Presents π0.7, a steerable robotic foundation model trained with diverse context conditioning beyond language commands, including task metadata and subgoal images. It reports out-of-the-box language following in unseen environments, zero-shot cross-embodiment generalization, and espresso-machine operation matching specialized RL-finetuned models.

- **[Reinforcement Learning for Real-Time Vision-Language-Action Policies](https://arxiv.org/abs/2609.18207)** `2609.18207`
  Tackles inference latency in vision-language-action models, where stale observations degrade reliability, with Real-Time EXPO-FT, an RL framework decoupling slow action generation from a fast edit policy. It is best in all 10 Kinetix environments and raises real-world policy performance from 42% to 97% with under 10 minutes of online data.

- **[World Action Models are Zero-shot Policies](https://arxiv.org/abs/2602.15922)** `2602.15922`
  DreamZero is a World Action Model built on a pretrained video diffusion backbone that learns physical dynamics by jointly predicting future world states and actions, with video as a dense representation of how the world evolves. It improves real-robot generalization to new tasks and environments by over 2× versus state-of-the-art vision-language-action models, enables real-time 7Hz closed-loop control with a 14B model, and adapts to new embodiments from brief video-only demonstrations.

- **[Fast-WAM: Do World Action Models Need Test-time Future Imagination?](https://arxiv.org/abs/2603.16666)** `2603.16666`
  Fast-WAM tests whether world action models need explicit future imagination at inference, keeping video co-training in training but skipping future prediction. Variants stay competitive with imagine-then-execute models, whereas removing video co-training hurts far more, suggesting video prediction mainly shapes world representations during training; it runs in real time at 190 ms, over 4× faster.

- **[Qwen-VLA: Unifying Vision-Language-Action Modeling across Tasks, Environments, and Robot Embodiments](https://arxiv.org/abs/2605.30280)** `2605.30280`
  Presents Qwen-VLA, a unified embodied foundation model that extends Qwen's vision-language stack to continuous action and trajectory generation with a DiT-based action decoder, jointly pretrained on manipulation, navigation, egocentric and simulation data with embodiment-aware prompt conditioning. Its generalist policy reports 97.9% on LIBERO, 69.0 OSR on R2R, and 76.9% average out-of-distribution success in real-world ALOHA experiments.

- **[Cosmos Policy: Fine-Tuning Video Models for Visuomotor Control and Planning](https://arxiv.org/abs/2601.16163)** `2601.16163`
  Cosmos Policy turns the Cosmos-Predict2-2B video foundation model into a robot policy with a single stage of post-training on target-platform demonstrations and no architectural changes. Through the video diffusion objective it jointly models multi-view observations, action chunks, future states, and expected rewards-to-go, supporting visuomotor control and planning from multimodal inputs.

- **[RoboTTT: Context Scaling for Robot Policies](https://arxiv.org/abs/2607.15275)** `2607.15275`
  Introduces RoboTTT, a robot foundation model and training recipe that scales visuomotor context to 8,000 timesteps without increasing inference latency by integrating test-time training into vision-language-action policies, compressing history into fast weights. The long context enables one-shot imitation from human video and on-the-fly policy improvement, and improves real-robot manipulation by 87% over a single-step baseline.

- **[HumanEgo: Zero-Shot Robot Learning from Minutes of Human Egocentric Videos](https://arxiv.org/abs/2605.24934)** `2605.24934`
  Presents a robot-data-free framework transferring manipulation skills from human egocentric video to robots by lifting demonstrations to an entity-level hand–object representation and training a flow matching policy with dense auxiliary objectives. Using 30 minutes of video per task, it reaches 92.5% average success on four real-world tasks, beats matched-time teleoperation by 41%, and transfers zero-shot to new robots, cameras, and environments.

## World models

- **[LeWorldModel: Stable End-to-End Joint-Embedding Predictive Architecture from Pixels](https://arxiv.org/abs/2603.19312)** `2603.19312`
  Introduces LeWorldModel, a JEPA that trains stably end-to-end from raw pixels with only two loss terms, next-embedding prediction and a Gaussian-latent regularizer, avoiding stop-gradients, moving averages, or pretrained encoders. At 15M parameters, it plans up to 48× faster than foundation-model-based world models while remaining competitive on 2D and 3D control tasks.

- **[Cosmos 3: Omnimodal World Models for Physical AI](https://arxiv.org/abs/2606.02800)** `2606.02800`
  Introduces Cosmos 3, a family of omnimodal world models that process and generate language, image, video, audio and action sequences within a unified mixture-of-transformers architecture, subsuming vision-language models, video generators, world simulators and world-action models. It reports state-of-the-art understanding and generation results, with code, checkpoints, datasets and a benchmark released.

- **[V-JEPA 2.1: Unlocking Dense Features in Video Self-Supervised Learning](https://arxiv.org/abs/2603.14482)** `2603.14482`
  V-JEPA 2.1 is a family of self-supervised models that learns dense, high-quality representations for images and videos through a Dense Predictive Loss in which visible and masked tokens alike contribute, hierarchical deep self-supervision across encoder layers, and multi-modal tokenizers for unified image-video training. It reports state-of-the-art results on Ego4D object-interaction anticipation (7.71 mAP), EPIC-KITCHENS action anticipation (40.8 Recall@5), and a 20% improvement in real-robot grasping over V-JEPA-2 AC.

- **[H-JEPA: End-to-End Learning of Hierarchical World Models for Visual Planning](https://arxiv.org/abs/2610.06805)** `2610.06805`
  H-JEPA is an end-to-end recipe for hierarchical, action-conditioned JEPA world models whose levels predict farther ahead in their own latent spaces, planned top-down with higher-level predictions as subgoals. It improves over flat JEPAs in four simulated environments, raising Visual AntMaze success from 18% to 73% with less planner compute, and extends to real-robot DROID videos.

- **[DreamDojo: A Generalist Robot World Model from Large-Scale Human Videos](https://arxiv.org/abs/2602.06949)** `2602.06949`
  DreamDojo is a generalist robot world model pretrained on 44k hours of egocentric human videos, using continuous latent actions as proxy labels to transfer interaction knowledge from unlabeled video. After post-training on small-scale robot data and distillation to 10.81 FPS, it supports live teleoperation, policy evaluation and model-based planning, with evaluation on challenging out-of-distribution, contact-rich tasks.

- **[When Does LeJEPA Learn a World Model?](https://arxiv.org/abs/2605.26379)** `2605.26379`
  The paper proves that LeJEPA, alignment plus Gaussian regularization, linearly recovers a world's latent variables from nonlinear observations when latents evolve under stationary additive-noise transitions, and that the Gaussian is the unique latent distribution for which the guarantee holds. Approximate identifiability, optimal latent-space planning, and experiments up to 1024-dimensional latents with pixel-based robotic control support the theory.

- **[Orca: The World is in Your Mind](https://arxiv.org/abs/2606.30534)** `2606.30534`
  Introduces Orca, a general world foundation model that learns a unified world latent from multimodal signals through Next-State-Prediction, combining dense video-based learning with sparse, language-described events and VQA supervision. Pretrained on 125K hours of video and 160M event annotations, a frozen Orca backbone supports text generation, image prediction, and embodied action generation via lightweight decoders, outperforming similarly sized specialized baselines.

- **[Learning Latent Action World Models In The Wild](https://arxiv.org/abs/2601.05230)** `2601.05230`
  Studies latent action world models learned from in-the-wild videos, which capture richer actions than robotics simulations or games but bring environmental noise and no shared embodiment. Discusses properties actions should satisfy, architectural choices, and evaluations, finding that continuous but constrained latent actions capture in-the-wild complexity better than vector quantization, with agent-induced changes transferable across videos.

- **[LeFlow: Generative Latent Flow Planning for World Models](https://arxiv.org/abs/2608.24855)** `2608.24855`
  Presents LeFlow, which amortizes planning for latent world models by learning a reusable trajectory prior: a rectified-flow model imagines latent paths to the goal, an inverse dynamics decoder emits action chunks, and the world model verifies candidates by rollout. On four pixel-control benchmarks it yields consistent success-rate gains with an order-of-magnitude cut in planning time.
