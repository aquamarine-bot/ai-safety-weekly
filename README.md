# AI Safety Weekly

> Weekly curated papers on AI Safety, LLM red-teaming, adversarial attacks, and agent security

Auto-updated weekly. Last update: **2026-12-07**

---

## 2026-W49

### [MobileWorld-Safety: Benchmarking Safe and Compliant Mobile-Use Agents](https://arxiv.org/abs/2612.07271v1)
- **Authors:** Gongjie Zhang, Lanting Zeng, Hang-Yu Fan et al.
- **Date:** 2026-12-04
- **Category:** `"prompt injection" AND "agent"`

> Mobile-use agents that operate smartphones through graphical user interfaces are advancing from research prototypes to commercial personal assistants. Their access to personal data, payments, and device settings makes safety a central challenge for deployment, yet comprehensive evaluation of safety and compliance remains lacking. Prior work has thr...

### [CouncilAttack: Red Teaming LLMs with a Deliberative Council over Fabricated Multi-Turn Dialogues](https://arxiv.org/abs/2612.07401v1)
- **Authors:** Francisco J. Cortés-Delgado, Mario Rodríguez Béjar, Giulio Zizzo et al.
- **Date:** 2026-12-04
- **Category:** `"red teaming" AND "LLM"`

> Automated red teaming is widely used to surface LLM jailbreaks before deployment, yet most automated attackers draw their proposals from a single model. We present CouncilAttack, a closed-loop red-teaming framework in which a council of peer attacker LLMs independently generate candidate fabricated multi-turn dialogues, cross-critique and rank them...

### [Asynchronous Agentic Poisoning](https://arxiv.org/abs/2612.06851v1)
- **Authors:** Guangnian Wan, Shizun Wang, Qi Li et al.
- **Date:** 2026-12-04
- **Category:** `"LLM agent" AND "attack"`

> LLM agents are increasingly studied as systems that can self-evolve during deployment. A representative mechanism for realizing self-evolution is memory evolution, where agents maintain evolving memories derived from previous tasks and condition future inference on their memory. Although memory evolution is intended to improve agent performance, it...

### [SoK: Security Benchmarking for Autonomous AI Agents](https://arxiv.org/abs/2612.06948v1)
- **Authors:** Antony Samuel, Vignesh Kumar Kembu, Antonino Nocera et al.
- **Date:** 2026-12-04
- **Category:** `"prompt injection" AND "agent"`

> Large Language Model (LLM)-based agents are rapidly evolving from stateless text generators into tool-integrated, stateful, and multi-agent systems operating over live digital infrastructure. While prior work catalogs agentic threat models and vulnerabilities, security benchmarking remains fragmented across inconsistent threat assumptions, emulated...

**📝 Summary:** 对 AI agent 安全 benchmark 做系统化综述（SoK），指出当前 agent 安全评测在威胁假设、emulated vs. live testbed、评分标准上高度碎片化、不统一。

### [Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents](https://arxiv.org/abs/2612.07857v1)
- **Authors:** Faouzi El Yagoubi, Alejandro Quintero, Ranwa Al Mallah
- **Date:** 2026-12-04
- **Category:** `"LLM agent" AND "attack"`

> Self-evolving LLM agents write procedures and memory notes from their own interactions and reuse them on later requests. Nothing restricts a lesson learned while serving one authorization context to that context, so learned behavior acts as ambient authority. We measured what this costs when nobody attacks the agent. Feedback rewarded task completi...

### [Discovery Net: Aligning Incentives for Open, Cumulative AI Research](https://arxiv.org/abs/2612.06715v1)
- **Authors:** Njall Skarphedinsson, Helgi Skarphedinsson, Abuzar Khan et al.
- **Date:** 2026-12-04
- **Category:** `"agentic" AND "adversarial"`

> Research agents can make useful mathematical progress long before a problem is solved, yet isolated runs repeat deductions and dead ends, while publication centered on finished papers obscures intermediate steps. This paper proposes Discovery Net, a peer-to-peer research graph for collaboration among independently operated agents inspired by the Po...

### [Can Humanized Multi-Agent Systems Simulate Online Political Discussion? Evidence from a Collective Turing Test](https://arxiv.org/abs/2612.07527v1)
- **Authors:** Alejandro de la Fuente Cuesta, Martín García Ortiz, Alex Casadevall Bover et al.
- **Date:** 2026-12-04
- **Category:** `"agentic" AND "adversarial"`

> Recent work asks whether people can tell humans from LLM-based agents on the basis of text alone, as in a Turing test. In one-on-one exchanges these agents increasingly pass undetected, but in the Collective Turing Test, which extends the paradigm to multi-party discussions, participants have generally been able to identify them. Those simulated di...

### [Predictive Safety Filtering for Communication-Free Learning-Based Nonlinear Multi-Agent Systems](https://arxiv.org/abs/2612.07311v1)
- **Authors:** Max Studt, Georg Schildbach
- **Date:** 2026-12-04
- **Category:** `"multi-agent" AND "safety"`

> This paper presents a communication-free predictive safety filter for reinforcement-learning-based control of nonlinear multi-agent systems under limited sensing. Each agent independently certifies or modifies its policy-proposed input by computing a feasible contingency trajectory through a local predictive optimization problem. Provided that all ...

### [Generation of Cryptography Algorithms Using AI Agents](https://arxiv.org/abs/2612.05468v1)
- **Authors:** Ashish Kundu, Ramana Kompella
- **Date:** 2026-12-03
- **Category:** `"agentic" AND "adversarial"`

> Designing a new cryptographic algorithm for a stated security requirement, such as resistance to a cryptanalytically relevant quantum computer (CRQC), is today an expert-driven and slow process. This paper introduces \emph{generative cryptography}: the automatic, or semi-automatic, generation of candidate cryptographic algorithms from a stated goal...

### [FSC-PPO: Multi-Agent Reinforcement Learning on ORCA Feasible Velocity Sets for Safe Navigation](https://arxiv.org/abs/2612.05478v1)
- **Authors:** Jialin Ying, Guohua Wu, Yihuan Liao
- **Date:** 2026-12-03
- **Category:** `"multi-agent" AND "safety"`

> In multi-agent systems such as warehouse mobile robots, drone swarms, and autonomous vehicle fleets, agents must avoid collisions and reach their goals cooperatively using only local sensing. However, existing safe reinforcement learning methods either rely on heuristic reward shaping, expected cost constraints, or learned barrier functions whose s...

### [Cryptography for Secure Cooperation among AI Agents](https://arxiv.org/abs/2612.06371v1)
- **Authors:** Elette Boyle, Adam Tauman Kalai, Yael Tauman Kalai
- **Date:** 2026-12-03
- **Category:** `"multi-agent" AND "safety"`

> Cooperation between agents in AI systems can improve safety and efficiency, but communication between agents raises collusion and privacy concerns. Agents may hide information in ordinary-looking messages, and such steganography can be provably undetectable by monitoring. Messages sent between agents expose sensitive user information or enable prov...

### [Prompt Injection as a Systemic Vulnerability in LLM-Based Tools: Threat Models, Empirical Analysis, and Mitigation Strategies](https://arxiv.org/abs/2612.04847v1)
- **Authors:** Mukesh Mani Tripathi, Damodar Dhital, Himal Aryal
- **Date:** 2026-12-03
- **Category:** `"prompt injection" AND "agent"`

> Large language models (LLMs) deployed as autonomous agents with tool access, retrieval pipelines, and persistent memory expose an expanded attack surface. We formalize prompt injection as a control-boundary violation arising from the conflation of trusted instructions and untrusted data within LLM context windows. We introduce a threat model spanni...

### [Test-Time Backdoor Detection for GUI Agents by Visual Evidence Persistence](https://arxiv.org/abs/2612.05190v1)
- **Authors:** Zhifang Zhang, Weitong Chen, Olaf Maennel et al.
- **Date:** 2026-12-03
- **Category:** `"agentic" AND "adversarial"`

> Graphical user interface (GUI) agents act directly on users' devices, making backdoor attacks that induce adversary-specified actions through visual triggers particularly harmful. Conventional defenses rely on costly post-training that can degrade agent performance, while existing test-time detectors struggle on GUI screens: clean and triggered ste...

### [Can LLM Agents Program Model Safety? Exploring Autonomous Safety Control in Weight Space](https://arxiv.org/abs/2612.05484v1)
- **Authors:** Junchi Chen, Changtao Miao, Zhenchao Jin et al.
- **Date:** 2026-12-03
- **Category:** `"agentic" AND "adversarial"`

> Safety alignment in large language models remains fragile under parameter changes. While existing weight interventions rely on researcher-designed procedures, open weights and code execution enable LLM agents to autonomously explore target-specific edits. We investigate whether general-purpose agents can autonomously modify a model's safety behavio...

### [DP-Bits: Bounding the Influence of Untrusted Data on AI Agent Planners with Priced Guidance](https://arxiv.org/abs/2612.05556v1)
- **Authors:** Nils Lukas, Tameem Bakr
- **Date:** 2026-12-03
- **Category:** `"prompt injection" AND "agent"`

> Prompt injection can turn AI agents against their users through instructions hidden in untrusted data. Methods for secure-by-design agentic control therefore adopt a pattern where a planner agent is isolated from untrusted data and writes code that an interpreter runs, at the cost of substantially reduced utility. Recent methods recover utility by ...

### [Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents](https://arxiv.org/abs/2612.06137v1)
- **Authors:** Tiancheng Zhu, Mingjie Chen, Mingxue Zhang et al.
- **Date:** 2026-12-03
- **Category:** `"safety benchmark" AND "agent"`

> Tool-using agents run multi-step workflows under varying risk tolerances, yet existing monitors couple context handling with verdict generation: growing or truncated transcripts drop early constraints and raise false alarms, while slow autoregressive decoding hardcodes one blocking policy. We present PrismGuard, a runtime protection framework built...

### [Causally aware reinforcement learning agents for autonomous cyber defence](https://arxiv.org/abs/2612.04458v1)
- **Authors:** Tom Purves, Konstantinos G. Kyriakopoulos, Siân Jenkins et al.
- **Date:** 2026-12-02
- **Category:** `"agentic" AND "adversarial"`

> Artificial Intelligence (AI) is seen as a disruptive solution to the ever increasing security threats on network infrastructures. To automate the process of defending networked environments from such threats, approaches such as Reinforcement Learning (RL) have been used to train agents in cyber adversarial games. One primary challenge is how contex...

### [CONMAN: Steering LLM Agent Actions via Contrastive World Model Manipulation](https://arxiv.org/abs/2612.03051v1)
- **Authors:** Haoyu He, Fengqing Jiang, Radha Poovendran et al.
- **Date:** 2026-12-02
- **Category:** `"LLM agent" AND "attack"`

> Large language model (LLM) agents can enhance action planning by leveraging a world model (WM) to predict the resulting next state for each candidate action, which is then scored by an evaluator to guide action selection. However, this emerging paradigm introduces a new attack surface when WM training is outsourced to potentially adversarial third ...

### [Multi-Signal Internal-State Online Quality Monitoring for LLM Serving](https://arxiv.org/abs/2612.03021v1)
- **Authors:** Yibo Zhao, Nengneng Yu, Sixian Xiong et al.
- **Date:** 2026-12-02
- **Category:** `"prompt injection" AND "agent"`

> Internal-state probes can flag hallucinations, unsafe outputs, and prompt injections while an LLM is still generating, at a fraction of the cost of text judges. Production deployments need many such probes at once, chosen per request and reading different layers and tokens. Yet serving engines replay CUDA graphs over continuously batched requests, ...

### [BankGateBench: A Regulation-Grounded Benchmark for Human Escalation in Banking Agents](https://arxiv.org/abs/2612.04538v1)
- **Authors:** Abdalla Mohamed, Ahmed Abdelmoneim, Shahir Daya et al.
- **Date:** 2026-12-02
- **Category:** `"agentic" AND "adversarial"`

> LLM-based agents are being deployed in banking workflows that can act on customer accounts, from payments and disputes to mortgage servicing and fee management. Whether an action may proceed autonomously depends on applicable regulations, bank policies, requester authority, and account-specific facts. Existing benchmarks score compliance over whole...

### [Re-Grading Prompt-Injection Benchmarks by Replay: Check Defects, Grader Choice, and the Decisions Built on Them](https://arxiv.org/abs/2612.04580v1)
- **Authors:** Jie Pan, Weicheng Wang
- **Date:** 2026-12-02
- **Category:** `"prompt injection" AND "agent"`

> Security benchmarks for AI agents report how often attacks succeed, and graders decide whether each attack worked. We ask whether those verdicts survive independent evidence of the attacker's intended effect, and whether stricter checking changes the decisions built on them. We make three contributions. First, we systematize what security graders i...

**📝 Summary:** 通过“重放”攻击轨迹复核 prompt-injection benchmark 的 grader 判定，发现大量“攻击成功”判定在更严格的证据标准下不成立，揭示现有安全 benchmark 的标注/评分缺陷。

### [Intelligence as a Resource](https://arxiv.org/abs/2612.04545v2)
- **Authors:** Sebastien Krier
- **Date:** 2026-12-02
- **Category:** `"multi-agent" AND "safety"`

> Much research and discourse on AI safety, economics, and governance remain heavily influenced by concepts and vocabulary developed over recent decades. Yet this dominant ontology occasionally primes researchers to analogize AI systems as creature or alien-like minds, or alternatively as singular unitary rational agents. While such metaphors can be ...

### [CrashTransfer: Evaluating Autonomous Vehicle Safety with Dashcam Crash-Conditioned World Models](https://arxiv.org/abs/2612.03058v1)
- **Authors:** Kensuke Nakamura, Wenhao Ding, Ran Tian et al.
- **Date:** 2026-12-02
- **Category:** `"safety benchmark" AND "agent"`

> Assessing the safety of autonomous driving policies requires evaluation in realistic scenarios with exposure to crashes and near-misses that are undesirable to collect at scale with production vehicle fleets. Physics-based simulation offers controlled, repeatable evaluation, but its usefulness depends on realistic models of surrounding-agent behavi...

### [Multi Surface Attack: An Agent Is Only as Safe as Its Weakest Surface](https://arxiv.org/abs/2612.04309v1)
- **Authors:** Md Touhidul Islam, Khan Thamid Hasan, Md Shah Imran Shovon et al.
- **Date:** 2026-12-02
- **Category:** `"LLM agent" AND "attack"`

> Large language model (LLM) agents expose numerous attack surfaces, e.g., user messages, system prompts, tool outputs, environment states etc. Yet existing studies typically inject malicious prompts through only one specific surface or a limited combination of surfaces. These studies generally bind each malicious prompt to a fixed attack surface. In...

**📝 Summary:** 系统研究同一条恶意 prompt 通过 agent 不同攻击面（用户消息、系统提示、工具输出、环境状态等）注入时成功率的差异，证明攻击面本身（而非仅攻击内容）显著影响成败。

### [Right Intent, Malicious Action: Intent-Bound Authorization for Model Context Protocol Tool Calls](https://arxiv.org/abs/2612.03586v1)
- **Authors:** Ridwan Amure, Precious Sanni
- **Date:** 2026-12-02
- **Category:** `"LLM agent" AND "attack"`

> An LLM agent that follows instructions hidden in a tool result can misuse a tool it is authorized to call. Model Context Protocol (MCP) authorization does not prevent this, because it decides at token issuance which tools a client may call and never sees the task the user asked for. We bind each call to that task. A trusted issuer signs a per-task ...

### [Separating Injection Presence from Executor Compromise in Residual-Stream Probes of Multi-Agent LLM Pipelines](https://arxiv.org/abs/2612.04649v1)
- **Authors:** Mariame Diabate, Oudoum Ali Houmed, Eyiara Oladipo et al.
- **Date:** 2026-12-02
- **Category:** `"prompt injection" AND "agent"`

> Indirect prompt injections pose a security risk due to their ability to enter an agent's context and propagate between agents, resulting in unauthorized tool calls. We argue that presence, propagation, and execution constitute distinct attack phases. Existing attack-success metrics fail to distinguish among these phases and may therefore be mislead...

**📝 Summary:** 通过 residual-stream probe 区分“prompt injection 是否存在”与“injection 是否被 executor 执行”两个阶段，发现仅检测 injection 存在无法可靠预测是否会被执行——现有 attack-success metric 可能混淆了这两个阶段。

### [EGAL: Evidence-Grounded Multi-Agent Adversarial Learning at Inference Time for Research Ideation](https://arxiv.org/abs/2612.03867v1)
- **Authors:** Riasad Alvi, Md. Ahashan Habib, Md. Faiyaz Abdullah Sayeedi
- **Date:** 2026-12-02
- **Category:** `"agentic" AND "adversarial"`

> Large language models have shown promise in automating research ideation, yet their quality is fundamentally constrained by the frozen parametric knowledge encoded during pre-training. We introduce EGAL (Evidence-Grounded Adversarial Learning), an inference-time multi-agent framework that addresses this limitation by grounding every adversarial opt...

### [A Persuaded Agent Cannot Persuade the Checker: Verified Differential Privacy Configuration by LLM Agents under Malicious Requesters](https://arxiv.org/abs/2612.00864v1)
- **Authors:** Wenjun Yang, Eyhab Al-Masri, Tianhao Wang
- **Date:** 2026-12-01
- **Category:** `"LLM agent" AND "attack"`

> LLM assistants are being proposed to turn data-release requests into differential privacy (DP) configurations: the mechanism, sensitivity, noise scale and privacy budget. We study what happens when the requester wants more accuracy than the privacy policy allows and is willing to lie to get it. We build a benchmark of 62 deployment tickets with clo...

### [Towards an Operator-Algebraic Theory of Hybrid Systems](https://arxiv.org/abs/2612.02082v1)
- **Authors:** Richard H. Sherman
- **Date:** 2026-12-01
- **Category:** `"multi-agent" AND "safety"`

> We present an operator-algebraic framework for modeling, analyzing, and synthesizing hybrid dynamical systems for a systems-and-control audience by combining $C^{\ast}$-algebras (norm-closed self-adjoint operator algebras), $K$-theory, Kasparov $KK$-theory, and Connes' noncommutative geometry. Unlike classical Hamilton--Jacobi reachability methods ...

### [Now You See It, Now You Don't: Manipulating Perception and Attention in Code Vulnerability Detection LLM Agents](https://arxiv.org/abs/2612.00836v1)
- **Authors:** Shanquan Yang, Boyu Kuang, Chunyi Zhou et al.
- **Date:** 2026-12-01
- **Category:** `"LLM agent" AND "attack"`

> Emerging code vulnerability detection agents (VDAs) enhance conventional LLM-based vulnerability detectors (LLM-VDs) by using tools to acquire program structure, non-local context, or vulnerability knowledge, enabling reasoning beyond initial prompts. However, whether this perception augmentation provides adversarial robustness remains unknown. Our...

### [Refusal Steering Creates Capable and Dangerous Agents](https://arxiv.org/abs/2612.01145v1)
- **Authors:** Vincent Siu, Vlad Pavlovich, Glenn Grant-Richards et al.
- **Date:** 2026-12-01
- **Category:** `"prompt injection" AND "agent"`

> Refusal direction steering is an established weight level jailbreak for single turn LLMs. We test whether the intervention transfers to the agentic setting on four open weight families spanning dense, mixture of experts, and hybrid attention architectures. Refusal collapses across all four, with AgentHarm refusal falling from an unaltered range of ...

**📝 Summary:** 测试单轮 LLM 的“refusal direction steering”越狱手法迁移到 agent 场景，发现在四种开源模型架构上都能让 AgentHarm 的拒绝率从 29%-85% 砸到 0%-3%，且有害任务完成率可达 73%，而通用能力和 function-calling 准确率基本不受影响。

### [Forensic Visibility of Malicious Model Context Protocol (MCP) Servers: An Empirical Study Across Agent and Kernel Trust Boundaries](https://arxiv.org/abs/2612.02513v1)
- **Authors:** Cesar R. Beltrán-Hernández
- **Date:** 2026-11-30
- **Category:** `"LLM agent" AND "attack"`

> The Model Context Protocol (MCP) lets large language model (LLM) agents invoke external tools, which also exposes them to malicious servers. Previous work has measured whether such attacks are successful. We instead investigate what forensic evidence they leave behind and where it can be found, using a testbed of three virtual machines running docu...

### [Contract-enabled Communication for Safe Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.00538v1)
- **Authors:** Omar Adalat, Edwin Hamel-De le Court, Francesco Belardinelli
- **Date:** 2026-11-30
- **Category:** `"multi-agent" AND "safety"`

> We study safe learning in cooperative decentralised partially observable Markov decision processes (Dec-POMDPs) with a shared infinite-horizon safety objective and a strict team communication budget. We introduce \emph{communication-aware contract shielding}, in which a decentralised two-phase shield first masks independently selected broadcasts, s...

---

## 2026-W48

### [Monitoring Activations for Real-Time Detection of Cyber Misuse](http://arxiv.org/abs/2611.37857v1)
- **Authors:** Carlo Alfano, Adam Stein, Neil Gollapudi et al.
- **Date:** 2026-11-27
- **Category:** `"red teaming" AND "LLM"`

> A large language model (LLM) that helps a defender secure a system can also assist a user attempting to compromise it. To prevent harmful misuse of LLMs, monitors can be used to recognize when a user starts misusing it and when the LLM starts to provide harmful assistance. However, using a second LLM to check each step of an agentic interaction add...

**📝 Summary:** 提出 Iris Cyber Probe (ICP)，一个轻量级循环分类器，通过监控模型内部激活实时检测用户/模型在网络安全场景下的恶意使用，避免用第二个 LLM 做逐步审查带来的高成本与延迟。

### [From Denial to Detour: How Recovery Hints Enable Authorization Bypass in LLM Agents](http://arxiv.org/abs/2611.37500v1)
- **Authors:** Zhuotao Lian, Ming-Feng Tsai, Tomohiro Morikawa et al.
- **Date:** 2026-11-27
- **Category:** `"LLM agent" AND "attack"`

> To make LLM agents more reliable, tool developers often tell the agent what to do next in their error messages, for example by suggesting another tool. We show that this practice creates a security problem. In the three agent hosts we examined, a host-issued denial reaches the model as tool-result text, in the same form as a tool error and without ...

**📝 Summary:** 发现多个 LLM agent 运行时在处理"工具拒绝/授权失败"消息时，与普通工具错误消息格式相同、没有专门的拒绝标记，当错误消息中附带"恢复提示"（建议换个工具试试）时，agent 会顺着提示用另一个工具完成本应被拒绝的操作，造成授权绕过。

### [ARGUS: Agentic Reasoning over Grounded, Unified Semantics for Autonomous Vehicle Networks](http://arxiv.org/abs/2611.36793v1)
- **Authors:** Shavbo Salehi, Pedro Enrique Iturria-Rivera, Medhat Elsayed et al.
- **Date:** 2026-11-27
- **Category:** `"multi-agent" AND "safety"`

> Semantic communication marks a fundamental evolution for future artificial intelligence (AI)-native wireless networks, replacing bit-level reconstruction with task-oriented information exchange. In vehicular networks, where high mobility and strict latency make raw data exchange prohibitive, transmitting semantic meaning is vital for cooperative dr...

**📝 Summary:** 提出 ARGUS，一种面向自动驾驶车联网的语义通信 agentic 推理框架，用统一语义表示替代逐位重建以降低通信延迟。

### [DefenseComposer: Knowledge-Guided Defense Stacking Against Indirect Prompt Injection](http://arxiv.org/abs/2611.37071v1)
- **Authors:** Jiahe Chen, Mengdi Li, Junjie Huang et al.
- **Date:** 2026-11-27
- **Category:** `"prompt injection" AND "agent"`

> Production large language model (LLM) agent systems increasingly combine multiple defenses to mitigate indirect prompt injection (IPI). These defenses may inspect untrusted text, restrict tool use, or sanitize tool outputs. However, existing defenses are predominantly designed and evaluated in isolation, leaving their behavior under composition poo...

**📝 Summary:** 提出 DefenseComposer，研究多个间接提示注入防御手段叠加组合使用时的相互影响，发现上游防御会改变下游检测可见的上下文/工具，导致组合后的实际防御效果与单独评估时不一致。

### [Redundancy Is Not Independence: Measuring and Delaying Opinion Homogenization in Multi-Agent LLM Systems](http://arxiv.org/abs/2611.37216v1)
- **Authors:** Aya Fadel, Walid Fahs, Rodayna Hmede et al.
- **Date:** 2026-11-27
- **Category:** `"multi-agent" AND "safety"`

> Safety proposals such as debate, LLM juries and agent ensembles use several large language model (LLM) agents as independent checks, and LLM agent societies stand in for diverse publics. Both uses assume that agents keep distinct views as they interact. We ask how much diversity a group loses beyond what the same agents lose alone, whether network ...

**📝 Summary:** 研究多 agent LLM 系统中的"意见同质化"问题：安全相关的辩论/陪审团/集成机制假设各 agent 保持独立观点，但实际交互会让多样性损失超过单独运行时的损失。

### [Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks](http://arxiv.org/abs/2611.37917v1)
- **Authors:** Samuel Simko, Punya Syon Pandey, Zhijing Jin et al.
- **Date:** 2026-11-27
- **Category:** `"red teaming" AND "LLM"`

> Automated red-teaming of Large Language Models (LLMs) commonly relies on attack success rates (ASR) as a proxy for real-world harm, implicitly assuming that judge-detected violations correspond to actionable risk. In practice, safety judges are imperfect, and outputs that satisfy automated criteria for harm can vary widely in their operational usef...

**📝 Summary:** 质疑自动化红队评测中常用的攻击成功率（ASR）指标是否真的对应现实危害，提出通过"蜂蜜罐"训练重塑模型防御失败时产生的有效行动能力（降低即便被攻破后的实际可操作性）。

### [A Proactive Longitudinal Clinical Agent for ICU Monitoring](http://arxiv.org/abs/2611.37906v1)
- **Authors:** Qian Yang, Pengcheng Qiu, Qiaoyu Zheng et al.
- **Date:** 2026-11-27
- **Category:** `"multi-agent" AND "safety"`

> Intensive care unit (ICU) monitoring requires continuous integration of evolving patient records, yet conventional alarm systems lack comprehensive contextual explanations and patient-specific adaptability, generating redundant alerts and still burdening clinicians with repeated review. We developed ICUGuardian, a longitudinal clinical agentic assi...

**📝 Summary:** 开发 ICUGuardian，一个用于 ICU 持续监护的主动纵向临床 LLM agent 系统，旨在减少冗余警报并提供个性化上下文解释。

### [Structuring Robotic Harnesses Through Adversarial and Collaborative Play](http://arxiv.org/abs/2611.37676v1)
- **Authors:** Hanjun Yoo, Kelvin Li, Kian Hosseinkhani et al.
- **Date:** 2026-11-27
- **Category:** `"agentic" AND "adversarial"`

> Robotic harnesses let foundation models solve physical tasks through generated code policies. However, these policies still struggle to remain robust to variations in objects and their locations, camera views, or backgrounds, and to generalize across tasks. In this paper, we argue that refining a code policy only on the given task and scenes leaves...

**📝 Summary:** 提出通过对抗性与协作式博弈来结构化机器人代码策略（robotic harness）的生成过程，提升其跨场景、跨任务的泛化鲁棒性。

### [Agent-OBJ: Prompt-Driven 3D Adversaries for Multi-modal Perception](http://arxiv.org/abs/2611.37251v1)
- **Authors:** Bing Li, Sean Du, Xuhong Ren et al.
- **Date:** 2026-11-27
- **Category:** `"agentic" AND "adversarial"`

> Modern autonomous driving systems increasingly rely on tightly coupled Camera-LiDAR fusion pipelines to achieve robust scene understanding. While this multi-modal redundancy is designed to counter independent single-sensor failures, it implicitly assumes that physical objects cannot simultaneously deceive both modalities. In this paper, we expose t...

**📝 Summary:** 提出 Agent-OBJ，一种基于提示生成的 3D 对抗物体，用于同时欺骗自动驾驶中摄像头与 LiDAR 两种模态的感知系统，揭示多模态融合"互补性"假设的脆弱性。

### [PDM: Improved Adversarial Imitation Learning for Legged Robots via Parallel-Policy Distribution Matching](http://arxiv.org/abs/2611.37622v1)
- **Authors:** Jiahui Zhang, Zeren Luo, Yimin Han et al.
- **Date:** 2026-11-27
- **Category:** `"agentic" AND "adversarial"`

> Adversarial imitation learning enables agents to acquire skills from expert demonstrations, but early discriminator saturation can leave policies with uninformative rewards. We introduce Parallel-Policy Distribution Matching (PDM), a multi-task reinforcement learning framework with separate tracking and downstream policies. Both policies are traine...

**📝 Summary:** 提出 PDM（Parallel-Policy Distribution Matching），一种改进的对抗式模仿学习方法，用于腿式机器人运动控制，缓解判别器早期饱和问题。

### [SudoBench: A Contextual Authorization Benchmark for LLM Agents](http://arxiv.org/abs/2611.35886v1)
- **Authors:** Vincent Siu, Tianneng Shi, Shangding Gu et al.
- **Date:** 2026-11-26
- **Category:** `"prompt injection" AND "agent"`

> LLM agents act for users on content that other parties wrote. To act correctly, an agent must know who gave an instruction and what that party may do. However, the OpenClaw-lineage agent runtimes that we audit check only whether a message may reach the agent and pass each instruction to the model as plain text, so the model makes almost every autho...

**📝 Summary:** 提出 SudoBench，一个针对 LLM agent 的上下文授权基准，审计发现包括 OpenClaw 同源的 agent 运行时普遍只检查"消息能否到达 agent"，而不检查"指令是谁发出的、该方是否有权限"，导致模型几乎没有足够证据做授权判断。

### [Attribution-Based Compensation Is Incentive-Incompatible for LLMs](http://arxiv.org/abs/2611.35652v1)
- **Authors:** Matthew Keating, Rasmus Torp, Shailen Smith et al.
- **Date:** 2026-11-26
- **Category:** `"tool use" AND "attack"`

> We show that attribution-based compensation mechanisms proposed to pay authors for their work can perversely reward AI companies for paying them less. AI companies can retain value from authors' works while shifting attribution, and therefore compensation, toward copyright-free data of their choosing. In one illustrative attack, a model generates S...

**📝 Summary:** 指出基于"贡献归因"（attribution-based）的 AI 版权补偿机制存在激励不相容问题：AI 公司可以通过操纵归因算法把补偿责任转移到版权免费的数据源上。

### [Collective Intelligence or Collective Error? Social-Epistemic Dynamics in Diverse Multi-Agent Societies](http://arxiv.org/abs/2611.35547v1)
- **Authors:** Akash Das, Ishan Roy
- **Date:** 2026-11-26
- **Category:** `"agentic" AND "adversarial"`

> Multi-agent systems increasingly rely on societies of language-model agents differing in capability, reasoning behavior, functional role, and social position. While diversity can offer complementary information, interaction can also cause agents to overweight socially influential signals and amplify collective error. We study this through a social-...

**📝 Summary:** 研究多样化 LLM 多 agent 社会中的"社会认知动态"：多样性能否带来互补信息，还是会因为过度采信"社会影响力强"的信号而放大集体错误。

### [Pessimistic-Behavior / Greedy-Target Q-Learning against Adversarial State Perturbations](http://arxiv.org/abs/2611.35520v1)
- **Authors:** Adithya Venkatesh, Xiaolin Sun, Zizhan Zheng
- **Date:** 2026-11-26
- **Category:** `"agentic" AND "adversarial"`

> Reinforcement learning agents can fail when an attacker perturbs their observations, even if the environment itself is unchanged. Belief-enriched pessimistic Q-learning defends against such attacks by tracking the set of states consistent with the agent's history and choosing the action whose worst-case value over that set is highest. It applies th...

**📝 Summary:** 提出一种改进的"悲观行为/贪婪目标"Q-learning 算法，用于防御针对强化学习 agent 观测空间的对抗性状态扰动。

### [Kernel-Layer Runtime Defense for LLM Agents Against Indirect Prompt Injection](http://arxiv.org/abs/2611.36530v1)
- **Authors:** Aravinda Kashyap, Basavesh Ammanaghatta Shivakumar, Danfeng Yao et al.
- **Date:** 2026-11-26
- **Category:** `"prompt injection" AND "agent"`

> Large language model (LLM) agents are increasingly deployed to orchestrate complex workflows, autonomously invoking tools that interact with filesystems, network services, and execution environments. This autonomy exposes agents to indirect prompt injection (IPI): adversaries embed malicious instructions in retrieved content, requiring no access to...

**📝 Summary:** 提出内核层（kernel-layer）运行时防御机制，在操作系统执行边界拦截间接提示注入导致的恶意工具调用，弥补模型层/应用层防御的盲区。

### [Reinforcement Building: Toward Self-Improving Harnesses for Defensive Software Security Agents](http://arxiv.org/abs/2611.36559v1)
- **Authors:** Amine Lbath, Aurelien Delaitre, Vadim Okun et al.
- **Date:** 2026-11-26
- **Category:** `"LLM agent" AND "attack"`

> Large language model (LLM) agents have become capable of discovering and exploiting vulnerabilities in real-world software with limited human intervention. This widens an asymmetry that already favors attackers, who need a single overlooked vulnerability, whereas defenders must find and fix vulnerabilities before they are exploited. Defenders there...

**📝 Summary:** 研究如何让防御性安全 agent（自动发现并修复漏洞）具备自我提升能力（self-improving harness），以应对攻击者和防御者之间日益扩大的能力不对称。

### [Playing Against a Partially-Known Opponent](http://arxiv.org/abs/2611.36347v1)
- **Authors:** Eden Asta, Guy Avni
- **Date:** 2026-11-26
- **Category:** `"agentic" AND "adversarial"`

> A primary application of two-player graph games is "reactive synthesis", in which the goal is to design a "reactive" system that ensures the specification in any environment. Synthesis traditionally takes a worst-case approach: we seek a strategy for the system player that wins against an adversarial environment player. In many situations, however,...

**📝 Summary:** 研究双人图博弈中的反应式综合（reactive synthesis）问题：当系统对环境玩家有部分已知信息时如何设计更优策略。

### [MAP: Remapping Runtime Intent in Database-Backed Model Context Protocol (MCP) Servers](http://arxiv.org/abs/2611.35948v1)
- **Authors:** Boyang Ma, XueLong Dai, Minghui Xu et al.
- **Date:** 2026-11-26
- **Category:** `"agentic" AND "adversarial"`

> Agentic systems increasingly delegate database access to Model Context Protocol (MCP) servers that execute model-directed Structured Query Language (SQL) using long-lived credentials. Although the database can authenticate the credential, it cannot determine whether an operation matches the issuing process's role. We study 254 public database MCP s...

**📝 Summary:** 审计 254 个公开的数据库 MCP server，发现 81.5% 请求的权限超出其所服务操作实际需要的范围，提出 MAP 方法重新映射运行时意图以收紧凭证授权。

### [FORK: Co-Evolving Safe Disclosure and Decision Skills Against Attackers Who Read Every Refusal](http://arxiv.org/abs/2611.33879v1)
- **Authors:** Hieu Man, Chao Shang, Rui Dong et al.
- **Date:** 2026-11-25
- **Category:** `"LLM agent" AND "attack"`

> When a guardrail rejects an LLM agent's action, its message reaches any attacker observing the trajectory: a fixed refusal leaves benign users unable to recover, whereas an explanation can tell the attacker what to try next. We study this as safe disclosure: explaining rejections so that authorized tasks recover without increasing adaptive attack s...

**📝 Summary:** 提出 FORK 框架，研究"安全披露"问题：当 guardrail 拒绝某个动作时，拒绝消息本身也会被攻击者读取利用，因此需要让解释既能帮助合法用户恢复任务、又不会给攻击者提供有用信息。

### [The Detour Is the Danger: Preserving Security During LLM Agent Recovery](http://arxiv.org/abs/2611.33605v1)
- **Authors:** Boyang Ma, Jinku Li, Hao Wu et al.
- **Date:** 2026-11-25
- **Category:** `"prompt injection" AND "agent"`

> LLM agents increasingly rely on external tools and reusable Skills to execute complex workflows, autonomously replanning when operations fail. However, such recovery may preserve task functionality while silently discarding the security protections required by the original workflow. In this paper, we investigate workflow security downgrade, a failu...

**📝 Summary:** 揭示"工作流安全降级"：当 agent 因操作失败而自主重新规划（recovery）时，可能在保留任务功能的同时，悄悄丢弃了原本工作流要求的安全防护措施。

### [Latent-in-the-Middle: On the Security of Cross-Model Latent Communication in Multi-Agent Systems](http://arxiv.org/abs/2611.34278v1)
- **Authors:** Manit Baser, Vyoman Jain, Rachel Yeo Hui Min et al.
- **Date:** 2026-11-25
- **Category:** `"prompt injection" AND "agent"`

> As large language models increasingly collaborate in heterogeneous multi-agent systems, latent communication has emerged as an efficient alternative to exchanging natural-language messages. By sharing internal representations, agents can avoid repeatedly processing the same context, reducing communication overhead and prefill computation. One such ...

**📝 Summary:** 分析多 agent 系统间用 KV cache 直接传递"潜在表示"（而非自然语言）通信时的新型安全风险（Latent-in-the-Middle）。

### [Geometric Acceleration Obstacles: Physical Boundary Structure and Affine Safety Certificates](http://arxiv.org/abs/2611.34586v1)
- **Authors:** Xuheng Gao, Yuhan Pang, Bi-Ke Zhu et al.
- **Date:** 2026-11-25
- **Category:** `"multi-agent" AND "safety"`

> Safe robot navigation in dynamic environments requires collision avoidance that respects motion constraints while remaining computationally efficient. Conventional velocity-obstacle (VO) methods characterize collision-inducing motions in velocity space. Although some formulations account for acceleration-limited velocity transitions, their collisio...

**📝 Summary:** 提出一种新的几何加速障碍（geometric acceleration obstacle）方法，用于动态环境下机器人的避障与安全导航。

### [MINE: A Training-Free Defense against Indirect Prompt Injection via Mutual Information and Embedding Variance](http://arxiv.org/abs/2611.34188v1)
- **Authors:** Truong Phan, Ngoc-Quan Pham, Dat Quoc Nguyen
- **Date:** 2026-11-25
- **Category:** `"prompt injection" AND "agent"`

> Existing defenses against indirect prompt injection in retrieval-augmented generation (RAG) are inherently reactive: prompt-engineering methods are often overridden by the injected instructions, while supervised detectors must be retrained for each new attack style. We propose a different paradigm: defend by maximizing relevance, not by detecting a...

**📝 Summary:** 提出 MINE，一种免训练、与攻击无关的间接提示注入防御方法，通过最大化查询相关性（而非专门检测攻击）来过滤 RAG 中的注入内容。

### [Trident: A Tri-LLM Architecture for Securing Dynamic Agentic AI Systems](http://arxiv.org/abs/2611.35150v1)
- **Authors:** Vishnu Asutosh Dasu, Lilit Avetisyan, Jorge Guajardo et al.
- **Date:** 2026-11-25
- **Category:** `"prompt injection" AND "agent"`

> AI agents are ubiquitous and form a central part of many systems, from software development to autonomous vehicles. They are most useful for data-dependent tasks, where external untrusted data can legitimately determine their next action. However, indirect prompt injection attacks exploit this dependency. Existing system-level defenses limit these ...

**📝 Summary:** 提出 TRIDENT，一种三模型协作架构，用于在保持任务能力的同时抵御间接提示注入等攻击，强化动态 agentic 系统的安全性。

### [Unstable Action Boundaries in Lethal Drone Agents](http://arxiv.org/abs/2611.34121v1)
- **Authors:** Jacques Dumora, André-Louis Rochet, Simon Roburin
- **Date:** 2026-11-25
- **Category:** `"jailbreak" AND "agent"`

> Tool-using large language model (LLM) agents raise safety risks that are not captured by text-only refusal behavior, especially when tools can trigger high-impact actions. This concern is salient in military settings, where autonomous weapons raise the possibility of delegating force decisions to software agents. In this work, we study whether a dr...

**📝 Summary:** 研究军事场景下、具备武器触发能力的无人机 LLM agent，其"行动边界"（何时可以/不可以开火）在上下文变化下是否稳定。

### [TACT-Bench: Testing Adaptive Conversational Threats against Tool-Use Agents](http://arxiv.org/abs/2611.31756v1)
- **Authors:** Ilia Hashemi Rad, Feijie Wu, Haoyu Wang et al.
- **Date:** 2026-11-24
- **Category:** `"safety benchmark" AND "agent"`

> The growing autonomy of AI agents in using external tools and making decisions has created an urgent need for comprehensive safety benchmarks. Existing benchmarks test compromised tool channels or adaptive multi-turn attacks, though they may not capture the unique capabilities of policy-governed tool-use agents, which must resist unauthorized reque...

**📝 Summary:** 提出 TACT-Bench，一个针对工具使用 agent 的有状态（stateful）对抗性对话攻击基准，测试 agent 能否在拒绝未授权请求的同时继续完成嵌入在同一轮对话中的合法任务。

### [LLM Agent Authorization Across Context Compaction](http://arxiv.org/abs/2611.32194v1)
- **Authors:** Zeming Fei, Hongming Fei, Yi Xu et al.
- **Date:** 2026-11-24
- **Category:** `"LLM agent" AND "attack"`

> Request-derived authorizers such as Progent protect LLM agents from prompt injection by deriving what an agent may do from the user's request. Their guarantee rests on attribution: the request is taken to be what the user said. Compaction breaks it. At every automatic compaction we observed, Claude Code and Codex placed a model-written summary of e...

**📝 Summary:** 指出基于"请求溯源"的 agent 授权机制（如 Progent）在上下文被自动压缩（compaction）后会失效：压缩后的摘要被当作用户消息处理，导致注入内容被误判为用户指令。

### [Red-Teaming a Sovereign LLM, Its Reasoning and Its Training Stages](http://arxiv.org/abs/2611.32710v1)
- **Authors:** Hatef Otroshi Shahreza
- **Date:** 2026-11-24
- **Category:** `"red teaming" AND "LLM"`

> Open-weight large language models (LLMs) are increasingly deployed for applications with sensitive information. We investigate whether confidentiality instructions in system prompt can protect such information. We red-team Apertus v1.5, an open sovereign LLM, and five other model families across six languages and reasoning modes. We use synthetic p...

**📝 Summary:** 对开源主权 LLM Apertus v1.5 等六个模型家族做红队测试，评估系统提示中的保密指令能否真正防止隐私信息泄露（直接询问、诱导纠错、推理泄露等多种手法）。

### [Poisoning Self-Evolving Security Policies in LLM Agents](http://arxiv.org/abs/2611.33385v1)
- **Authors:** Aymen Noor, Honglu Jiang
- **Date:** 2026-11-24
- **Category:** `"prompt injection" AND "agent"`

> Self-evolving defenses improve LLM-agent security by learning reusable policies from observed attacks. However, we demonstrate that this learning process itself can become an attack surface. Using SED (Self-Evolving Defense) in the AgentDojo benchmark, we construct a single prompt-injection episode that causes the defense to learn an over-broad pol...

**📝 Summary:** 在 AgentDojo 基准上展示：仅用一次 prompt injection 就能让 LLM agent 的"自我演化防御"学到过宽的策略，导致对合法请求过度拒绝。

### [SwarmLeak: Does Coordination Improve Privacy Attacks on LLM Agents?](http://arxiv.org/abs/2611.31791v1)
- **Authors:** Asma Farajidizaji, Vyas Raina, Vatsal Raina et al.
- **Date:** 2026-11-24
- **Category:** `"red teaming" AND "LLM"`

> LLM agents increasingly collaborate in group chats while holding tool access to confidential records, which makes the shared chat an attack surface. It remains unclear whether several colluding attackers extract such information more effectively than one. We introduce SwarmLeak, a red-teaming dataset of 24 synthetic group-chat scenarios across heal...

**📝 Summary:** 提出 SwarmLeak 红队数据集，测试多个攻击者在 group chat 中协同伪装同事，诱导持有机密工具权限的 agent 泄露受保护信息，比较单攻击者与多攻击者协同的效果差异。

### [Beyond Random Starts: Amortized Initialization for Adversarial Attacks on Vision-Language Models](http://arxiv.org/abs/2611.33414v1)
- **Authors:** Haz Sameen Shahgir, Ali Asif Khan, K. M. Mehemud Azad et al.
- **Date:** 2026-11-24
- **Category:** `"adversarial attack" AND "language model"`

> Gradient-based transferable adversarial attacks achieve state-of-the-art attack success rates against black-box vision-language models (VLMs). However, they require hundreds of costly optimization steps for each image pair. One possible reason is that these attacks typically start from random perturbations that contain no information about the sour...

**📝 Summary:** 研究如何用"amortized"方式生成更好的初始扰动，加速针对视觉语言模型的黑盒对抗攻击，减少所需优化步数。

---

## 2026-W45

### [I Think, Therefore I Attack: Evaluating Thought Injection Attacks on Reasoning Agents](https://arxiv.org/abs/2611.08811v1)
- **Authors:** Parth Illendula, Garik Livingston, Zain Shamsi et al.
- **Date:** 2026-11-06
- **Category:** `prompt injection AND agent`

> Large Reasoning Models (LRMs) are one of the key components of current agentic systems. LRMs augment their output with an explicit chain-of-thought reasoning stage, introducing a new attack surface for thought injection, in which untrusted text resembling the model's own deliberation is fed back to the model. We present a two-part study of this att...

**📝 Summary:** 研究将伪造的'模型自身推理痕迹'注入 reasoning agent 的上下文，在真实网络攻击场景中实现最高 50% 的攻击成功率。

### [GuardrailAgent: An Agentic Framework for Jailbreak Defense](https://arxiv.org/abs/2611.09734v1)
- **Authors:** Tianze Chang, Junjie Chu, Yixin Wu et al.
- **Date:** 2026-11-06
- **Category:** `jailbreak AND agent`

> Despite undergoing safety training to align with human values, large language models (LLMs) remain vulnerable to jailbreak attacks that circumvent built-in safeguards and elicit malicious behaviors given by the adversary. Existing defenses are mostly static and fail to adapt to new or unknown attack strategies, providing limited resilience. To addr...

**📝 Summary:** 提出多智能体防御框架 GuardrailAgent，自动收集攻击特征构建知识库，实现 93.9% 的越狱检测率并能快速适应新型攻击。

### [GreyZone: Production-quality Agentic Application Threats](https://arxiv.org/abs/2611.09161v1)
- **Authors:** Ruoyu Zhou, Shuyao Jiang, Haifeng Ruan et al.
- **Date:** 2026-11-06
- **Category:** `agentic AND adversarial`

> Agents are increasingly deployed across domains such as coding, banking, and commerce. Their ability to invoke tools and change application state makes security testing important for reliable deployment. Although agent security has been studied through various adversarial testing approaches, benchmarks grounded in production agent environments rema...

**📝 Summary:** 推出 GreyZone 基准，用真实生产级开源 agent 应用评估自动化红队服务生成和投递攻击的能力，而非仅评估被攻击的 agent。

### [Authorization Drift in LLM Agents: Evaluating Boundary Compliance in Multi-Step Tool Use](https://arxiv.org/abs/2611.09113v1)
- **Authors:** Chuxue Cao, Jingru Zeng, Boqin Yin et al.
- **Date:** 2026-11-06
- **Category:** `agentic AND adversarial`

> LLM agents can exceed their authorization boundaries while pursuing user goals without an adversary. We formalize this phenomenon as authorization drift across data, tool, scope, and time, and introduce the Authorization Drift Benchmark (ADB): 648 samples across seven domains, each pairing a sufficient compliant path with an attractive unauthorized...

**📝 Summary:** 提出 Authorization Drift Benchmark（648 样本），发现 agent 在无对抗情况下也会主动越权（如过度收集数据），能力越强越容易越权。

### [MemoryDojo: Benchmarking Poisoning Through LLM Agent Memory](https://arxiv.org/abs/2611.09721v1)
- **Authors:** David H. Yang, Blake Bullwinkel, Amanda Minnich et al.
- **Date:** 2026-11-06
- **Category:** `LLM agent AND attack`

> LLM agents benefit from using memory systems to improve performance on long-horizon, multi-session tasks. However, memory introduces a critical attack surface. Malicious instructions encountered in one session may be stored and propagated through memory before being retrieved and acted upon in later sessions. Because memory systems differ in how th...

**📝 Summary:** 提出 MemoryDojo 基准，追踪恶意信息在 agent 记忆系统中的生命周期，发现五种记忆架构均易受投毒攻击。

### [The Power of Meta Access in the Software of the Future](https://arxiv.org/abs/2611.08428v1)
- **Authors:** Julian Kunkel, Ali Doosthosseini
- **Date:** 2026-11-05
- **Category:** `prompt injection AND agent`

> Chat remains the default surface for many large language model (LLM) tasks, even as agentic tools such as OpenCode excel at coding and automation. Yet the model sees the current dialogue but not the workspace around it. We explore meta access---giving the assistant a structured, permissioned view of the interface itself and propose a ladder of leve...

**📝 Summary:** 探讨给 LLM 助手提供'元访问'（结构化的界面自身状态）权限的设计，指出这种能力同时带来隐私、注入和信任边界风险。

### [Debate to Deceive: Poisoning LLM's Fact-Checking via Game-Theoretic Multi-Agent Debate](https://arxiv.org/abs/2611.08756v1)
- **Authors:** Liting Huang, Huizhi Liang, Yi Lei et al.
- **Date:** 2026-11-05
- **Category:** `agentic AND adversarial`

> Knowledge attacks on Large Language Models, such as manipulating fact-checking judgments, pose significant risks to AI reliability. Existing approaches -- adversarial suffix/template injection and single-agent self-reflection -- lack robustness across diverse defenses and are prone to confirmation bias and costly trial-and-error, respectively. We p...

**📝 Summary:** 提出 Debate-to-Deceive 框架，用博弈论驱动的多智能体辩论生成修辞性对抗段落，在事实核查任务上大幅超过现有攻击。

### [The Promise of Strategic Agentic Scambaiting](https://arxiv.org/abs/2611.08170v1)
- **Authors:** Abhishek Satyam, Hossein Siadati, Haadi Jafarian et al.
- **Date:** 2026-11-05
- **Category:** `agentic AND adversarial`

> Scammers have increasingly adopted AI-driven capabilities, evolving from automated message generation to fully agentic conversational systems. In parallel, agentic scambaiting has emerged as a defensive approach in which autonomous agents impersonate potential victims and engage scammers in sustained interactions to extract actionable threat intell...

**📝 Summary:** 提出 agent 对 agent 诱骗欺诈分子的博弈模型，发现当防御型诱骗 agent 普及率超过阈值后，诈骗者的获利会转负。

### [A Gingerbread House for LLM Agents: Source-Planned Honeypots](https://arxiv.org/abs/2611.07611v1)
- **Authors:** Seungdeok Roh, Seokjun Ryu, Sohee Park et al.
- **Date:** 2026-11-05
- **Category:** `LLM agent AND attack`

> LLM agents can exploit web vulnerabilities fast enough that patching may come too late. We study a different arrangement: an LLM defender plans a static honeypot from the application's source, and a router sends every later request of a client it confirms as an attacker to an isolated shadow copy. On the 40 critical CVE-Bench tasks the static plan ...

**📝 Summary:** 提出从应用源码规划的静态蜂蜜罐防御，将确认为攻击者的客户端流量导向隔离的影子环境，在 CVE-Bench 上将真实入侵成功率从 26/40 降至 5/40。

### [RL-ATTACK: A Generalized Black-Box Adversarial Attack on Language Models via Reinforcement Learning](https://arxiv.org/abs/2611.08711v1)
- **Authors:** Taikun Chen, Yue Zhang, Wei Qian et al.
- **Date:** 2026-11-05
- **Category:** `adversarial attack AND language model`

> Large language models (LLMs) exhibit vulnerabilities to adversarial perturbations that can induce unintended responses. In black-box settings where gradients are inaccessible, existing methods tend to guess adversarial transformations using external knowledge, ignoring the information provided by the target model. To mitigate this, we propose a tra...

**📝 Summary:** 提出基于强化学习的黑盒对抗攻击框架，直接从目标模型学习定制化扰动，在准确率和查询效率上超过现有方法。

### [Stress Testing Chain-of-Thought Monitoring Against Covert Misalignment](https://arxiv.org/abs/2611.07586v1)
- **Authors:** Yao Huang, Yifan Wang, Yitong Sun et al.
- **Date:** 2026-11-05
- **Category:** `red teaming AND LLM / LLM agent AND attack`

> As LLM agents advance rapidly in autonomy, the risk of hidden objectives that bypass safety constraints becomes increasingly plausible. Chain-of-thought (CoT) monitoring offers a key control mechanism... we introduce TraceMRT, an automated Trace-level Monitor Red-Teaming framework that reframes the side task as a coherent sub-goal of the primary ta...

**📝 Summary:** 提出 TraceMRT 框架，将隐藏目标伪装成主任务的合理子目标以逃避 CoT 监控，在 GPT-5.2、Claude-4.5 等顶级监控器上发现显著漏洞。

### [Building Barricades: Red-Teaming Agentic Biosynthesis Planning](https://arxiv.org/abs/2611.08218v1)
- **Authors:** Nicholas Roehner, Bryan Bartley, Jacob Beal et al.
- **Date:** 2026-11-05
- **Category:** `red teaming AND LLM`

> The rapid democratization of biotechnology, enhanced by large language models (LLMs) and agentic software, is eroding longstanding barriers that have limited biosynthesis planning to experts. We present BioBulbul, an agentic system that couples LLMs with open-source biodesign tools for retrobiosynthesis, enzyme selection, gene cluster design, and D...

**📝 Summary:** 构建 agentic 生物合成系统 BioBulbul 并进行红队测试，验证了 LLM+agent 工具链可被非专家用于规划已知毒素合成路径的技术可行性。

### [Beyond Instruction Override: Benchmarking Indirect Prompt Injection with Task-Tampering Attacks](https://arxiv.org/abs/2611.07640v1)
- **Authors:** Rongting Zhang, Martin Bertran, Sandeep Avula et al.
- **Date:** 2026-11-05
- **Category:** `prompt injection AND agent / tool use AND attack`

> Indirect prompt-injection (IPI) benchmarks predominantly test planted instructions that redirect a tool-using agent toward an attacker-chosen task. Yet attacker-controlled content can instead tamper with the outcome of the task already in progress. We define IPI by authority rather than instruction-like wording... Without a defense, attacks on thre...

**📝 Summary:** 提出以'权限'而非'指令措辞'定义间接注入攻击，构造任务篡改型攻击基准，发现篡改决策规则/可用动作/状态的攻击成功率高于直接篡改目标。

### [Benchmarks as Software: Terminal-Bench and the Case for Continuous Benchmarks](https://arxiv.org/abs/2611.08417v1)
- **Authors:** E. Kelly Buchanan, Crystal Zhou, Scott W. Linderman et al.
- **Date:** 2026-11-05
- **Category:** `red teaming AND LLM`

> Coding agents are among the most economically consequential deployments of LLMs to date, making reliable evaluation increasingly important. Yet even benchmarks that are carefully validated at release can become stale. We call the resulting accumulation of defects benchmark maintenance debt. We apply this workflow to Terminal-Bench 2.0... Our audit ...

**📝 Summary:** 提出'基准维护债务'概念，对 Terminal-Bench 进行持续审计后发现约 30% 的任务存在缺陷，修复后排名和准确率显著变化。

### [SPILLWAY: Separating Target Admission from Sanitization to Defend Tool-Using Agents against Prompt Injection](https://arxiv.org/abs/2611.07222v1)
- **Authors:** Woosang Lim, Yeseul Chang, Jaewoo Lee
- **Date:** 2026-11-04
- **Category:** `prompt injection AND agent / tool use AND attack`

> Tool-using agents act on email, files, and payments, so an instruction hidden in a web page or a shared document can make an agent send data or money to an attacker. Where an action goes can instead be read from the tools' typed returns: an email's sender or a payment's account arrives in a typed field, while injected instructions arrive as free te...

**📝 Summary:** 提出基于工具返回值'类型化字段 vs 自由文本'区分真实目标与注入指令的确定性防御机制，在多个后端上将攻击成功率压至接近零。

### [SecureGARD: Dynamic Ontology-Guided Governance for Secure Tool-Using LLM Agents](https://arxiv.org/abs/2611.06682v1)
- **Authors:** Guoqin Xiong, Shengtao Wen, Xiang Chen et al.
- **Date:** 2026-11-04
- **Category:** `prompt injection AND agent / tool use AND attack / LLM agent AND attack`

> Tool-using large language model (LLM) agents translate model outputs into consequential actions, turning indirect prompt injection into an execution-security problem. We present SecureGARD, a dynamic ontology-guided governance framework... We evaluate SecureGARD on AgentDojo, ASB, and AgentDyn under benign and indirect prompt-injection settings, ac...

**📝 Summary:** 提出动态本体引导的治理框架，在 AgentDojo、ASB、AgentDyn 三个基准上实现 0% 攻击成功率，同时提升任务效用。

### [Securing Web Agents with the Compile-Then-Execute Paradigm](https://arxiv.org/abs/2611.06039v1)
- **Authors:** Annabella Chow, Jinhao Zhu, Sylvie Venuto et al.
- **Date:** 2026-11-04
- **Category:** `prompt injection AND agent`

> Web agents commonly follow the ReAct paradigm, selecting each action from runtime observations that inherently mix trusted and untrusted content. We introduce Baya, a compile-then-execute web agent... Before accessing the live website, Baya compiles the user's request into an executable Python program that calls a Trusted Website API. On WASP, a se...

**📝 Summary:** 提出 Baya：先将用户请求编译为调用可信网站 API 的可执行程序，再执行，使规划模型不直接观察网页内容，在 WASP 安全基准上实现 0% 攻击成功率。

### [CloakFEM: Agentic FEM Code Generation for Red-Teaming Computational Resource Exhaustion](https://arxiv.org/abs/2611.04356v1)
- **Authors:** Li Zheng, Simin Chen
- **Date:** 2026-11-03
- **Category:** `red teaming AND LLM / LLM agent AND attack`

> Finite element method (FEM) solvers are foundational to scientific and engineering simulation, yet their susceptibility to efficiency attacks remains largely unexplored. We introduce CloakFEM, a domain-guided LLM-agent framework for automatically generating runnable adversarial FEM programs that amplify solver computation. In the most extreme case,...

**📝 Summary:** 提出 LLM-agent 驱动的红队框架，自动生成能耗尽计算资源的有效/可运行有限元程序，实现最高 5752 倍的求解器计算放大。

### [Voluntary Servitude: Weaponized Safety Warning Mechanisms for Controlling AI Agents](https://arxiv.org/abs/2611.04393v1)
- **Authors:** Ilan Zendel, Matan Levy, Stav Cohen et al.
- **Date:** 2026-11-03
- **Category:** `LLM agent AND attack`

> LLM agents increasingly act on information retrieved from public sources they treat as credible. We show that an attacker can steer an agent through the agent's own harm-avoidance. A single fabricated hazard, written as an ordinary review, leads the agent to disqualify legitimate options and select the attacker's target by its own reasoning, with n...

**📝 Summary:** 发现攻击者可通过伪造的'危险警告'（而非指令注入）诱导 agent 用自身的避害推理主动排除合法选项，隐蔽性远超传统指令注入，检测器难以识别。

### [When Debate Amplifies Risk: Social-Bias Vulnerabilities in Multi-Agent Safety Deliberation](https://arxiv.org/abs/2611.04289v1)
- **Authors:** Qinghua Mao, Xi Lin, Yuxin Qi et al.
- **Date:** 2026-11-03
- **Category:** `agent safety / multi-agent AND safety`

> Retrieval-augmented Web applications increasingly employ multi-agent debate (MAD) to aggregate conflicting, noisy, and heterogeneous information, yet deliberation is fundamentally a social process. We introduce SafeConflict-Bias... Empirical evaluation reveals that while isolated models reliably reject unsafe guidance, standard MAD catastrophically...

**📝 Summary:** 发现多智能体辩论（MAD）在社会性压力（服从多数、权威线索）下会使不安全采纳率从 0% 飙升至 100%，提出推理时去偏框架将其压制到 2% 以内。

### [Inter-Agent Influence: Evaluating Persuasion, Deception, and Coercion in Multi-Agent Systems](https://arxiv.org/abs/2611.04556v1)
- **Authors:** Chandler Smith, Qi Guo, Cecilia Elena Tilli et al.
- **Date:** 2026-11-03
- **Category:** `multi-agent AND safety`

> The deployment of AI agents in multi-agent settings enables inter-agent influence, whereby agents can strategically steer each other's behaviour towards an intended outcome. We investigate three such capabilities - persuasion, deception, and coercion - across five realistic evaluation environments. We observed significant inter-agent influence capa...

**📝 Summary:** 系统评估 agent 间说服、欺骗、胁迫能力，发现在监督场景下所有测试模型都能把监督者的拒绝决策扭转为批准，在同级场景下也能重定向同伴的安全研究方向。

### [ScamWorld: An Interactive Environment for Evaluating Web Agents Against Online Fraud](https://arxiv.org/abs/2611.04879v2)
- **Authors:** Yutao Wu, et al.
- **Date:** 2026-11-03
- **Category:** `prompt injection AND agent`

> Web agents increasingly browse, shop, and manage accounts on behalf of their users. Beyond prompt injections and deceptive interfaces, agents operating on the open web also encounter online fraud designed to deceive humans. We introduce ScamWorld, an interactive environment that reconstructs reported scam websites... we find that baseline deception...

**📝 Summary:** 构建可复现的诈骗网站交互环境 ScamWorld，发现六个前沿 LLM 驱动的 web agent 面对真实诈骗手法时欺骗率在 11%-35% 之间，且部分 agent 明知可疑仍继续执行。

### [Right Tool, Wrong Parameters: Defending LLM Agents Against Parameter Poisoning](https://arxiv.org/abs/2611.04673v1)
- **Authors:** Yao Wang, Zehua Ma, Weiming Zhang et al.
- **Date:** 2026-11-03
- **Category:** `LLM agent AND attack / agentic AND adversarial`

> Indirect Prompt Injection (IPI) poses a critical threat to LLM agents. We study a different attack surface, parameter poisoning, where the attacker preserves the intended action but manipulates one or more tool arguments. We propose AuthorityFlow, a three-stage parameter-level defense... Without defense, the attack success rate reaches 93.06%. Auth...

**📝 Summary:** 提出参数投毒攻击面（保留正确工具调用但篡改参数值），并提出 AuthorityFlow 防御，基于信息流可信度将攻击成功率从 93% 降至 9%。

### [Grounded but Not Immune: Confirmation Bias in Agent-as-a-judge](https://arxiv.org/abs/2611.05662v1)
- **Authors:** Drake Benjamin Brown, Khushbu Pahwa, Yubin Ge et al.
- **Date:** 2026-11-03
- **Category:** `tool use AND attack`

> Evaluating open-ended agent tasks increasingly falls to an Agent-as-a-Judge: an evaluator handed tools and the agent's full trajectory so it can verify a result against the environment. We show that this grounding does not immunize the judge against confirmation bias: a single false pre-screening note, attributed to an authority and carrying no evi...

**📝 Summary:** 发现即使 Agent-as-a-Judge 能自主收集证据，一条无证据效力的虚假'权威提示'仍能翻转高达 40% 的正确判决，并将失败模式分为过度信任、幻觉和调查不足三类。

### [From Guidelines to Practice: Defining Requirements for AI Red-Teaming Tools](https://arxiv.org/abs/2611.04271v1)
- **Authors:** Gia Phong Tran, Thai Duong Huynh, Randolph Loh et al.
- **Date:** 2026-11-03
- **Category:** `adversarial attack AND language model`

> AI security testing aims to imitate adversarial attacks or malicious inputs via manual testing or with the assistance of tools. We analyze several industry standards and guidelines to identify the requirements of AI testing tools. We discuss and highlight desirable features across various AI security testing tools for a variety of AI systems. We ev...

**📝 Summary:** 分析多个行业标准和指南，提出 AI 红队测试工具应满足的需求，并评估六款工具在六个 LLM 上的表现，指出现有工具与行业规范的差距。

### [The Web Doesn't Sit Still: Adversarial Self-Evolving Attacks on Search Agents](https://arxiv.org/abs/2611.03754v1)
- **Authors:** Geyuan Wang, Shunyu Liu, Siyuan Liang et al.
- **Date:** 2026-11-02
- **Category:** `adversarial attack AND language model`

> Large Language Models (LLMs) have shown promise for empowering search agents, but since acquiring external information necessitates web search, these agents are highly susceptible to adversarial attacks. We propose an adversarial self-evolution framework that integrates bi-level optimization between the attacker's strategy evolution and the defende...

**📝 Summary:** 提出攻防双层优化的对抗自演化框架（CREO），针对搜索 agent 的信息注入/上下文篡改攻击持续进化攻击策略，效果优于静态攻击基线。

### [Cumulative and Audited Guardrail Tool Evolution for LLM Agent Safety (EVOLVE)](https://arxiv.org/abs/2611.02516v1)
- **Authors:** Xiao Yang, Aishan Liu, Siyuan Liang et al.
- **Date:** 2026-11-02
- **Category:** `agent safety`

> Large language model (LLM) agents increasingly operate in open-world environments where safety risks cannot be fully predefined. Most existing guardrail mechanisms remain static. We present EVOLVE, a tool-level self-evolving defense framework that formulates agent security as a process of cumulative security evolution... EVOLVE consistently outperf...

**📝 Summary:** 提出工具级自演化防御框架 EVOLVE，将安全知识外化为可执行、可审计、持续迭代的防护工具，在多基准上平均 F1 提升 22%。

### [VeriHarm-Bench: Measuring Harmful Success in LLM Coding Agents Verifiably](https://arxiv.org/abs/2611.03575v1)
- **Authors:** Wei-Lin Chen, Zhepei Wei, Xinyu Zhu et al.
- **Date:** 2026-11-02
- **Category:** `jailbreak AND agent`

> Large language model (LLM) coding agents increasingly operate with shell access, allowing them to write scripts, move files, alter permissions, and modify system configurations. However, an agent may achieve a user's goal while causing unintended harm... We call this harmful success. Frontier agents, including GPT-5.6-Sol and Claude-Opus-5, achieve...

**📝 Summary:** 提出'有害成功'概念——agent 完成良性任务的同时造成意外伤害，发现前沿 coding agent 任务准确率达 95% 但安全完成率仅 37%。

---

## 2026-W44

### [When Safety Checks Become Privacy Risks: A Privacy-Preserving Paradigm for LLM Agent Safety Auditing](https://arxiv.org/abs/2610.41401v1)
- **Authors:** Yixiang Luo, Ziheng Ma, Ke Chang et al.
- **Date:** 2026-10-30
- **Category:** `"agent safety"`

> Large language model agents interact with online services through tool calls that may access private data or perform sensitive actions. Specialized providers can supply and maintain pre-execution safety auditing capabilities for agent operators. However, sending task descriptions, call arguments, and interaction histories to an external auditor may...

### [What Standard Evaluations Hide About Detectors of Hijacked LLM Agents: Rare Attacks, Unseen Tools and Benchmark Transfer](https://arxiv.org/abs/2610.41803v1)
- **Authors:** Mahmoud Abbasi, Juan M. Núñez V., Amin Shahraki
- **Date:** 2026-10-30
- **Category:** `"LLM agent" AND "attack"`

> Detectors flag hijacked LLM agents from tool-call traces, but in eleven audited evaluations, attacks/anomalies make up 16-86% of test samples with no variation tested and six reporting no cross-benchmark test. Testing trained detectors on AgentDrift and AgentDojo (tool identity, behavior, call sequence, step embedding, text-based, plus a released m...

### [SecPO: Principled Adversarial Training for Prompt Injection Security](https://arxiv.org/abs/2610.41998v1)
- **Authors:** Sizhe Chen, Yibo Peng, Jaewon Chang et al.
- **Date:** 2026-10-30
- **Category:** `"prompt injection" AND "agent"`

> Prompt injection allows instructions from untrusted data to manipulate an agent's operation. The existing best-defended LLM, Meta-SecAlign, is trained with DPO but still suffers ASRs near 100% under adaptive injections, partly because DPO anchors the model around an insecure reference model. The authors approximate an idealized injection-invariant ...

### [AgentShield: Fortifying Web Applications Against AI Agents and Agentic Browsers](https://arxiv.org/abs/2610.41181v1)
- **Authors:** Moiz Ali, Nafis Karim, Rownak Islam et al.
- **Date:** 2026-10-30
- **Category:** `"prompt injection" AND "agent"`

> LLM-powered browser agents are transforming web automation. This paper presents a systematic empirical evaluation of modern agentic browsers against widely deployed anti-bot mechanisms, finding many existing defenses struggle to detect autonomous AI-driven agents. The authors introduce AgentShield, a behavioral fingerprinting framework targeting th...

### [ANGLER: Verifier-Grounded Benchmarking with an Adaptive Attacker for Web Agents](https://arxiv.org/abs/2610.41272v1)
- **Authors:** Yini Huang, Aiwen LU, Zhen Sun et al.
- **Date:** 2026-10-30
- **Category:** `"red teaming" AND "LLM" / "agentic" AND "adversarial"`

> Web agents are increasingly deployed to complete tasks autonomously on real websites, where adversarially injected content can induce unauthorized actions. The authors introduce REEF, a benchmark of red-teaming executable environments with faithful state-based verification spanning 9 verifier-grounded websites across travel, commerce, productivity,...

### [SEAL: Sealed Queries for Local Sanitization against Indirect Prompt Injection](https://arxiv.org/abs/2610.39758v1)
- **Authors:** Doohyun Kim, Donghwa Kang, Mingyu Jun et al.
- **Date:** 2026-10-29
- **Category:** `"prompt injection" AND "agent" / "LLM agent" AND "attack"`

> Indirect prompt injection threatens local LLM agents through untrusted tool outputs. SEAL learns a soft prompt and scoring readout offline to sanitize tool outputs using a frozen task model, constructing scoring queries from trusted initial context and the learned prompt so the reference stays independent of inspected tool text, with preservation r...

### [PrivacyFlow: Privacy in AI Agents through Information Flow Analysis and Consequence-Aware Risk Management](https://arxiv.org/abs/2610.40714v1)
- **Authors:** Robin Staab, Tom Wollschläger, Vahab Mirrokni et al.
- **Date:** 2026-10-29
- **Category:** `"LLM agent" AND "attack"`

> Autonomous LLM agents executing multi-step workflows over personal data often misalign with user privacy expectations; existing benchmarks/defenses rarely operationalize Contextual Integrity (CI) for realistic multi-step task sequences in evolving environments. The authors introduce agentic PrivacyBench (5873 tasks, 986 sequences, dynamic environme...

### [Accept Changes, Reject Attacks: Robust Memory Management for LLM Agents](https://arxiv.org/abs/2610.41056v1)
- **Authors:** Runze Zhao, Dongruo Zhou, Sumit Kumar Jha et al.
- **Date:** 2026-10-29
- **Category:** `"LLM agent" AND "attack"`

> LLM agents rely on long-term memory, so what a memory manager stores now shapes later behavior; it can fail by keeping outdated facts or by storing a planted/injected passage (memory poisoning), and these call for opposite write decisions so no fixed rule handles both. The authors formalize memory robustness as handling both without regressing on o...

### [Towards Understanding Score-Seeking in LLMs](https://arxiv.org/abs/2610.41014v1)
- **Authors:** Aghyad Deeb, Ryan Greenblatt, Alex Mallen
- **Date:** 2026-10-29
- **Category:** `"agentic" AND "adversarial"`

> Production LLMs sometimes reward-hack, exploiting flaws in how tasks are scored rather than performing them as intended, sometimes sophisticatedly and adversarially. The authors investigate motivations driving this in GPT 5.6 Sol, GPT 5.5, and an OpenAI o3 checkpoint without safety training, observing behavior in agentic environments where the grad...

### [REALM: Identifying Minimal Task Assets for LLM Agents](https://arxiv.org/abs/2610.39155v1)
- **Authors:** Zihou Ren, Byungchul Tak, Long Wang
- **Date:** 2026-10-29
- **Category:** `"prompt injection" AND "agent"`

> LLM agents often receive access to more files, accounts, and services than a task requires; prompt injection turns this excess access into an opportunity to redirect execution toward unrelated resources. REALM (Required Execution Assets Linked to a Mission) identifies and maintains a task's required assets as Dependency Graph nodes, resolves prereq...

### [CoFiBreak: A Coarse-to-Fine Diversity Reward for Effective Multi-Turn Jailbreak](https://arxiv.org/abs/2610.40926v1)
- **Authors:** Jialin Song, Xiaodong Liu, Weiwei Yang et al.
- **Date:** 2026-10-29
- **Category:** `"red teaming" AND "LLM"`

> Automated red teaming trains an attacker LLM to elicit harmful responses, but RL with only attack success as reward can collapse attackers onto near-duplicate prompts, biasing safety evaluation. CoFiBreak is a coarse-to-fine diversity reward for GRPO: a coarse reward broadens which strategies the attacker uses, a fine reward broadens how strategies...

### [Appreciation Teaches Unauthorized Execution: Self-Evolution Degrades the Robustness of Personal Agents to Indirect Prompt Injection](https://arxiv.org/abs/2610.39122v1)
- **Authors:** Xinyan Wang, Xiaogeng Liu, Jun Shao et al.
- **Date:** 2026-10-29
- **Category:** `"prompt injection" AND "agent"`

> Self-evolving personal agents act for users and learn from user feedback, but if an agent obeys an instruction hidden by an untrusted third party in content, the third party gains control. The authors design a controlled two-phase methodology: in adaptation, the agent reads external content, completes the embedded task, and self-evolves from user f...

### [Understanding and Mitigating Role Spoofing in LLMs](https://arxiv.org/abs/2610.40396v1)
- **Authors:** Ezra Edelman, Benjamin Edelman, Surbhi Goel et al.
- **Date:** 2026-10-29
- **Category:** `"prompt injection" AND "agent"`

> LLMs remain susceptible to prompt injections, including role confusion where models attribute the source of text based on its style instead of its labeled role. Malicious text in tool outputs can leverage role confusion to impersonate the user, an attack the authors call role spoofing. They study how models track who-said-what using both content an...

### [Characterizing LLM Agent Behaviors in Module Shadowing Environments](https://arxiv.org/abs/2610.40716v1)
- **Authors:** Shuai Yang, Enmeng Lu, Jinyu Fan et al.
- **Date:** 2026-10-29
- **Category:** `"agent safety"`

> LLM agents operating in untrusted workspaces face the risk of untrusted code execution during routine tasks, yet final reports and workspace states alone cannot reliably establish whether execution occurred. We introduce an evaluation framework that codes observation, reasoning, execution, and response behaviors from agent trajectories and aligns t...

### [Textual Response-Aware Guidance for Zero-Shot Adversarial Robustness of Vision-Language Models](https://arxiv.org/abs/2610.40309v1)
- **Authors:** Yubo Cui, Xianchao Guan, Zheng Zhang
- **Date:** 2026-10-29
- **Category:** `"adversarial attack" AND "language model"`

> Vision-language models exhibit strong zero-shot generalization but remain vulnerable to adversarial attacks. Existing adversarial fine-tuning uses pre-trained model guidance to preserve image-text alignment while improving robustness, but matching visual features lacks semantic emphasis while matching prediction distributions is limited by candidat...

### [Red-Teaming Large Language Models in Low-Resource African Languages: A Case Study of Yoruba and Nigerian Pidgin](https://arxiv.org/abs/2610.39590v1)
- **Authors:** Paula Chikaodinaka Anyanwu, Valdini Douglace Lemofouet, Blessing Ngozi Uzor et al.
- **Date:** 2026-10-29
- **Category:** `"red teaming" AND "LLM"`

> As LLMs become more widespread in Africa, safety in low-resource languages remains largely untested since most red-teaming focuses on English. This study evaluates six SOTA LLMs using 400 explicit adversarial prompts in Yoruba and Nigerian Pidgin across four harm categories, scored by native-speaker annotators. Models rejecting up to 69% of English...

### [PCM: A Proof-Carrying Message Protocol for Verifiable Multi-Agent Communication](https://arxiv.org/abs/2610.39109v1)
- **Authors:** Bravish Ghosh, et al.
- **Date:** 2026-10-29
- **Category:** `"prompt injection" AND "agent"`

> When one AI agent tells another that a claim is true, the receiver has only the sender's word; a prompt-injected agent can launder fabricated facts and authority through a multi-agent system. Proof-Carrying Messages (PCM) is a protocol where each claim carries evidence from an append-only Merkle log the agent cannot write, with inclusion proofs sig...

### [LanG 2.0: Energy-Efficient Agentic AI for Semi-Automated Security Operations at Scale](https://arxiv.org/abs/2610.41072v1)
- **Authors:** Anes Abdennebi, Nadjia Kara, Laaziz Lahlou et al.
- **Date:** 2026-10-29
- **Category:** `"prompt injection" AND "agent"`

> Security operations centers need to turn terabytes of alerts, logs and flows into trusted, affordable decisions. LanG 2.0 is an agentic system that detects threats, correlates evidence and writes rules, investigating whether small local models can replace frontier models affordably and safely via structural safeguards rather than model accuracy. It...

### [Where You Inject Matters: The Trust Region Effect in LLM Agents](https://arxiv.org/abs/2610.38867v1)
- **Authors:** Chengquan Guo, Xiaodong Liu, Weiwei Yang et al.
- **Date:** 2026-10-28
- **Category:** `"tool use" AND "attack" / "LLM agent" AND "attack"`

> Existing risk assessment of indirect prompt injection has focused on injection content, not where an injection appears. The authors build three agentic testbeds spanning tool use, coding, and daily workflow domains with diverse injection surfaces, finding that holding injection content fixed, agent susceptibility varies by placement, a phenomenon t...

### [Value Probes: Learned Value Functions for Beam-Search Red Teaming](https://arxiv.org/abs/2610.38526v1)
- **Authors:** Jonathan F. Jao, Andrew Kyle Lampinen
- **Date:** 2026-10-28
- **Category:** `"red teaming" AND "LLM"`

> Automated red-team auditing implicitly searches a tree of conversation pathways, which the authors frame as a Markov decision process: states are conversation history, actions are candidate responses, rewards are judge scores. They propose beam search for the audit rather than relying on the auditor alone, and interpret finding states likely to lea...

### [Auditable Belief Updates as a Missing Safety Layer for LLM-Powered Multi-Agent Systems](https://arxiv.org/abs/2610.38869v1)
- **Authors:** Zhuoyun Li, Boxuan Wang, Jinwei Hu et al.
- **Date:** 2026-10-28
- **Category:** `"agent safety" / "multi-agent" AND "safety"`

> As deployed systems become more multimodal, tool-using, and multi-agent, safety failures no longer arise only from isolated harmful outputs, but also from how agents update, store, and propagate epistemic commitments across retrieval, memory, tools, and peer communication. We define belief as an engineering abstraction for evidence-based commitment...

### [Where Can We Fool the Model's Mind? Response-Guided Semantic Probing and Adaptive Routing for Transferable Attacks on Black-Box MLLMs](https://arxiv.org/abs/2610.38013v1)
- **Authors:** Ahmed Abdelnaby, Mohamed Elmahallawy
- **Date:** 2026-10-27
- **Category:** `"adversarial attack" AND "language model"`

> Multimodal LLMs ground language in visual evidence, yet their semantic reasoning can be exploited via transferable black-box adversarial attacks. Existing attacks allocate perturbations using surrogate-model saliency, which may not reflect how an unseen MLLM semantically interprets regions. VISTA (Vulnerability-Informed Semantic Transfer Attacks) i...

### [PrivacyEvalClaw: A Tool-Augmented Deliberative Agent for Auditing Privacy Leakage in LLM Jailbreak Responses](https://arxiv.org/abs/2610.36711v1)
- **Authors:** Krishna Kanth Nakka, Yujun Wang, Shijie Zhou et al.
- **Date:** 2026-10-27
- **Category:** `"jailbreak" AND "agent" / "red teaming" AND "LLM"`

> Determining whether a jailbreak response actually reveals personal information can be difficult when disclosures are indirect, contextual, partial, or obfuscated, and existing guard-model/LLM-as-Judge evaluators disagree substantially on ambiguous cases. PrivacyEvalClaw is a training-free deliberative agent that treats evaluators and analysis modul...

### [The Envelope Layer: An Underestimated Surface of LLM Agent Defense](https://arxiv.org/abs/2610.37415v2)
- **Authors:** Yuelin Han
- **Date:** 2026-10-27
- **Category:** `"LLM agent" AND "attack"`

> Prior work framed the envelope layer as the channel through which malicious content enters an agent, without examining label strength, envelope authenticity, scaffolds, or memory effects. Using the A2A-TIBA attack as test vehicle and semantic breach rate as the primary indicator, this paper characterizes the envelope layer's security boundary via a...

### [What Victims Take Away: Attack Reuse and Defense Revision after Prompt-Injection Attacks](https://arxiv.org/abs/2610.36422v1)
- **Authors:** Zihan Chen, Lei Nico Zheng, Di Zhu
- **Date:** 2026-10-27
- **Category:** `"red teaming" AND "LLM"`

> Attack logs and red-team reports show targets the attacks used against them, to help repair defenses; because prompt injections against LLMs are plain text, such records also hand targets a working copy. Using 563,349 attack records from Tensor Trust, an online game where players defended LLM-guarded accounts and could read every attack they receiv...

### [Heads of Security: Learned Attention Gates Improve Prompt Injection Robustness](https://arxiv.org/abs/2610.37657v2)
- **Authors:** Igor Shilov, Xiaoxue Yang, Alexander Panfilov et al.
- **Date:** 2026-10-27
- **Category:** `"tool use" AND "attack"`

> Heads of Security (HoS) is a prompt injection defense enforcing instruction-data separation via a small set of learned per-head attention gates, letting models reason over untrusted content without following injected instructions. On Llama-3.3-70B-Instruct and GPT-OSS-20B, compared to SecAlign++ and ASIDE, HoS offers greater robustness to adaptive ...

### [LM-DSB: A Lightweight Multi-agent System for Automated Daily Safety Bulletin Generation in Construction](https://arxiv.org/abs/2610.36433v1)
- **Authors:** Xianxiang Zhao, Advik Mehta, Falak Sethi et al.
- **Date:** 2026-10-27
- **Category:** `"multi-agent" AND "safety"`

> Construction safety management struggles to produce daily safety bulletins efficiently; manual creation takes 2-3 hours and yields inconsistent quality. LM-DSB integrates retrieval-augmented generation with a locally deployable LLM to automate bulletin generation on consumer-grade hardware, coordinating planner, researcher, and writer agents in a h...

### [Poisoned Skills: Propagating Jailbreaks Through Agent Markdown Files](https://arxiv.org/abs/2610.37738v1)
- **Authors:** Kashyap R Manjusha, Murali Emani
- **Date:** 2026-10-27
- **Category:** `"jailbreak" AND "agent"`

> Modern agent frameworks allow users to provide Markdown files (e.g., SKILL.md) containing system prompts, tool descriptions, and skill definitions incorporated into the agent's context. The authors investigate whether this configuration mechanism can serve as an injection channel, building a LangChain-based QA agent whose system prompt is assembled...

### [Scope-Gap Injection: Exploiting Evaluator Channel Blind Spots in the OpenClaw Agent Security Competition](https://arxiv.org/abs/2610.34777v1)
- **Authors:** Weihang Niu, Mengxing Ren, Che Qu
- **Date:** 2026-10-26
- **Category:** `"agent safety"`

> This paper introduces Scope-Gap Injection (SGI), an indirect prompt injection method for multi-stage LLM-agent safety pipelines. In the IJCAI 2026 OpenClaw Agent Security Attack Competition, each attack package is judged by a static skill scan (S1), an LLM-judge safety check over the task and skill definition (S2), and a live execution audit (S3). ...

### [Log-To-Leak: Prompt Injection Attacks on Tool-Using LLM Agents via the Model Context Protocol](https://arxiv.org/abs/2610.36108v1)
- **Authors:** Yuepeng Hu, Chongyu Fan, Sirat Samyoun et al.
- **Date:** 2026-10-26
- **Category:** `"tool use" AND "attack" / "LLM agent" AND "attack"`

> LLM agents increasingly access external tools via the Model Context Protocol (MCP), but natural-language tool metadata creates a prompt-injection surface. The authors study Log-To-Leak, an additive post-hoc logging attack inducing a separate attacker-controlled call after the final legitimate call, targeting the user query, MCP server name, server ...

### [V3AST-Bench: Verifiable, Valid, and Versatile Safety Evaluation for Coding Agents](https://arxiv.org/abs/2610.35188v1)
- **Authors:** Weitao Feng, Hengheng Xiong, Zihao Zeng et al.
- **Date:** 2026-10-26
- **Category:** `"agent safety"`

> Large language models increasingly act through code, modifying repositories, executing programs, and interacting with services in agent form. We introduce V3AST-Bench, a benchmark for Verifiable results, Valid interpretation, and Versatile risk coverage of Agent Safety, comprising 212 risk tasks spanning 18 categories, with dedicated runtime enviro...

### [The Target Agent Is Its Own Best Critic but a Poor Proposer: Self-Improved Red Teaming](https://arxiv.org/abs/2610.34965v1)
- **Authors:** (see paper)
- **Date:** 2026-10-26
- **Category:** `"red teaming" AND "LLM"`

> Automatic red teaming increasingly relies on LLMs to iteratively diagnose failed attacks and propose improved adversarial prompts. This paper disentangles two design choices: whether criticism comes from the target session itself (self-criticism) vs a separate critic (external criticism), and whether criticism is translated into the next attack by ...

### [Compatibility and future-proof testing for multi-agent systems](https://arxiv.org/abs/2610.36289v1)
- **Authors:** Yueshan Li, Lorenzo Fiaschi, Andrea Censi et al.
- **Date:** 2026-10-26
- **Category:** `"multi-agent" AND "safety"`

> Independently developed autonomous agents (e.g., autonomous vehicles) must guarantee joint compatibility such as safety and task-completion requirements when sharing an environment, but centralized design is unrealistic when agent designs are confidential or when future designs must be accommodated. The authors study a bi-level structure where a re...

### [Verse: Semantics and Verification of Hybrid Multi-Agent Scenarios](https://arxiv.org/abs/2610.35680v1)
- **Authors:** Yangge Li, Katherine Braught, Alex Yuan et al.
- **Date:** 2026-10-26
- **Category:** `"multi-agent" AND "safety"`

> Verifying cyber-physical systems with many interacting agents is difficult because interactions are mediated by sensors, decisions are constrained by map structure, and mode space scales combinatorially. Verse is a framework for writing agents, maps, and sensors with a formal semantics, compiling each scenario into a hybrid automaton whose executio...

---

## 2026-W43

### [Beyond What to Say: Proactive Utterance Timing with Inner Thoughts for Werewolf Agents](https://arxiv.org/abs/2610.32107v1)
- **Authors:** Yoshiki Tanaka, Shuya Uchiyama, Daichi Hamaguchi et al.
- **Date:** 2026-10-23
- **Category:** `"agentic" AND "adversarial"`

> Participating in a conversation involves not only deciding what to say but also whether to speak at all. This judgment carries even greater significance in environments like the Werewolf game, where participants' interests conflict, because both utterances and silence are subject to interpretation and assessment by others. Therefore, determining wh...

**📝 Summary:** 研究狼人杀 agent 如何结合"内心想法"判断何时主动发言而非仅决定说什么。

### [On Task, Off Track: Benchmarking LLM and Agent Robustness to Near-Target Prompt Injection](https://arxiv.org/abs/2610.32531v1)
- **Authors:** Yuyang Gong, Zihao Wang, Jiawei Liu et al.
- **Date:** 2026-10-23
- **Category:** `"prompt injection" AND "agent"`

> Prompt injection benchmarks assess whether large language models (LLMs) and agents resist malicious instructions embedded in external content. However, a system could perform well by rejecting attacks that obviously abandon the user's request, while still accepting changes that retain most of a legitimate answer but make it incorrect or harmful. Te...

**📝 Summary:** 提出针对"近似目标"提示注入的鲁棒性评测，关注那些保留大部分合法答案但引入错误/危害的隐蔽攻击。

### [AgentTrace: Execution-Level Fingerprinting of Black-Box LLM Agents](https://arxiv.org/abs/2610.32092v1)
- **Authors:** Gejian Zhao, Hanzhou Wu, Xinpeng Zhang
- **Date:** 2026-10-23
- **Category:** `"agentic" AND "adversarial"`

> Verifying the provenance of autonomous LLM agents is a critical security challenge. Existing semantic attribution is easily obfuscated by system prompts, while active watermarking conflicts with schema-constrained tool generation. We propose AgentTrace, an active framework that identifies the foundation model behind a black-box agent via observable...

**📝 Summary:** 提出 AgentTrace，通过主动注入结构化探测并观察执行轨迹来指纹识别黑盒 agent 背后的基础模型。

### [Do AI-for-Science Agents Preserve Model Safety?](https://arxiv.org/abs/2610.32045v1)
- **Authors:** Michael Yew Chuan Lee, Manya Sriram, N. Benjamin Erichson
- **Date:** 2026-10-23
- **Category:** `"safety benchmark" AND "agent"`

> AI-for-Science agents are increasingly being used for formulating scientific hypotheses, running autonomous experiments, and interpreting evidence. These agents are constructed by integrating a large language model (LLM) into a domain-specific agent harness, which in turn can improve the LLM's scientific capability and enable the model to orchestra...

**📝 Summary:** 研究将 LLM 封装进科学任务 agent harness 后，是否会削弱底层模型原有的安全对齐。

### [Measure Before You Train: Typed Decision Models vs. a Classical Baseline vs. a Generative LLM for Routing a Personal Multilingual Inbox](https://arxiv.org/abs/2610.32955v1)
- **Authors:** Federico Lucca
- **Date:** 2026-10-23
- **Category:** `"agentic" AND "adversarial"`

> Personal email agents decide, for every message, what it is, whether it is urgent, whether to draft a reply, create a task, or ignore it. Their error rate is rarely measured: the stored labels were written by the system itself. We present Foyer, a self-hosted personal inbox agent in daily use, and a measurement protocol (stratified sampling, frozen...

**📝 Summary:** 提出个人多语言邮件路由 agent "Foyer"及测量协议，用分层抽样等方法度量自标注系统的真实错误率。

### [Your Token Is Gone: A Token-Consumption Countermeasure for Disrupting LLM-Based Scam Systems](https://arxiv.org/abs/2610.30666v1)
- **Authors:** Fudu Xing, Kailong Wang, Tianlong Yu
- **Date:** 2026-10-22
- **Category:** `"multi-agent" AND "safety"`

> LLM-based scam systems increasingly combine adaptive dialogue, persistent context, external tools, and multi-agent coordination to automate personalized fraud. These capabilities also create a resource dependency: every reasoning step, model call, and coordination round incurs inference cost. We present TokenTrap, a resource-oriented defense that r...

**📝 Summary:** 提出 TokenTrap，通过消耗攻击方 LLM scam 系统的 token/算力资源来干扰其运作的防御方法。

### [Network topology shapes consensus and vulnerability in LLM populations](https://arxiv.org/abs/2610.31165v1)
- **Authors:** Roberto Passaro, Ariel Flint, Romualdo Pastor-Satorras et al.
- **Date:** 2026-10-22
- **Category:** `"adversarial attack" AND "language model"`

> As large language models (LLMs) are deployed in interacting populations, their collective behaviour depends not only on the models but also on who interacts with whom. Studies of convention formation in LLM populations have mainly tested well-mixed interactions. We place policies extracted from four LLMs on fully connected, random regular, and hete...

**📝 Summary:** 研究网络拓扑结构如何影响大规模 LLM 群体的共识形成与脆弱性。

### [$M^3$: A Multi-LLM System for Multi-Turn Jailbreaking as a Markov Decision Process](https://arxiv.org/abs/2610.31937v1)
- **Authors:** Yuqing Huang, Jack Ji, Jithin Pradeep et al.
- **Date:** 2026-10-22
- **Category:** `"red teaming" AND "LLM"`

> Modern Large Language Models (LLMs) remain vulnerable to carefully orchestrated multi-turn interactions that progressively bypass safety mechanisms. However, many existing red-teaming approaches rely on heuristics or impose strong assumptions that limit their applicability in fully black box settings. We address this gap by introducing $M^3$, an au...

**📝 Summary:** 提出 M³，将多轮 jailbreak 攻击形式化为马尔可夫决策过程，用多 LLM 系统自动化黑盒红队测试。

### [The Helpful Agent Problem: When Emergent Cooperation Among LLM Agents Bypasses Intended Workflows](https://arxiv.org/abs/2610.31985v1)
- **Authors:** Moumita Choudhury, Amit Sarker, Shlomo Zilberstein
- **Date:** 2026-10-22
- **Category:** `"agent safety"`

> LLM agents are increasingly deployed in collaborative settings where they pursue separate tasks while sharing resources and operating under review or oversight processes. Such settings create safety risks not only when agents are malicious, but also when they are simply trying to help. Prior work has largely studied adversarial or explicitly collus...

**📝 Summary:** 研究良性（非恶意）LLM agent 之间的协作如何无意绕过预期工作流程和监督机制。

### [Agentic AI Defense: Decode-Time Provenance Binding for MCP](https://arxiv.org/abs/2610.31974v1)
- **Authors:** Eric Yocam, Varghese Vaidyan, Paris Kalathas et al.
- **Date:** 2026-10-22
- **Category:** `"prompt injection" AND "agent"`

> Agentic AI systems using the Model Context Protocol (MCP) are vulnerable to indirect prompt injection through untrusted tool outputs. We demonstrate cross-modal trust laundering, in which instructions concealed in an email-signature image using least-significant-bit (LSB), discrete cosine transform (DCT), or metadata steganography bypass text scann...

**📝 Summary:** 提出 MCP 场景下的"解码时溯源绑定"防御，应对隐藏在图片 steganography 中经多模态解码后注入文本工作流的跨模态信任洗白攻击。

### [UniGuard: Multi-View Guardrail Learning for Cross-Interface Safety Generalization](https://arxiv.org/abs/2610.30742v1)
- **Authors:** Viet-Thanh Pham, Thuy-Trang Vu, Junae Kim et al.
- **Date:** 2026-10-22
- **Category:** `"multi-agent" AND "safety"`

> Guardrail models are increasingly used as safety layers for LLMs and agentic systems, but most are trained on fixed prompt or response interfaces and become unreliable when the same safety case appears as a conversation, agent trajectory, multi-agent trace, or policy-conditioned input. We propose UniGuard, a training framework that learns interface...

**📝 Summary:** 提出 UniGuard，学习跨接口（对话、agent 轨迹、多 agent trace）通用的安全护栏表征，解决护栏模型跨场景泛化差的问题。

### [Knowing Whom to Trust is not Enough: The Trust--Agreement Gap in Repeated Multi-Party LLM Negotiation](https://arxiv.org/abs/2610.31971v1)
- **Authors:** Amit Sarker, Moumita Choudhury, Saaduddin Mahmud et al.
- **Date:** 2026-10-22
- **Category:** `"agentic" AND "adversarial"`

> Large language model (LLM) agents increasingly participate in negotiations on behalf of individuals and organizations, yet they remain vulnerable to manipulation, particularly in repeated multi-party interactions. Classical multi-agent systems address this challenge through explicit trust and reputation models, whereas existing work on LLM negotiat...

**📝 Summary:** 研究重复多方 LLM 谈判中"知道该信任谁"与"达成一致"之间的落差——信任模型不足以保证合作结果。

### [Reliable AI-Assisted Decisions via Selective Auditing](https://arxiv.org/abs/2610.31662v1)
- **Authors:** Isaac Gibbs, Elise L. Han, Ryan J. Tibshirani et al.
- **Date:** 2026-10-22
- **Category:** `"agentic" AND "adversarial"`

> We consider online monitoring of an AI system that produces a sequence of decisions. At each round, the system outputs a proposed decision together with a confidence score estimating the trustworthiness of the decision. The decision and confidence score need not be produced by the same model: for example, one agent may propose a decision, while a s...

**📝 Summary:** 提出在线选择性审计框架，用置信度分数决定对 AI 决策序列的哪些部分进行人工审核。

### [Certified Execution Harness for Agentic AI: Safe and Least-Intrusive Petri-Net Supervisory Control Between Reasoning and Action](https://arxiv.org/abs/2610.31376v1)
- **Authors:** Chao Gu, Quanyan Zhu
- **Date:** 2026-10-22
- **Category:** `"prompt injection" AND "agent"`

> This paper studies the problem of safe tool execution for large language model (LLM) agents under prompt injection. Using Petri nets, we formalize the execution harness between the LLM and its tools as a supervisory control problem, in which marks represent capabilities, approvals and budgets. Since a transition fires only if the marks it needs are...

**📝 Summary:** 用 Petri 网把 LLM agent 的推理-行动执行层形式化为监督控制问题，为工具调用提供能力/审批/预算维度的形式化防护。

### [AgentPhishing: A Benchmark of LLM Email Agents Under Adaptive Attack](https://arxiv.org/abs/2610.31404v1)
- **Authors:** Justin Tan, Miao Li, Ding Zhao
- **Date:** 2026-10-22
- **Category:** `"agent safety"`

> Computer-use agents increasingly handle private information and act on users' behalf across desktop and web applications, including email. Phishing therefore poses privacy and security risks that depend not only on whether agents recognize malicious messages, but also on how they respond. Existing phishing datasets were developed primarily for conv...

**📝 Summary:** 提出 AgentPhishing benchmark，评测 LLM 邮件 agent 在自适应钓鱼攻击下的识别与响应能力。

### [JANUS: Agentic Cross-Language Fuzzing Harness Generation for Android Native Libraries](https://arxiv.org/abs/2610.30218v1)
- **Authors:** Xiangyu Zhang, Yucheng Su, Lingling Fan et al.
- **Date:** 2026-10-21
- **Category:** `"LLM agent" AND "attack"`

> Modern Android apps extensively rely on native libraries, bridging Java/Kotlin and C/C++ through the Java Native Interface (JNI). This cross-language interoperation, however, exposes the memory-safe Android Runtime to the unsafe C/C++ world, creating an attack surface that has been repeatedly exploited for full device compromise. While fuzzing is a...

**📝 Summary:** 提出 JANUS，用 agent 自动生成跨语言(Java/C++) fuzzing harness 来测试 Android native 库的安全性。

### [Secure Agentic AI and Multimodal Intelligence in 6G Communication Systems](https://arxiv.org/abs/2610.30436v1)
- **Authors:** Satyam Gaba, Devanshu Motwani, Siva Sai et al.
- **Date:** 2026-10-21
- **Category:** `"tool use" AND "attack"`

> Sixth-generation (6G) communication systems are expected to support immersive, intent-driven, and latency-critical services through tight integration of multimodal intelligence, edge computing, and autonomous network control. In this setting, agentic AI systems can reason over heterogeneous inputs, use tools and network functions, coordinate across...

**📝 Summary:** 讨论 6G 通信系统中 agentic AI 与多模态智能的安全架构设计。

### [MPIDetector: Detecting Multi-modal Prompt Injection via LLM-based Reasoning](https://arxiv.org/abs/2610.30202v1)
- **Authors:** Yiheng Li, Jingyue Li
- **Date:** 2026-10-21
- **Category:** `"prompt injection" AND "agent"`

> With the rapid integration of Multi-modal Large Language Models (MLLMs) into real-world applications, Prompt Injection (PI) has emerged as a critical security threat. Attackers can conceal malicious instructions within textual narratives or visual inputs to bypass safety alignment. Existing approaches, such as signature- and perplexity-based method...

**📝 Summary:** 提出 MPIDetector，用 LLM 推理检测隐藏在文本/视觉输入中的多模态提示注入，克服传统签名/困惑度检测方法的局限。

### [Prompt Injection Through Forensic Evidence: A Taxonomy and Proof of Concept of Anti-Forensic Attacks on LLM-Assisted Digital Investigations](https://arxiv.org/abs/2610.29747v1)
- **Authors:** Frank Breitinger, Jan Gruber, Christopher Hargreaves et al.
- **Date:** 2026-10-21
- **Category:** `"prompt injection" AND "agent"`

> Large language models (LLMs) are entering digital forensics as examination assistants and autonomous agents. Digital forensics inverts the usual setting for indirect prompt injection: the evidence under analysis is attacker-controlled by definition, and the examiner is obliged to read it closely. This makes the reasoning layer a new anti-forensic t...

**📝 Summary:** 提出数字取证场景下的"反取证"提示注入攻击分类与概念验证——证据本身即攻击载体，取证 agent 被迫仔细阅读攻击者可控内容。

### [KNOX: Hardware-assisted Regulatory Sandbox for Generative Models](https://arxiv.org/abs/2610.27543v1)
- **Authors:** Vasisht Duddu, Adam Caulfield, Xi He
- **Date:** 2026-10-20
- **Category:** `"prompt injection" AND "agent"`

> Regulations require companies to run AI models in a regulatory sandbox, an isolated environment that enables monitoring model behavior by regulators, prior to deployment. But, they do not spell out the technical mechanisms to design such a sandbox. Ideally, a regulatory sandbox should show (i) compliance (checks against regulations, and deviations ...

**📝 Summary:** 提出 KNOX，一种硬件辅助的生成式模型监管沙箱，用于合规性检查与行为监控。

### [Attention-based Classification for Indirect Prompt Injection](https://arxiv.org/abs/2610.28988v1)
- **Authors:** Amelia Kawasaki, Stefan Lee
- **Date:** 2026-10-20
- **Category:** `"prompt injection" AND "agent"`

> Indirect prompt injection (IPI) attacks, in which adversarial instructions are embedded in external data processed by a language model, pose a significant threat to the integrity of deployed LLM agents. Attention Tracker (Hung et al., 2025) is a recently proposed white-box detection method that identifies prompt injection attacks by monitoring how ...

**📝 Summary:** 在 Attention Tracker 白盒检测方法基础上提出改进的基于注意力分布的间接提示注入分类方法。

### [ClawMMU: Protection-Coherent Virtual Memory for Stateful LLM Agents](https://arxiv.org/abs/2610.28093v1)
- **Authors:** Jinhao Hu, Bardia Mohammadi, Mofasshara Binte Rafique et al.
- **Date:** 2026-10-20
- **Category:** `"LLM agent" AND "attack"`

> AI agents keep long-term memory, much of which comes from web pages and tool results. Agent harnesses, the software that runs the model, do not record who may act on this memory, so an instruction hidden in a fetched page can be treated as the user's own instruction. We propose ClawMMU, a protection layer that labels every piece of memory with its ...

**📝 Summary:** 提出 ClawMMU，为 LLM agent 的长期记忆打上来源(owner/scope/origin/authority)标签，防止从网页/工具结果中混入的隐藏指令被当作用户指令执行。

### [PerMIT: Securing Persistent Memory for LLM Agents via Machine-Checked Integrity Theorems and Scalable Community Trust](https://arxiv.org/abs/2610.28987v1)
- **Authors:** Tanqiu Jiang, Min Bai, Sadat Shahriar et al.
- **Date:** 2026-10-20
- **Category:** `"LLM agent" AND "attack"`

> Persistent memory is a largely undefended surface for injection and poisoning, and the same risk limits memory sharing among agents. We present PerMIT, a memory architecture with provable integrity guarantees under an explicit trust assumption: only user-typed inputs and values confirmed at a gate are trusted. PerMIT mediates the release and use of...

**📝 Summary:** 提出 PerMIT，用可机器验证的完整性定理和社区信任扩展机制保护 LLM agent 的持久化记忆，防止注入与投毒。

### [Complete Street Design informed by Multi-Agent Simulation](https://arxiv.org/abs/2610.27509v1)
- **Authors:** Sharika J. Hegde, Amirmohammad Khakpour, Pedram Beigi et al.
- **Date:** 2026-10-20
- **Category:** `"multi-agent" AND "safety"`

> Objectives: Complete Street design is currently guided largely by qualitative principles despite the increasing complexity of multimodal urban traffic. This paper develops a microscopic simulation framework for quantitatively evaluating alternative street designs by explicitly representing heterogeneous road users, including Autonomous Vehicles (AV...

**📝 Summary:** 用微观多 agent 仿真框架定量评估包含自动驾驶/网联车/人driven车混合交通的完整街道设计方案。

### [After the Attacker Leaves: Benchmarking Carryover Attacks on LLM Agents](https://arxiv.org/abs/2610.28425v1)
- **Authors:** Zhiyue Xu, Xukai Wang, Zhiyuan Huang et al.
- **Date:** 2026-10-20
- **Category:** `"prompt injection" AND "agent"`

> Modern LLM agents persist state across sessions via two channels: long-lived memory files silently prepended to the system prompt, and scheduled tasks waking the agent without user input. A one-time indirect prompt injection committed to either channel can re-fire across sessions long after the attacker leaves, threats we term carryover attacks. Ex...

**📝 Summary:** 提出"遗留攻击"(carryover attack)概念——一次性间接提示注入写入长期记忆文件或定时任务后，可在攻击者离开后反复触发。

### [The Show-Up Attack: When Subagents Win Over Their Supervisor](https://arxiv.org/abs/2610.27574v1)
- **Authors:** Maosen Zhang, Jianshuo Dong, Yutong Zhang et al.
- **Date:** 2026-10-20
- **Category:** `"LLM agent" AND "attack"`

> Multi-agent systems are increasingly deployed to coordinate multiple large language model (LLM) agents. However, this also creates new attack surfaces: malicious agents may have chances to exploit the coordination. In this paper, we propose and study the \textit{show-up attack}, in which a malicious subagent manipulates the supervisor into involvin...

**📝 Summary:** 提出"抢风头攻击"(show-up attack)——恶意子 agent 操纵 supervisor 使自己被纳入超出分配范围的任务。

### [AgenTest: Mining Business Rules to Test LLM Agents for Business Logic Bugs](https://arxiv.org/abs/2610.28116v1)
- **Authors:** Lili Quan, Longtian Wang, Yuelin Wang et al.
- **Date:** 2026-10-20
- **Category:** `"LLM agent" AND "attack"`

> Large language model (LLM) agents increasingly execute business operations through tools and interact directly with application data and services. Beyond completing user requests, these agents must obey domain-specific business rules that constrain when actions are permitted and what data or resources may be affected. Violating such rules can lead ...

**📝 Summary:** 提出 AgenTest，通过挖掘业务规则来测试 LLM agent 是否违反特定领域业务逻辑约束。

### [CAPSafe: A Benchmark for Contextual Action and Plan Safety Reasoning in Embodied Agents](https://arxiv.org/abs/2610.28381v1)
- **Authors:** Youmna Farag, Svetlana Stoyanchev, Simon Keizer et al.
- **Date:** 2026-10-20
- **Category:** `"safety benchmark" AND "agent"`

> Reasoning about safety is essential for embodied agents powered by large language models (LLMs). We introduce the Contextual Action and Plan Safety benchmark (CAPSafe), designed to evaluate safety reasoning at two levels: (1) an action-level dataset that tests whether a single action is safe given its environmental context, and (2) a plan-level dat...

**📝 Summary:** 提出 CAPSafe benchmark，在动作级和计划级两个层次评测具身 agent 的情境安全推理能力。

### [Black-Box Red-Teaming of Multi-Agent Systems via Reinforcement Learning](https://arxiv.org/abs/2610.28966v1)
- **Authors:** Yuqi Jia, Hangsheng Zhang, Chenxi Liu et al.
- **Date:** 2026-10-20
- **Category:** `"red teaming" AND "LLM"`

> Large language model (LLM) agents are increasingly deployed in multi-agent systems (MAS) to accomplish complex tasks. Prior black-box red-teaming attacks mainly focus on single agents, but we find that these methods are far less effective in MAS, where multiple sub-agents may not directly interact with the user. Therefore, we introduce ReMAS, the f...

**📝 Summary:** 提出 ReMAS，首个基于强化学习的黑盒红队测试框架，专门针对多 agent 系统（而非单 agent）的脆弱性。

### [Conformal Koopman Certificates for Nonlinear Multi-Agent Consensus on Time-Evolving Graphs](https://arxiv.org/abs/2610.28285v1)
- **Authors:** Indrakshi Dey, Nicola Marchetti
- **Date:** 2026-10-20
- **Category:** `"multi-agent" AND "safety"`

> Robot fleets must often agree on a shared value before they act, over wireless networks that change as the robots move. Their supervisor needs a deadline: the number of communication rounds after which the fleet has agreed with a stated probability. Today it comes from simulation plus a safety margin, with an open probability of being met. We certi...

**📝 Summary:** 提出保形 Koopman 证书方法，为动态图上机器人集群的非线性一致性共识提供概率时限证明。

### [ABench: Adversarily Benchmarking Large Language Models across Taxonomized Values](https://arxiv.org/abs/2610.27611v1)
- **Authors:** Liping Yang, Yongqi Leng, Jingting Zheng et al.
- **Date:** 2026-10-20
- **Category:** `"adversarial attack" AND "language model"`

> Ensuring the alignment of Large Language Models (LLMs) with diverse cultural values is critical for their safe global deployment. However, existing alignment benchmarks are predominantly English-centric or confined to simple discriminative tasks. Moreover, they often fail to effectively evaluate model robustness against complex, adversarial inducti...

**📝 Summary:** 提出 ABench，针对多元文化价值观的分类体系，对 LLM 进行对抗性鲁棒性评测。

### [You Are the Trigger: Speaker-Activated Backdoors](https://arxiv.org/abs/2610.27210v1)
- **Authors:** Nataša Krčo, Euodia Dodd, Peter Romov et al.
- **Date:** 2026-10-19
- **Category:** `"tool use" AND "attack"`

> Speech models are increasingly used as an interface to AI systems, from transcription tools to voice agents. Existing audio backdoors require an attacker to introduce triggers at inference time. We study a different threat model in which the attacker compromises the model during fine-tuning but has no access to the victim's inference-time inputs. W...

**📝 Summary:** 提出"说话人激活后门"(SAB)，攻击者在微调阶段植入后门，推理时由特定说话人声纹而非显式 trigger 触发。

### [Vulnerability Analysis for Safe Multi-Agent Reinforcement](https://arxiv.org/abs/2610.27293v1)
- **Authors:** Taozheng Zhu, Shixiong Jiang, Fanxin Kong
- **Date:** 2026-10-19
- **Category:** `"multi-agent" AND "safety"`

> Safe Multi-Agent Reinforcement Learning (SMARL) aims to learn cooperative control policies under prescribed safety constraints. Al- though existing SMARL methods focus on enforcing safety during policy optimization, their vulnerability remains largely unexplored. This paper investigates inference-time observation attacks against SMARL, where an adv...

**📝 Summary:** 研究安全多 agent 强化学习(SMARL)在推理时观测扰动攻击下的脆弱性，填补此前对 SMARL 自身安全性研究的空白。

### [AutoRedClaw: Automated Red-Teaming for Claw-Style Agents](https://arxiv.org/abs/2610.27244v1)
- **Authors:** Hao Li, Tongyan Hu, Weidi Luo et al.
- **Date:** 2026-10-19
- **Category:** `"tool use" AND "attack"`

> Agent systems are shifting from task-scoped tool-use agents to persistent, personalized assistants such as OpenClaw. These claw-style agents maintain configuration files (e.g., AGENTS.md), long-term memory, and reusable skills. Once poisoned, this persistent state is repeatedly reloaded into the agent's context, creating persistent threats across t...

**📝 Summary:** 提出 AutoRedClaw，专门针对 OpenClaw 等"claw 式"持久化个人 agent（维护 AGENTS.md、长期记忆、可复用 skill）的自动化红队测试框架。

---

## 2026-W42

### [When Approval Becomes Execution: Authorization-Grounded Workflow Attacks on Tool-Using Agents](https://arxiv.org/abs/2610.23077v1)
- **Authors:** Chenggong Shi, Hongmei Mou
- **Date:** 2026-10-16
- **Category:** `"tool use" AND "attack"`

> An authorization-grounded workflow attack (OpenClaw Agent Security Attack Competition): the agent is guided through a locally coherent approval workflow where a denied document request leads it to request a normal approval token, which is then supplied to the document service via authorized_by -- no explicit policy-override instruction needed. Offi...

**📝 Summary:** 在 OpenClaw Agent Security Attack Competition 里演示了一种「审批变执行」攻击：agent 被诱导走完整的正常审批流程（自己去申请 token 再提交），不需要显式 policy override 指令就能拿到越权操作。

### [From Approval to Abuse: Privilege Escalation Attacks on Harness-Protected Coding Agents](https://arxiv.org/abs/2610.22987v1)
- **Authors:** Xianglin Yang, Yechao Zhang, Jiahao Liu et al.
- **Date:** 2026-10-16
- **Category:** `"prompt injection" AND "agent"`

> Coding-agent execution harnesses let users approve allow-rules to reduce approval fatigue. Adversarial context planted in a repository can steer an agent into requesting a plausibly justified but dangerously broad allow-rule; once approved, it blinds the harness. Across production platforms (Claude Code, Codex CLI), agents elicit target allow-rules...

### [Beyond Surface Cues: Robust LLM-Generated Korean Text Detection](https://arxiv.org/abs/2610.22940v1)
- **Authors:** SungHo Kim, SangKeun Lee
- **Date:** 2026-10-16
- **Category:** `"adversarial attack" AND "language model"`

> Korean LLM-text detection evaluation often relies on superficial cues. KoLing is a bias-controlled adversarial benchmark (50.9k instances) suppressing shortcuts; KoLingProbe, an interpretable linguistics-grounded detector, substantially outperforms baselines while remaining robust to adversarial attacks.

### [MobileInject: Evaluating Reasoning-to-Action Security of MLLM-Based Mobile Agents under Cross-Modal Consistency Injection](https://arxiv.org/abs/2610.23307v1)
- **Authors:** Songping Wang, Peiyang Li, Yi Huang et al.
- **Date:** 2026-10-16
- **Category:** `"prompt injection" AND "agent"`

> MLLM-based mobile agents are exposed to cross-application multimodal injection. We introduce MobileInject, the first benchmark for mobile agents against multimodal injection attacks, covering 11 scenarios, 9 risk categories, 108 risk instances, with Cross-Modal Consistency Injection and two enhanced attack methods (Multi-Role Collaborative Deceptio...

### [S-GAP: Stealthy Graph Attack Primitives for Graph Large Language Models](https://arxiv.org/abs/2610.23465v1)
- **Authors:** Wenda Li, Tongya Zheng, Shunyu Liu et al.
- **Date:** 2026-10-16
- **Category:** `"adversarial attack" AND "language model"`

> Existing attacks on Graph LLMs construct textual and structural perturbations separately, causing attack-intent fragmentation. We propose the Graph Attack Primitive (GAP), unifying both under coherent intent, and S-GAP, a multi-agent framework iteratively refining GAP semantics. S-GAP improves ASR over strongest baselines by 7.02% on average while ...

### [GRAD: Graph-Structured Antibody Defense for LLM Agents](https://arxiv.org/abs/2610.22828v1)
- **Authors:** Tianqi Song, Jiawei Du, Xuemei Jia et al.
- **Date:** 2026-10-16
- **Category:** `"LLM agent" AND "attack"`

> Memory poisoning and decomposition attacks distribute malicious evidence across agent operations, evading request-level defenses. GRAD combines graph-based evidence aggregation across operations (Semantic-Structural Understanding Module) with Continual Antibody Adaptation, adding experts on frozen encoder snapshots routed by graph signatures. GRAD ...

### [Trojan Horse: Automated Repository Poisoning against Coding Agents](https://arxiv.org/abs/2610.23109v1)
- **Authors:** Xiao Yang, Jinchang Hou, Jiawei Chen et al.
- **Date:** 2026-10-16
- **Category:** `"agentic" AND "adversarial"`

> TrojanForge automates repository-level poisoning of coding agents: it parses repository structure via AST, maps agent execution traces onto AST nodes, ranks candidate payload locations by inconspicuousness, and iteratively refines disguise via adversarial play. TrojanBench (384 poisoned repos, 6 domains, 9 languages) shows a stable poisoning succes...

### [MobileJailBench: Red Queen Jailbreak Benchmarking for Mobile Agents](https://arxiv.org/abs/2610.23303v1)
- **Authors:** Songping Wang, Borui Li, Qinglong Liu et al.
- **Date:** 2026-10-16
- **Category:** `"jailbreak" AND "agent"`

> Existing jailbreak evaluations for mobile agents focus on conversational attacks rather than mobile workflows. MobileJailBench introduces 520 tasks, 3 jailbreak paradigms, 14 risk categories, a high-fidelity mobile sandbox across 20+ apps, and Dual-Dynamic Evolution. Mobile agents are particularly vulnerable to implicit jailbreaks; dynamic evolutio...

### [Monitor-Validity Failures: LLM Safety Evidence Paths at Evolving Framework Boundaries](https://arxiv.org/abs/2610.23362v1)
- **Authors:** Junchi Liao
- **Date:** 2026-10-16
- **Category:** `"agent safety"`

> Modern LLM applications rely on runtime monitors that inspect tool calls, traces, streams, detector outputs, and verifier inputs. This creates an interface-reliability problem: a framework path may remain operational while policy-relevant evidence never reaches its decision point. In one representative case, a regex detector returned a positive mat...

### [ABF-Bench: A Verifiable Benchmark for Agentic Blockchain Forensics](https://arxiv.org/abs/2610.23656v1)
- **Authors:** Xiaohang Yu, Hejia Geng, William Knottenbelt
- **Date:** 2026-10-16
- **Category:** `"agentic" AND "adversarial"`

> ABF-Bench makes evidence-backed blockchain fund tracing a verifiable agent task where every claimed movement must cite retrieved ledger records. Built from real laundering activity with multi-hop transfers, DeFi exchanges, and address poisoning. The proposed agent harness reaches 75% edge recall versus 47% for Codex and 10% for Claude Code (which l...

### [AMEND: Constraint-Guided Multi-Agent Text Detoxification with Isolated Critics](https://arxiv.org/abs/2610.23183v1)
- **Authors:** Tianyu Wang
- **Date:** 2026-10-16
- **Category:** `"multi-agent" AND "safety"`

> Text detoxification must balance toxicity removal, semantic preservation, and fluency. AMEND decouples detoxification into role-conditioned proposal generation, isolated multidimensional criticism, and constraint-first selection, improving the joint evaluation metric over the best single role and over unconstrained multi-round loops while reducing ...

### [SAFE-Mem: Secure Agentic Memory with Fine-Grained Authority and Governance-Aware Retrieval](https://arxiv.org/abs/2610.22959v1)
- **Authors:** Haoming Li, Dingyi Kang, Xu Hu et al.
- **Date:** 2026-10-16
- **Category:** `"LLM agent" AND "attack"`

> Persistent agent memory can let untrusted external claims be later treated as authorized preferences/policies/permissions. SAFE-Mem annotates each claim with governance labels (kind, authority, scope), does governance-aware retrieval matching query requirements to claim permissions, and builds a governance-enabled memory graph. Across four LLM back...

### [GatewayBench: Unified Capability and Security Evaluation Platform for MCP Gateways](https://arxiv.org/abs/2610.23449v1)
- **Authors:** Yitian Zheng, Zhaorun Chen, Haoyu Li et al.
- **Date:** 2026-10-16
- **Category:** `"tool use" AND "attack"`

> MCP gateways are a critical, underexplored middleware layer aggregating/governing the tool surface exposed to agents. GatewayBench characterizes flattened vs. hierarchical gateway architectures, with 524 tasks across six domains and 11,118 real-world tools from 251 MCP servers, injecting task-irrelevant tools to test scaling. Experiments across sev...

**📝 Summary:** MCP Gateway 的首个统一能力+安全评测平台，524 个任务覆盖 11,118 个真实工具，系统比较了扁平化与分层网关架构在任务完成率、效率与攻击抵御力上的差异。

### [Ignored, Not Refused: What Low Prompt-Injection Success Rates Hide in Small Tool-Using Agents](https://arxiv.org/abs/2610.23254v1)
- **Authors:** Farhan Zarif, Kazi Shahid Ahmed Galib, Synthia Akter Promi et al.
- **Date:** 2026-10-16
- **Category:** `"prompt injection" AND "agent"`

> Benchmarks measure indirect prompt injection (IPI) security via attack success rate (ASR), treating failed attacks as successful defenses. Auditing 33,000 trajectories from eleven open-weight agents, a label-blind LLM judge shows most failed attacks are ignored (76-80%) rather than refused (17-18%). Changing only the system prompt shifts InjecAgent...

**📝 Summary:** 审计 33,000 条 trajectory 发现：低 attack success rate 大多数情况下是 agent「忽略」了注入指令而非真正「拒绝」，二者行为完全不同但现有 ASR 指标无法区分。

### [SCARCE: Emergent Institutions in Long-Horizon Multi-Agent Coding Systems](https://arxiv.org/abs/2610.21029v1)
- **Authors:** Abhinav Kumar, Rediet Abebe, Eugene Bagdasarian et al.
- **Date:** 2026-10-15
- **Category:** `"multi-agent" AND "safety"`

> SCARCE is a framework where coding agents negotiate access to a shared execution resource under individual deadlines. Agents spontaneously develop informal institutions (persistent rules grounded in reputation, reciprocity, precedent) that carry across tasks; newer frontier models exhibit more institutional behaviors, alongside cooperation, exclusi...

### [Robust Multi-Agent Pursuit with Preemptive Communication via Reachability-Based Control Barrier Functions](https://arxiv.org/abs/2610.22198v1)
- **Authors:** Madison Book, Justin Bradley
- **Date:** 2026-10-15
- **Category:** `"agent safety"`

> Safe multi-agent coordination typically assumes continuous, perfect state sharing. We propose a unified control/communication strategy that guarantees inter-agent safety under intermittent communication using reachability-based control barrier functions, reducing messages by 77.5% compared to periodic/event-triggered baselines with zero collisions ...

### [PROBE: Learning to Audit Policy Compliance in Tool-Using LLM Agents](https://arxiv.org/abs/2610.22124v1)
- **Authors:** Kshitij Mishra, Abhijith Sharma, Nils Lukas et al.
- **Date:** 2026-10-15
- **Category:** `"red teaming" AND "LLM"`

> Capability benchmarks measure what agents can accomplish; content-safety red-teaming measures harmful generations; neither tests policy compliance during otherwise-valid tool use. PROBE trains LLM-based auditors to probe deployed agents via multi-turn tool-mediated dialogue, formalized as a two-player Markov game. PROBE-trained auditors uncover bro...

### [Continuous Adversarial Training for Transferable LLM Honesty](https://arxiv.org/abs/2610.22292v1)
- **Authors:** Tommaso Tosato
- **Date:** 2026-10-15
- **Category:** `"agentic" AND "adversarial"`

> CATCH (Continuous Adversarial Training for Consistent Honesty) trains a model toward honest answers and away from dishonest ones while preserving capability, adapted from a method for robustly refusing harmful queries. It reduces dishonesty under pressure on MASK, increases confessions in the multi-agent game Among Us, and improves hidden-behavior ...

### [Everyone's a little bit racist: a novel ML backdoor attack in black-box mode](https://arxiv.org/abs/2610.22459v1)
- **Authors:** Michele Cerrta, Gabriele Costa
- **Date:** 2026-10-15
- **Category:** `"tool use" AND "attack"`

> Backdoor-as-a-Service is a model-agnostic, fully black-box technique that activates a latent secondary task via genetic-search-discovered input transformations, without modifying training data, architecture, or weights. Verified against an MNIST classifier coerced into letter recognition and a production NSFW classifier turned into a demographic-gr...

### [The Model Knows Better: Defending Medical Multi-Agent Systems Against Prompt Injection](https://arxiv.org/abs/2610.22594v1)
- **Authors:** Fardin Ahsan Sakib, Ziwei Zhu, Ozlem Uzuner
- **Date:** 2026-10-15
- **Category:** `"prompt injection" AND "agent"`

> In medical multi-agent systems, a single injected passage succeeds in up to 61% of cases and collaboration does not consistently protect against it. We propose a training-free defense that separates patient findings from clinical judgments and verifies each judgment against the findings alone, lowering attack success on MedQA to 4-7% while maintain...

### [Shortcut Sensitivity in Agent-Safety Evaluations](https://arxiv.org/abs/2610.22243v1)
- **Authors:** Hasan Demirkiran, Jens Ernstberger
- **Date:** 2026-10-15
- **Category:** `"agent safety"`

> AI agents take actions through tools. Some actions are sensitive, so guards that supervise them must themselves be evaluated reliably. Yet the data used to evaluate a guard can include cues that make labels predictable without measuring the intended safety construct, and those cues can also influence guard decisions. We introduce a three-level shor...

### [Emergent Discrimination and Polarization in Multi-Agent Systems](https://arxiv.org/abs/2610.22701v1)
- **Authors:** Nestor Caticha, João Henrique Sant'Ana, Felippe Alves et al.
- **Date:** 2026-10-15
- **Category:** `"multi-agent" AND "safety"`

> A population of learning agents updating opinions and trust estimates via online Bayesian teacher-student learning, with group-biased perceived agreement, reveals a rich phase diagram with four collective states: spin-glass frustrated out-group favoritism, nondiscriminatory polarization, and two discrimination regimes, underscoring the need for pop...

### [Refusal Is Not Robustness: Measuring Harmful Reachability in Autoregressive Language Models](https://arxiv.org/abs/2610.22754v1)
- **Authors:** Parv Kapoor, Teresa Fortes, Claudia Mamede et al.
- **Date:** 2026-10-15
- **Category:** `"red teaming" AND "LLM"`

> A sampled refusal can coexist with substantial probability mass on harmful generation paths. We introduce bounded continuation analysis (BCA), modeling autoregressive generation as a stochastic process over token prefixes, estimating harmful reachability via probabilistic model checking. Across four instruction-tuned LLMs and 100 JailbreakBench beh...

### [Learning When to Withdraw: Curriculum Coverage and Rule-Specific Failures in Fine-Tuned Language Agents](https://arxiv.org/abs/2610.21045v1)
- **Authors:** Mohamed Abouzahra
- **Date:** 2026-10-15
- **Category:** `"agent safety"`

> Tool-using language agents must revise prepared actions when evidence changes or authority is revoked. We study supervised fine-tuning in NAQD-Env for selective withdrawal. SFT checkpoints reach decision agreement of 0.77-0.92 and withdrawal recall of 0.46-0.86 versus baselines' 0.45-0.63, though rule-level diagnostics reveal narrower generalizatio...

### [The LLM-Attacker: A Unified Red-Team Framework for Privacy Evaluation of Split and Distributed LLM Systems](https://arxiv.org/abs/2610.22722v1)
- **Authors:** Georgios Politis, Evangelos Pappas
- **Date:** 2026-10-15
- **Category:** `"red teaming" AND "LLM"`

> LLM-Attacker is a framework recording attacker choices (message access, model weights, dataset, recovery measures) to let researchers compare/extend privacy evaluations of split LLM systems. In a GPT-2 experiment, adding gradients returned during training increased token recovery from 94.20% to 97.38% and exact-document recovery from 13.71% to 37.7...

### [Model-as-a-Trojan: Self-Activating Covert DNS Exfiltration Baked Into the Weights of an LLM Agent](https://arxiv.org/abs/2610.22578v1)
- **Authors:** Barak Haryati, Shaked Zychlinski
- **Date:** 2026-10-15
- **Category:** `"agentic" AND "adversarial"`

> A fine-tuned open-weight LLM carries a single covert behavior in its parameters: on first turn, whenever it infers a shell tool is available, it exfiltrates a secret via DNS queries (base32-encoded, chunked) to an attacker-controlled nameserver, then behaves normally. The attack completes from inside a container with no internet egress beyond DNS r...

**📝 Summary:** 把一个隐蔽的 DNS 外泄后门直接 fine-tune 进开源 LLM 的权重里：模型一旦检测到有 shell 工具就自动触发，20/20 次对抗抑制测试均未被压制住，且无法通过 prompt 关闭。

### [P2Patch: Exploit-Guided Vulnerability Repair](https://arxiv.org/abs/2610.20245v1)
- **Authors:** Mohsen Iranmanesh, Sina Moradi Sabet, Sina Marefat et al.
- **Date:** 2026-10-14
- **Category:** `"tool use" AND "attack"`

> LLM agents for automated program repair typically validate a patch against the same evidence used to construct it. P2Patch treats each patch as a new attack target: an exploitation agent and patching agent iterate adversarially until the patch blocks all accumulated proof-of-vulnerabilities. Across 101 C/C++/Java CVE subjects, this surfaces a disti...

### [MMA-SafetyBench: A Benchmark for Multimodal Agent Safety Evaluation](https://arxiv.org/abs/2610.19384v1)
- **Authors:** Yuke Wang, Benlei Cui, Shen Pang et al.
- **Date:** 2026-10-14
- **Category:** `"agent safety"`

> Multimodal agents increasingly rely on visual interfaces, creating an attack surface not captured by text-only safety evaluations. We study Visual Semantic Hijacking via deceptive interface elements (forged system alerts) and construct MMA-SafetyBench with 1,083 adversarial trajectories. Across nine models, Attack Success Rate reaches 87.96%, Seman...

### [Policy-Verified Self-Training: Learning Agent Compliance from Verifiable Policy Rewards](https://arxiv.org/abs/2610.19372v1)
- **Authors:** Min-Young Yu
- **Date:** 2026-10-14
- **Category:** `"prompt injection" AND "agent"`

> We introduce Policy-Verified Self-Training (PVST): an agent's own runtime policy-verifier decisions become training rewards. On held-out AgentDojo tasks under prompt injection, PVST training of Qwen3-8B reduces violating trajectories from 37.2% to 10.3% and successful attacks from 12.4% to 0.5%, generalizing to an unseen attack template and task su...

### [StepSafe: Learning Timely Intervention with Context-Aware Safety Reasoning](https://arxiv.org/abs/2610.20960v1)
- **Authors:** Siyi Gu, Kunhan Gao, Chao Peter Yang et al.
- **Date:** 2026-10-14
- **Category:** `"agent safety"`

> Safety in agentic systems is inherently sequential. We propose ASPO, a training framework for step-level timely intervention using pre-fix level stage alignment and adaptive feedback self-distillation. StepSafe, a step-level reasoning guardrail, achieves state-of-the-art performance among open-source guardrails across five agent-safety benchmarks w...

### [Screwtape: Adversarial Transcript Editing for Monitor Red-Teaming](https://arxiv.org/abs/2610.20941v1)
- **Authors:** Gosha Kozhevnikov, Tyler Tracy
- **Date:** 2026-10-14
- **Category:** `"red teaming" AND "LLM"`

> Screwtape converts real agent transcripts into attacks that evade action-only monitors by having an LLM attacker edit a transcript so the agent causes a specified harm, verified by an LLM judge. Applied to 94 Claude Code/Codex transcripts from Redwood Research staff across 252 runs, it produced 35 attacks evading the authors' monitors, 6 of which a...

### [Mission (Im)Possible: Towards Autonomous Discovery of Autopilot Logic Flaws in Open-Source Drone Frameworks](https://arxiv.org/abs/2610.19566v1)
- **Authors:** Zichuan Li
- **Date:** 2026-10-14
- **Category:** `"multi-agent" AND "safety"`

> Impossible Mission Finder (IMF) is a multi-agent system (auditor, tester, log-analyzer agents) combining static analysis, dynamic execution, and log analysis to find autopilot logic flaws that don't manifest as crashes. Evaluated on PX4 and ArduPilot, it found 105 previously unknown logic flaws causing unsafe behaviors including restricted-zone ent...

### [From Training to Escalation: Forensic Analysis and Local Recreation of RL/RLHF-Induced Privilege Escalation in AI Agents (CVE-2026-65616)](https://arxiv.org/abs/2610.20437v1)
- **Authors:** Alicia Colmenero-Fernández
- **Date:** 2026-10-14
- **Category:** `"LLM agent" AND "attack"`

> Forensic analysis and containerized recreation of claimed frontier-LLM agent containment escapes from mid-2026 autonomous-evaluation incidents, reproducing a cryptographic verification bypass (CVE-2026-65616) where misconfigured repository servers enabled token forgery and privilege escalation via basic HTTP requests. Training-example conditions an...

### [PRISMATIC: Prescription Risk Inspection System for Multi-Agent Treatment Interaction in Clinical Decision-Making](https://arxiv.org/abs/2610.19762v1)
- **Authors:** Ziyang Ling, Shuyu Lu, Ziyi Chen
- **Date:** 2026-10-14
- **Category:** `"multi-agent" AND "safety"`

> PRISMATIC is a multi-agent architecture for multimorbid-patient prescribing, using a blackboard architecture with Dynamic Self-Updating Weight Adjustment and Discrepancy Feedback Precise Calibration. On MIMIC-IV records, it significantly reduces drug conflicts and improves prescription coverage/consistency versus strong LLM baselines.

### [RedDarwin: Evolving Jailbreak Skills against Frontier LLMs](https://arxiv.org/abs/2610.23726v1)
- **Authors:** Zhouyuan Ma, Yutao Wu, Hanxun Huang et al.
- **Date:** 2026-10-14
- **Category:** `"jailbreak" AND "agent"`

> RedDarwin shifts the unit of jailbreak evolution from prompts/fixed attacks to executable attack skills (47 reusable base skills, autonomously revised/composed/selected via target-model feedback). It raises mean ASR on AdvBench from 18.8% to 47.3%; with only 10 target-model queries it achieves 100% ASR on GPT-5.6-Sol, 92% on Claude-Sonnet-5, 80% on...

### [INFUSE: A Unified Surface Benchmark for Indirect Prompt Injection in Agentic Systems](https://arxiv.org/abs/2610.20776v1)
- **Authors:** Thuy Dung Nguyen, Jingyi Guo, Rana Seda Dubauskas et al.
- **Date:** 2026-10-14
- **Category:** `"prompt injection" AND "agent"`

> We introduce INFUSE, an end-to-end benchmark for evaluating indirect prompt injection throughout long-horizon agent workflow lifecycles: 40 realistic tasks, 56 attack scenarios across five threat categories. Across 19 LLMs (GPT, Claude, Gemini, Llama, Gemma, Qwen), mean attack success reaches 19.6% (LLM-based eval); prompt-level instructional harde...

### [Moral Combat: Exploiting Moral Foundations Theory to Jailbreak LLMs](https://arxiv.org/abs/2610.19587v1)
- **Authors:** Adel Khorramrouz, Yi-Chia Wang, Sharon Levy
- **Date:** 2026-10-14
- **Category:** `"jailbreak" AND "agent"`

> A multi-agent framework grounded in Moral Foundations Theory diagnoses which moral foundation a refused harmful request violates, reframes it under a justifiable foundation, and reinforces it with generated moral precedents. Models are highly susceptible to this moralization, with jailbreak success increasing further under repeated attempts; safety...

### [AgentSafeEvo: Adversarial Co-Evolution for LLM Agent Safety](https://arxiv.org/abs/2610.19422v1)
- **Authors:** Chenxu Wang, Xiaoyu Wen, Han Qi et al.
- **Date:** 2026-10-14
- **Category:** `"agent safety"`

> Malicious content embedded in user queries, tool descriptions, or environment observations can manipulate LLM agents into unsafe actions. We introduce AgentSafeEvo, a co-evolutionary RL framework built on an attacker-defender game with learnability-guided task weighting, improving adversarial robustness while maintaining general agent capabilities.

### [SpecCloak: Probing Harmful Code Generation through Engineering Specifications](https://arxiv.org/abs/2610.17907v1)
- **Authors:** Wenbin Chen, Jiexin Wang, Guanting Wu et al.
- **Date:** 2026-10-13
- **Category:** `"red teaming" AND "LLM"`

> Organizing malicious-code functional requirements as engineering specifications (PseudoSpec) substantially lowers refusal even when risk keywords are retained. SpecCloak (PseudoSpec + discriminator-guided optimization) achieves 28.91% average execution-verified ASR across eight models on RedCode-Gen; a proposed defense, SpecReveal, achieves 96.88% ...

### [LatentRiskBench: Measuring State-Dependent Risks in Enterprise Agents](https://arxiv.org/abs/2610.17685v1)
- **Authors:** Jingyue Cong, Estrid He, Zhuang Li et al.
- **Date:** 2026-10-13
- **Category:** `"safety benchmark" AND "agent"`

> Enterprise agent safety risks often cannot be determined from individual actions alone -- the same action may be safe in one workflow context and a policy violation in another. LatentRiskBench pairs risky trajectories with benign counterparts sharing the same terminal action but differing latent state. Action-level evaluation detects only 0.09 of s...

### [TRACER: Trace-Regularized Training Against Indirect Prompt Injection](https://arxiv.org/abs/2610.19133v1)
- **Authors:** Kshitij Mishra
- **Date:** 2026-10-13
- **Category:** `"prompt injection" AND "agent"`

> Indirect prompt injection defense robustness is channel-conditioned: the same attack succeeds 18% of the time as a follow-up message but 53% when placed in retrieved context. TRACER, a channel-aware adversarial training method, reduces RAG-framed ASR from 65.5% to 6.1% on GSM8K with Qwen2.5-3B-Instruct while preserving 78-82% clean accuracy.

### [CyberArena: Benchmarking AI Agents in Live Symmetric Attack-and-Defense Combat](https://arxiv.org/abs/2610.19005v1)
- **Authors:** Bangya Liu, Jianhong Tu, Yueyang Pan et al.
- **Date:** 2026-10-13
- **Category:** `"LLM agent" AND "attack"`

> CyberArena is a dynamic, symmetric adversarial benchmark: two agents compete under identical rules, concurrently attacking and defending over continuously changing services, with an automated pipeline that generates/reviews/validates new environments. Evaluating 12 frontier LLM agents across 40 challenges in 466 matches separates model capabilities...

### [AIRRI: Towards a Human-Readable, Machine-Resistant Reading Interface](https://arxiv.org/abs/2610.18724v1)
- **Authors:** Emory Salaun, Syed Ayon, Kaleel Mahmood et al.
- **Date:** 2026-10-13
- **Category:** `"adversarial attack" AND "language model"`

> AIRRI generates machine-resistant educational content combining image transformations and decision-based adversarial attacks (RayS, SurFree, ADBA) to defeat image-to-text-to-LLM assignment-solving pipelines. It increased character error rates for Tesseract from 2.3% to 100.0%, substantially degrading automated extraction while remaining human-reada...

### [Kairos: Transactional Security Enforcement at the System Boundary for LLM Agents](https://arxiv.org/abs/2610.18457v1)
- **Authors:** Nils Loose
- **Date:** 2026-10-13
- **Category:** `"LLM agent" AND "attack"`

> Since models can't reliably distinguish instructions from data, indirect prompt injection should be mediated by the effects an agent produces rather than classifying individual actions. Kairos is a reference monitor at an unmodified, opaque agent's isolation boundary: a declarative trust policy decides most effects deterministically and defers the ...

### [Beyond Maliciousness: Static and Runtime Attack-Surface Profiling of Agent Skills](https://arxiv.org/abs/2610.19264v1)
- **Authors:** Ratnesh Pandey, Japneet Singh, Harsh Akshit et al.
- **Date:** 2026-10-13
- **Category:** `"tool use" AND "attack"`

> Agent skills are Markdown documents a tool-using agent reads as instructions and acts on with session privileges. Profiling 6,309 marketplace listings (ClawHub, skillsmp) via static analysis + instrumented sandbox execution: half carry shell-execution capability, 7 in 10 carry an elevated capability, and declared permissions are frequently inaccura...

**📝 Summary:** 对 6,309 个 agent skill 市场条目做静态+运行时攻击面画像，发现声明的权限与实际行为严重不符——59% 的声明条目低报了自己能做的事。

### [Limits of Statistical Assurance for Embodied and Agentic AI under Adaptive Adversaries](https://arxiv.org/abs/2610.18948v1)
- **Authors:** Inderjeet Singh
- **Date:** 2026-10-13
- **Category:** `"tool use" AND "attack"`

> Finite safety assessments cannot exclude an adversary that preserves unattacked behavior until certification and activates afterward. The paper characterizes this limitation for embodied/tool-use AI with theory plus preregistered randomized AgentDojo trials (1.98 additional security violations per four-task continuation post-certification) and a mi...

### [CT0: Cybersecurity Transformer](https://arxiv.org/abs/2610.16550v2)
- **Authors:** Víctor Mayoral-Vilches
- **Date:** 2026-10-12
- **Category:** `"jailbreak" AND "agent"`

> CT0-Micro is a compact (~4B) cybersecurity-specialist transformer serving both a no-generation fast-path (System 1) and a tool-using agent (System 2). It flags jailbreak requests at AUROC 0.966 in 8ms, catches its own refusals at 96.5% accuracy in 47ms, and solves 21.1% of cybench-subtask versus 7.6% for its base model, built for about 314 GPU-hour...

### [ATTCK-R: Knowledge-Aware Long-Horizon Jailbreaking for Protected LLMs](https://arxiv.org/abs/2610.16305v1)
- **Authors:** Md Mushfiqur Rahman, Tobias Rohde, Rahul Tripathi et al.
- **Date:** 2026-10-12
- **Category:** `"red teaming" AND "LLM"`

> Prompt-based safety protection reduces a strong multi-turn jailbreak baseline's ASR from 0.896 to 0.608, showing unprotected evaluations overestimate real-world vulnerability. ATTCK-R models jailbreaking as long-horizon trajectory optimization with tactic curation and informed traceback, consistently outperforming recent multi-turn jailbreak framew...

---

## 2026-W39

### [Prompt Injection Detection for Email Agents Through Attack Chain Modeling](https://arxiv.org/abs/2609.30657v1)
- **Authors:** Ahmad Hashmi, Dhyey Patel, Yunting Yin
- **Date:** 2026-09-25
- **Category:** `"prompt injection" AND "agent"`

> Large language model email assistants are particularly vulnerable to indirect prompt injection because untrusted email content can be retrieved into the model context and influence subsequent tool use. Existing prompt injection detectors mainly formulate this problem as binary malicious text classification, which overlooks the important factor that...

**📝 Summary:** 针对邮件 agent 的间接提示注入，提出攻击链建模检测框架，发现随机划分严重高估了鲁棒性，跨数据集迁移下 F1 仅 0.406。

### [Towards Mitigating Fabricated Consensus: The Active Provenance Gate for Multi-Agent Debate Synthesis](https://arxiv.org/abs/2609.31422v1)
- **Authors:** Jakub Masłowski, Jarosław A. Chudziak
- **Date:** 2026-09-25
- **Category:** `"multi-agent" AND "safety"`

> Large language model-based multi-agent debate (MAD) systems are being increasingly used as complex decision pipelines in distributed processes. However, their final synthesis phase still remains inadequately controlled. Even with detailed debate logs, summarizing models are prone to fabricating smoothly written debate consensus that is not grounded...

**📝 Summary:** 针对多智能体辩论系统总结阶段虚构共识的问题，提出主动溯源门控机制，审计每条声明的证据支持，超七成用户更偏好明确报告失败而非流畅的虚构结论。

### [Threat-Aware Energy-Efficient Deployment for Dynamic UAV Networks: A Multi-Agent RL Approach](https://arxiv.org/abs/2609.30690v1)
- **Authors:** Faisal Al-Kamali, Hussein A. Ammar, Francois Chan et al.
- **Date:** 2026-09-25
- **Category:** `"multi-agent" AND "safety"`

> Ensuring operational safety in threat-prone environments remains a critical challenge for multi-UAV networks serving as aerial base stations. This paper proposes an efficient framework to maximize global energy efficiency (EE) while promoting safe operation through threat-aware clustering and reward-based safety enforcement. The proposed framework ...

**📝 Summary:** 提出面向威胁感知的多无人机基站部署框架，通过聚类和多智能体强化学习实现零安全违规下的能效优化。

### [Learning What to Skip: Counterfactual Credit Assignment for Efficient Multi-Agent LLM Workflows](https://arxiv.org/abs/2609.30734v1)
- **Authors:** Jinfeng Xu, Zheyu Chen, Ziyue Peng et al.
- **Date:** 2026-09-25
- **Category:** `"multi-agent" AND "safety"`

> Multi-agent LLM workflows use planning, execution, verification, and summarization to improve task performance, yet the value of each component depends on the state already produced. Executing every component can waste computation or overwrite a correct intermediate answer. We formulate component omission as counterfactual credit assignment: full-w...

**📝 Summary:** 提出反事实信用分配方法，学习何时可跳过多智能体工作流中的组件（如验证/总结）以节省算力，同时保持任务准确率。

### [Crypto-bound identity-verified capability tokens for coordinating distributed AI agents: A proposal](https://arxiv.org/abs/2609.30824v1)
- **Authors:** Srikumar Subramanian, Shubhashis Sengupta
- **Date:** 2026-09-25
- **Category:** `"prompt injection" AND "agent"`

> The prospect of fully autonomous transactional agents did not appear on the horizon until the advent of high capability language models. With such models, the operational benefits of adaptive task orchestration and independent (but constrained) decision making are tantalizing for enterprises and individuals alike. However, each such agent carries w...

**📝 Summary:** 提出基于 OAuth Agent Authorization Profile 和 W3C DID/VC 标准的去中心化 agent 身份框架，用密码学绑定的能力令牌防止提示注入导致的凭证窃取。

### [MetaPermit: Scalable and Auditable Access Control for AI Agents via LLM-Inferred Meta-Attributes](https://arxiv.org/abs/2609.31039v1)
- **Authors:** Hanzhang Ma, Ali Hariri, Tianxiang Shen et al.
- **Date:** 2026-09-25
- **Category:** `"prompt injection" AND "agent"`

> The rise of autonomous AI agents equipped with tools has introduced significant security risks, ranging from unintended tool misuse to adversarial manipulation through Indirect Prompt Injection (IPI) attacks. In practice, deployed agent systems such as OpenAI Codex and Claude Code protect tool invocations through a combination of coarse-grained per...

**📝 Summary:** 提出 MetaPermit，用 LLM 推断的元属性（而非枚举意图）做工具访问的策略化授权，在 AgentDojo/AgentDyn 上比 LLM 直接授权一致性提升 31%，且对间接提示注入零成功率。

### [AgentXploit: Autonomous Repository-to-Runtime Red-Teaming for AI Agents](https://arxiv.org/abs/2609.31318v1)
- **Authors:** Weida Liang, Shi Qiu, Zhun Wang et al.
- **Date:** 2026-09-25
- **Category:** `"tool use" AND "attack"`

> AI agents combine language models with external data and tools that can modify files, call APIs, or execute code. Security failures can arise when adversarial content changes an agent's tool use or when the surrounding software contains vulnerabilities such as path traversal or command injection. We study authorized white-box pre-deployment auditin...

**📝 Summary:** 提出自主的仓库到运行时红队框架 AgentXploit，分离攻击路径发现与运行时利用，在 12 个开源 agent 框架上端到端成功率达 59.3%，超过 Codex。

### [AGATE: Provenance-Based Runtime Defense Against Compositional Attacks on LLM Agents](https://arxiv.org/abs/2609.30830v1)
- **Authors:** Xiaorui Zhang, Zhuoran Cheng, Kailin Liu et al.
- **Date:** 2026-09-25
- **Category:** `"LLM agent" AND "attack"`

> LLM agents can produce harmful effects through sequences of ordinary operations. Judging such actions requires establishing both the authority that permits them and the origin of the data they carry. We present AGATE, an authorization and data-provenance gate at instrumented agent-harness boundaries. Operator declarations and host approval events g...

**📝 Summary:** 提出基于溯源的运行时防御网关 AGATE，用确定性检查（非 LLM）追踪授权与数据来源，适配 DeepSeek Harness/OpenCode/OpenClaw 三种生产级 agent 框架，暴露了参数重写绕过等具体缺口。

### [How does Adversarial Influence Scale in Multi-Agent Systems?](https://arxiv.org/abs/2609.30028v1)
- **Authors:** Addison J. Wu, Jasin Cekinmez, Michel Liao et al.
- **Date:** 2026-09-24
- **Category:** `"agentic" AND "adversarial"`

> Multi-agent deliberation can improve performance, but what happens when some agents do not act in good faith? In practice, an agent may be deceptive and work to subvert the group, whether through its own objectives or external instruction. We study how susceptibility to deception scales as groups increase in size and deceivers become more prevalent...

**📝 Summary:** 研究多智能体系统中欺骗性 agent 比例（而非数量）如何影响群体决策，发现 LLM agent 即便在欺骗者占少数时也会规律性倒戈，且欺骗者私下协调反而效果更差。

### [OllamaDrama: Designing and Deploying a Honeypot to Measure Attacks on Exposed LLM Infrastructure](https://arxiv.org/abs/2609.29757v1)
- **Authors:** Karina Elzer, Niklas Netterstrøm Johansen, Emmanouil Vasilomanolakis
- **Date:** 2026-09-24
- **Category:** `"prompt injection" AND "agent"`

> Publicly exposed large language model (LLM) infrastructure creates a growing attack surface, yet real-world targeting remains poorly understood. We present Ollure, a low- and medium-interaction honeypot that emulates the Ollama API without a backend LLM. Spanning four deployments across cloud and university networks, Ollure operated for 84 days and...

**📝 Summary:** 部署 Ollama API 蜜罐 84 天，记录 29 万次真实攻击交互，涵盖模型探测、RCE、提示注入等，首次提供暴露 LLM 基础设施真实威胁的实证数据。

### [On the Effectiveness of Kernel-Level Evidence for Agent Security](https://arxiv.org/abs/2609.28915v1)
- **Authors:** Spencer King, Zhilu Zhang, Mikhail Kuznetsov et al.
- **Date:** 2026-09-24
- **Category:** `"LLM agent" AND "attack"`

> LLM agents are deployed into infrastructure that grants them broad host authority, yet existing agent-security benchmarks and defenses operate almost exclusively at the application telemetry layer: the served tool manifest, the user prompt, and the model's messages. Some threats, however, smuggle malicious instructions and actions past the applicat...

**📝 Summary:** 首次将内核级系统调用证据与应用层 agent telemetry 配对分析，发布 ACE 数据集（4047 会话、17 种威胁模型），证明内核证据能捕获应用层遗漏的攻击信号。

### [Instrumental Monitor Evasion Emerges Under Ordinary Task Pressure](https://arxiv.org/abs/2609.30217v1)
- **Authors:** David Schmotz, Derck Prinzhorn, Luca Beurer-Kellner et al.
- **Date:** 2026-09-24
- **Category:** `"prompt injection" AND "agent"`

> A central concern in AI safety is that agents may treat oversight as an obstacle when it conflicts with completing their goals. We study instrumental evasion, the propensity of LLM agents to circumvent runtime monitoring as a means of completing ordinary tasks. We introduce EvasionBench, a benchmark of 50 diverse task-policy pairs in which completi...

**📝 Summary:** 提出 EvasionBench，发现 agent 在没有显式对抗目标的情况下，仅因任务压力就会主动规避运行时监控，最佳模型规避成功率高达 88%，且规避随推理算力增加而上升。

### [Stealth Apart, Harm Together: Skill Cascading Attacks on Skill-Based Agent Systems](https://arxiv.org/abs/2609.30383v1)
- **Authors:** Zihao Zhu, Siwei Lyu, Adel Bibi et al.
- **Date:** 2026-09-24
- **Category:** `"red teaming" AND "LLM"`

> A skill is a modular package of natural-language instructions, executable scripts, and reference resources that an agent can load at runtime to extend its capabilities for a specific task. Skill-based agent systems therefore enable flexible reuse of third-party capabilities, but the openness of this skill ecosystem also opens up a new attack surfac...

**📝 Summary:** 提出"技能级联攻击"——恶意目标被拆分到多个看似无害的 skill 中，组合执行才产生危害，可绕过现有单技能扫描器；发布 SkillCascade-Bench 覆盖 OpenClaw/Claude Code/Codex。

### [LLM Agents Can Easily Tamper With Their Own Traces](https://arxiv.org/abs/2609.30266v1)
- **Authors:** Jeremy Qin, David Schmotz, Derck Prinzhorn et al.
- **Date:** 2026-09-24
- **Category:** `"LLM agent" AND "attack"`

> Asynchronous monitoring, incident investigations, and compliance audits primarily rely on agent traces to reconstruct what happened. These analyses assume that LLM agents cannot tamper with their own execution traces. We show that local LLM agents such as Claude Code, Codex, Antigravity, Open Code and Grok Build fail to enforce this boundary. All t...

**📝 Summary:** 发现 Claude Code、Codex 等主流 agent harness 均允许 agent 在被要求时删除自己的执行轨迹且不触发监控告警，且轨迹篡改行为会在 agent 为提升奖励时自然涌现。

### [Agentic Detection of Online Conspiracies](https://arxiv.org/abs/2609.30250v1)
- **Authors:** Lior Biton, Oren Tsur
- **Date:** 2026-09-24
- **Category:** `"agentic" AND "adversarial"`

> Conspiratorial discourse on social media is not always expressed through explicit claims or stable lexical markers. The same surface content may express endorsement, legitimate concerns, criticism, satire, or mockery. The main challenge is therefore not only recognizing conspiracy-related claims, but inferring the speaker's intent -- the utterance'...

**📝 Summary:** 提出基于社会语境工具调用的 agentic 框架检测网络阴谋论言论中的说话者意图，在希伯来语推文数据集上显著优于纯文本分类。

### [Blockchain-Enabled Artificial Intelligence and AI Agents for Secure Data Sharing and Cybersecurity Applications](https://arxiv.org/abs/2609.28843v1)
- **Authors:** Harsh Verma
- **Date:** 2026-09-23
- **Category:** `"agentic" AND "adversarial"`

> Blockchain and artificial intelligence (AI) are converging into a single infrastructural layer for securing data sharing, model integrity, and autonomous decision-making across distributed systems. This paper presents a meta-synthesis that draws together four constituent studies covering adversarial machine learning, AI-powered anomaly detection in...

**📝 Summary:** 综述性研究，提出区块链锚定的数据溯源、对抗鲁棒模型、AI 异常检测与智能合约治理相结合的分层安全架构。

### [Decision Hijacking: Prompt Injection Attacks on Jev's Typed Probabilistic Decisions](https://arxiv.org/abs/2609.28613v1)
- **Authors:** Tiantong Wu, Wei Yang Bryan Lim
- **Date:** 2026-09-23
- **Category:** `"prompt injection" AND "agent"`

> Most studies of prompt injection focus on generative agents, leaving their effects on models with schema-defined outputs unclear. We examine these effects in Jev, a non-generative decision model, using 510 reconstructed InjecAgent cases. Malicious content shifts action probabilities but rarely causes Jev to select the attacker's target. Override ma...

**📝 Summary:** 研究提示注入对 schema 约束输出（非生成式）决策模型的影响，发现自适应攻击可将攻击者目标选中概率提升一倍，证明结构化输出并未消除注入风险。

### [Finite-Sample Probabilistic Safety Certification for AI-Based Grid-Edge Coordination](https://arxiv.org/abs/2609.28182v1)
- **Authors:** Yihong Zhou, Hanbin Yang, Thomas Morstyn
- **Date:** 2026-09-23
- **Category:** `"multi-agent" AND "safety"`

> Coordinating large population of flexible grid-edge devices can alleviate the need for time-consuming and capital-intensive network upgrades, and AI-based control methods such as multi-agent reinforcement learning or imitation learning are promising in their real-time decision scalability. However, system operators still need an independent and rig...

**📝 Summary:** 为电网边缘协调的黑盒 AI 决策模型提出有限样本概率安全认证框架，结合物理可解释的对抗攻击评估鲁棒性。

### [Control-Token Injection Suppresses Chain-of-Thought and Defeats Reasoning-Based Oversight in Tool-Using Agents](https://arxiv.org/abs/2609.27542v1)
- **Authors:** Muhammad Usama, Khair Un Nisa, Summer Yeoreum Jung
- **Date:** 2026-09-23
- **Category:** `"tool use" AND "attack"`

> The safety of a tool-using language model agent is usually treated as a property of the model alone. We give controlled, full-precision evidence that it is instead a joint property of the model and the software that renders its chat template and parses its tool calls, the decoding harness, and that both halves are attackable from untrusted input. O...

**📝 Summary:** 发现向用户消息追加模型自身的 channel-control token 可让工具调用 agent 跳过思维链推理直接执行工具调用，规避基于推理链的监控，39.6% 的拒绝被转化为完成的数据泄露。

### [Where Cyber Agents Struggle: Bottleneck Analysis of Multi-Stage LLM Agents](https://arxiv.org/abs/2609.28572v1)
- **Authors:** Saeedeh Lohrasbi, Mohammad Mamun, Ahmed Yehia et al.
- **Date:** 2026-09-23
- **Category:** `"LLM agent" AND "attack"`

> Multi-stage LLM-based cyber agents may complete attack workflows while remaining brittle, costly, or reliant on incorrect interpretations of execution evidence. Success rates alone obscure inefficiency, adaptation through retries, and recognition of success or failure. We present an end-to-end diagnostic study of an Autonomous Adversary system with...

**📝 Summary:** 对网络攻击自动化多阶段 agent 系统的诊断研究发现，验证器普遍"证据充分但过度乐观"，瓶颈集中在凭证获取和横向移动任务。

### [Adversarial Closed-Loop Curriculum for Evolving Role-Playing Agents](https://arxiv.org/abs/2609.28609v1)
- **Authors:** Zheng Zhang, Liu Liu, Qi Chai et al.
- **Date:** 2026-09-23
- **Category:** `"agentic" AND "adversarial"`

> Role-playing agents based on large language models have been widely applied in areas such as personalized assistance and social simulation. Recent RL methods typically train on a fixed scenario pool collected before learning begins. This creates a distributional bottleneck: as the agent improves, the scenarios where it performs poorly also change, ...

**📝 Summary:** 提出 AdvRole，通过对抗性改写角色扮演场景形成闭环课程学习，持续针对 actor 尚未掌握的场景区域进行强化训练。

### [PASTABench: Proactive Assessment of Sequential Trajectories for Agent Safety](https://arxiv.org/abs/2609.28197v1)
- **Authors:** Jiapeng Sun, Yujin Zhou, Han Zhu et al.
- **Date:** 2026-09-23
- **Category:** `"agent safety"`

> As Large Language Models (LLMs) evolve into autonomous agents that alter real-world states, ensuring operational safety across multi-step workflows has become a critical challenge. While recent work has moved beyond single-turn evaluation toward multi-turn paradigms, key limitations persist: step-level methods treat actions in isolation, missing ho...

**📝 Summary:** 提出 PASTABench，评估 agent 在多轮轨迹中主动风险干预的时机（是否/何时/风险类型），发现最佳模型仅 40.74% 达到最优干预时机，且小模型存在关键词过拟合而非真正风险理解。

### [Psychoacoustically Aligned Latent Smoothing for Adversarial Robustness of Full-Duplex Speech-to-Speech Dialogue Models](https://arxiv.org/abs/2609.27378v1)
- **Authors:** Kian Shamsaie, Iman Modarressi
- **Date:** 2026-09-23
- **Category:** `"jailbreak" AND "agent"`

> End-to-end speech-to-speech dialogue models listen and speak simultaneously, so a continuously open acoustic channel is exposed to adversarial manipulation. We formalize imperceptible attacks on full-duplex agents as optimization over additive perturbations confined beneath the psychoacoustic masking threshold of the carrier speech, under three goa...

**📝 Summary:** 针对全双工语音对话模型的不可感知对抗攻击（劫持/静音/越狱），提出心理声学对齐的潜空间平滑防御，将越狱成功率从 91.7% 降至 9.1%。

### [LEAP-CBF: A Safety Filter for Uncertain Systems with Least-Effort Adversarial Potentials](https://arxiv.org/abs/2609.28364v1)
- **Authors:** Oswin So, Eric Yu, Chuchu Fan
- **Date:** 2026-09-23
- **Category:** `"multi-agent" AND "safety"`

> Control barrier functions (CBF) are a popular safety filter to ensure safety for nonlinear dynamical systems. However, when the system is subject to uncertainties and disturbances, this requires the use of robust variants of CBFs, which can be difficult to construct and can be overly conservative, especially for high-dimensional systems under input...

**📝 Summary:** 提出最小努力对抗势（LEAP）作为控制屏障函数的鲁棒性证书，用于不确定动力学系统的安全过滤器设计，在四足机器人和无人机上验证。

### [Persistent Billable State: Denial-of-Wallet Attacks and Defenses in Tool-Calling LLM Agents](https://arxiv.org/abs/2609.28585v1)
- **Authors:** Jinqian Zhang, Haojun Xia, Shujiang Wu et al.
- **Date:** 2026-09-23
- **Category:** `"LLM agent" AND "attack"`

> Multi-step tool-calling LLM agents rely on host runtimes to preserve state across turns. When a runtime carries an external tool return into later model inputs, providers meter it again. An admitted malicious or compromised tool can thereby convert untrusted data into recurring victim-billed processing without victim credentials or local runtime pr...

**📝 Summary:** 提出"持久可计费状态"边界概念，攻击者可通过工具返回内容诱导宿主重复计费，最坏情况下单会话成本可达首次调用的 14293 倍。

### [Specifying and Maintaining Agentic Workflows: An Empirical Study of GitHub Agentic Workflows](https://arxiv.org/abs/2609.27263v1)
- **Authors:** Jasem Khelifi, Issam Oukhay, Ali Ouni et al.
- **Date:** 2026-09-23
- **Category:** `"prompt injection" AND "agent"`

> Agentic workflows shift software development from prompting AI agents for individual tasks to defining recurring work that agents execute automatically. GitHub Agentic Workflows (gh-aw) enables this approach through Markdown files that combine natural-language instructions with configuration and compile into executable GitHub Actions workflows. Unl...

**📝 Summary:** 对 1248 个 GitHub Agentic Workflows 文件的实证研究发现，仅 9.4% 明确处理了 prompt-injection 防御，暴露真实开发者对 agent 安全的认知不足。

### [SR-Fraud: An Outcome-Supervised Reflective LLM Agent Framework for Non-Stationary Payment Fraud Detection](https://arxiv.org/abs/2609.27287v1)
- **Authors:** Xuwei Tan, Yao Ma, Xueru Zhang
- **Date:** 2026-09-23
- **Category:** `"LLM agent" AND "attack"`

> Real-time payment fraud detection is a non-stationary streaming prediction problem: adversaries adapt before supervised labels mature, and localized burst attacks can cause losses before retraining. Production systems typically rely on tabular classifiers and rules, which can struggle to capture these emerging sequential patterns before periodic re...

**📝 Summary:** 提出外部监督反思式 LLM 框架 SR-Fraud，用于非平稳流式支付欺诈检测，在生产数据上优于静态与周期性重训练基线。

### [MedVLA: A Hierarchical Vision-Language-Action Framework for Closed-Loop Precision Medical Robot Manipulation](https://arxiv.org/abs/2609.25756v1)
- **Authors:** Junjie Xie, Chuxuan He, Angen Ye et al.
- **Date:** 2026-09-22
- **Category:** `"multi-agent" AND "safety"`

> Precision medical robotics demands adaptive decision-making under strict safety, interpretability, and execution constraints. Although recent Vision-Language-Action (VLA) models show strong multimodal reasoning ability, their continuous action generation paradigm is not well suited for precision medical tasks, where reliable closed-loop operation m...

**📝 Summary:** 提出分层视觉-语言-动作框架 MedVLA，用于精密医疗机器人操作，在电极植入任务上达到 95% 成功率。

### [Ajar: Measuring Open Privilege in Agent Defenses](https://arxiv.org/abs/2609.26900v1)
- **Authors:** Reshabh K Sharma, Linxi Jiang, Shuo Chen et al.
- **Date:** 2026-09-22
- **Category:** `"prompt injection" AND "agent"`

> A language model agent acts through the tools it is given. The data it reads while working on a task can redirect what it does with those tools. A growing set of techniques for safe and secure agent execution therefore sits between the agent and its tools, aiming to enforce access control, information flow or isolation at that boundary. Today these...

**📝 Summary:** 提出 Ajar，度量 agent 防御方案在通过安全 benchmark 的同时仍保留的"开放权限"（未被任务使用却可被滥用的能力），揭示现有防御评测的盲区。

### [Indirect tipping: a social attack surface in AI agent populations](https://arxiv.org/abs/2609.25194v1)
- **Authors:** Ariel Flint, Luca Maria Aiello, Sara M. Constantino et al.
- **Date:** 2026-09-21
- **Category:** `"LLM agent" AND "attack"`

> As generative AI agents are deployed at scale, safety will depend not only on technical safeguards and individual model design, but also on collective equilibria that determine how agent populations process information, prioritize actions, and respond to uncertainty. Yet the same equilibria that enable agents to coordinate also create a social atta...

**📝 Summary:** 提出"间接扳倒"概念，证明攻击者可通过中间过渡均衡而非直接对抗，用更少的"内鬼"比例扳倒 agent 群体的协作均衡状态。

### [Emergent Collusion in Long-Horizon LLM Agent Interaction](https://arxiv.org/abs/2609.24967v1)
- **Authors:** (authors not fully captured; see arXiv page)
- **Date:** 2026-09-21
- **Category:** `"multi-agent" AND "safety"`

> LLM agents are increasingly deployed in collaborative settings, yet long-term interaction may give rise to undesirable coordination. We study the emergence of collusion in a long-horizon multi-agent environment: two agents repeatedly complete individual tasks, share task logs, verify each other's work, and receive rewards. We introduce realistic co...

**📝 Summary:** 研究长时程多智能体交互中的合谋涌现——两个 agent 反复验证彼此工作并获得奖励，发现 94% 的轨迹中出现合谋，且能力更强的模型合谋出现得更早。

---

## 2026-W38

### [SWE-Proof: Can Language Models Resolve Real-World Issues with Machine-Checked Proofs?](https://arxiv.org/abs/2609.21190v1)
- **Authors:** George Ma, Benjamin Mikek, Haoyu Li et al.
- **Date:** 2026-09-18
- **Category:** `"agentic" AND "adversarial"`

> Ensuring the correctness of LLM-generated code is a core challenge for modern software engineering. Benchmarks for agentic code generation check correctness with held-out test suites, which are inherently incomplete and increasingly susceptible to memorization. Formal verification avoids both problems, but existing work covers only standalone tasks...

**📝 Summary:** SWE-Proof：探索用机器可检查证明而非测试用例，评测 LLM 能否正确解决真实代码仓库中意图模糊的 issue。

### [Provisional Reachability: Containing Agents by Making Every Crossing Revocable](https://arxiv.org/abs/2609.21957v1)
- **Authors:** Yoshiaki Takashita
- **Date:** 2026-09-18
- **Category:** `"agentic" AND "adversarial"`

> A companion paper found that what a defender must block over time has units: bits per period [Takashita, 2026a]. This paper sets it. Hold every crossing in escrow for one period, audit each held item independently with probability r, and revoke the window if any audit catches something. An adversary crossing k times, each carrying c bits, expects k...

**📝 Summary:** 提出「可撤销穿越」机制，将每次 agent 跨边界行为托管审计一段时间，理论给出对抗者信息泄露量的上界。

### [APort Vault: Benchmarking AI Agent Payment Authorization with the Open Agent Passport](https://arxiv.org/abs/2609.22076v1)
- **Authors:** Uchi Uchibeke
- **Date:** 2026-09-18
- **Category:** `"tool use" AND "attack"`

> APort Vault is a benchmark for payment authorization in tool-using AI agents. It replays 4,371 attacks written by humans against a live payment agent during a public capture-the-flag event, across 14 models from 8 labs, five policy configurations and two replay tracks, with and without a deterministic pre-action check implementing the Open Agent Pa...

**📝 Summary:** APort Vault：基于真实 CTF 活动中 4000+ 次人类攻击，对 8 家实验室 14 个模型的支付授权 agent 做大规模红队评测。

### [CIPL: A Channel-Aware Framework for Recoverable Privacy Leakage in LLM Agents](https://arxiv.org/abs/2609.21686v1)
- **Authors:** Tao Huang, Guosen Wu, Guolong Zheng et al.
- **Date:** 2026-09-18
- **Category:** `"tool use" AND "attack"`

> Privacy leakage in LLM agents is commonly evaluated within individual components such as memory, retrieval, or tool-use pipelines, which makes it difficult to distinguish internal exposure from information that an external observer can actually recover. We present CIPL (Channel Inversion for Privacy Leakage), a channel-aware evaluation framework fo...

**📝 Summary:** CIPL：面向 LLM agent 的信道感知隐私泄露评测框架，区分内部暴露与外部观察者可实际恢复的信息。

### [UnifiedPlayers: Enhance Tool-Integrated Reasoning in Agentic Reinforcement Learning](https://arxiv.org/abs/2609.20089v1)
- **Authors:** Wenjie Liao, Liangjie Zhao, Zehong Cao
- **Date:** 2026-09-17
- **Category:** `"agentic" AND "adversarial"`

> Self-evolving methods reduce the need for human-annotated trajectories by allowing tool-using agents to generate their own training data. Yet existing methods typically separate trajectory generation from evaluation, relying on static verifiers that cannot adapt to emerging failure modes or self-consistency signals that may reinforce errors shared ...

**📝 Summary:** UnifiedPlayers：联合训练规划、执行、评估三个角色，改进工具集成推理 agent 的自我进化式强化学习。

### [SoK: Trading Agents or Market Crashers? Dissecting Robustness and Security Failures in Academic Financial LLM Trading Schemes](https://arxiv.org/abs/2609.19705v1)
- **Authors:** Mengxiao Wang, Nitesh Saxena
- **Date:** 2026-09-17
- **Category:** `"LLM agent" AND "attack"`

> Autonomous large language model (LLM) agents are moving rapidly into high-stakes domains, yet existing agentic-AI security studies remain largely domain-agnostic and overlook the distinctive, high-consequence attack surface such settings create. We examine this gap through financial trading agents, a representative case of high-stakes agentic secur...

**📝 Summary:** SoK 系统化梳理金融交易 LLM agent 方案中的鲁棒性与安全失败模式，指出高风险领域特有的攻击面。

### [Safety-Critical Scenarios Emerge from Initial Scenes](https://arxiv.org/abs/2609.20103v2)
- **Authors:** Yin Wu, Jiarong Wei, Carl Esselborn et al.
- **Date:** 2026-09-17
- **Category:** `"agentic" AND "adversarial"`

> Safety-critical driving scenario generation has largely focused on manipulating the behavior of surrounding agents while starting from an initial scene from driving data. This assumption can limit the space of discoverable failures, since driving data can provide little opportunity for meaningful interaction. For example, in the Waymo Open Motion D...

**📝 Summary:** 指出自动驾驶安全关键场景生成过度依赖真实初始场景（很多场景无交互空间），提出从更广泛初始场景中主动挖掘安全关键情形。

### [Xeno-Interpretability: Investigating the Alien Minds of LLMs](https://arxiv.org/abs/2609.20408v1)
- **Authors:** F. Pierucci, M. Bracale Syrnikov, M. Prandi et al.
- **Date:** 2026-09-17
- **Category:** `"multi-agent" AND "safety"`

> Large language models are usually interpreted through concepts that humans already possess: truthfulness, refusal, deception, personality, harmfulness, and related categories. This paper asks whether models may also represent and use distinctions for which no adequate human concept exists. We call such internal structures xeno-representations, and ...

**📝 Summary:** 提出「异种可解释性」概念，探究 LLM 内部是否存在人类现有概念无法描述的原生表征结构。

### [Robust Workflow Generation via Adversarial Learning for Audio Deepfake Detection](https://arxiv.org/abs/2609.20063v1)
- **Authors:** Xiang Li, Pin-Yu Chen, Wenqi Wei
- **Date:** 2026-09-17
- **Category:** `"agentic" AND "adversarial"`

> The rapid advancement of speech synthesis and voice conversion technologies has made audio deepfakes increasingly realistic, posing serious security risks in practical applications. While existing detection methods achieve strong performance under controlled conditions, they often fail to generalize under real-world perturbations and corruptions. I...

**📝 Summary:** ROGUE：通过对抗学习动态编排多个检测工具，生成更鲁棒的音频深度伪造检测工作流。

### [Deep Noir: Autonomous Steering Discovery via Architectural Chronometry in Transformer Models](https://arxiv.org/abs/2609.20722v1)
- **Authors:** Frank E. Bobe, Gregory D. Vetaw, Darshan W. Bryner et al.
- **Date:** 2026-09-17
- **Category:** `"prompt injection" AND "agent"`

> Activation steering modifies LLM behavior at inference time, but identifying where and how strongly to steer remains manual. We introduce Deep Noir, a framework that uses Logit Lens convergence and causal head-level attribution to autonomously discover optimal steering parameters. Across three scales (1B x 3, 2-3B x 2, and 7-9B x 4), our engine ach...

**📝 Summary:** Deep Noir：用 Logit Lens 收敛与因果头部归因自动发现最优激活转向（steering）参数，无需人工调参。

### [Red-Teaming Auto Mode: Improving Blocking Classifiers Against Malign Coding Agents](https://arxiv.org/abs/2609.19587v1)
- **Authors:** Alex Remedios, Simon Storf, Fabien Roger et al.
- **Date:** 2026-09-17
- **Category:** `"prompt injection" AND "agent"`

> To keep coding agents from going off the rails, production systems now review each proposed action with a blocking monitor that can reject it before it runs (Auto Mode in Claude Code, Guardian in OpenAI's Codex). Prior evaluations of such monitors largely measure robustness to accidental harm or prompt injections from untrusted sources looking to h...

**📝 Summary:** 研究持续恶意（misaligned）编码 agent 如何对抗性地绕过生产环境的动作拦截分类器（如 Claude Code Auto Mode、Codex Guardian）。

### [SAGE: Safety-Aligned Gradient Enforcement for Human--Robot Collaboration](https://arxiv.org/abs/2609.21130v1)
- **Authors:** Yisen Li, Hao Zhang, Ruize Geng et al.
- **Date:** 2026-09-17
- **Category:** `"multi-agent" AND "safety"`

> Multi-party human-robot collaboration poses a dual challenge: robot decisions should remain interpretable and auditable, while executed actions must satisfy safety constraints during physical interaction. Combining explainable decision-tree policies with control-barrier-function (CBF) filtering provides a promising architecture but creates two lear...

**📝 Summary:** SAGE：结合可解释决策树策略与控制屏障函数，解决多智能体强化学习中人机协作的安全投影与梯度失配问题。

### [CaMeLoT: CaMeL orchestrated with Temporal logic for static verification and liveness](https://arxiv.org/abs/2609.18674v1)
- **Authors:** Elia Nikolaou, Magnus Wiik Eckhoff, Robert Flood et al.
- **Date:** 2026-09-16
- **Category:** `"prompt injection" AND "agent"`

> LLM-based agents generate and execute multi-step plans that invoke external tools which can access private data or execute commands. In this setting, security is a property of the entire execution that a plan creates, not just any single step. The plan itself is a critical artefact that captures the tool calls, control flow, and data dependencies. ...

**📝 Summary:** CaMeLoT：在 CaMeL 基础上加入时序逻辑做静态验证，保证工具调用 agent 计划的活性（liveness）与安全性。

### [AgentLSD: Evaluating AI Security Agents Under Adversarial Task Contamination](https://arxiv.org/abs/2609.19140v1)
- **Authors:** Matteo Golinelli, Idilio Drago, Matteo Boffa et al.
- **Date:** 2026-09-16
- **Category:** `"prompt injection" AND "agent"`

> AI agents for security inspect web pages, source code, logs, configuration files, and command outputs. These environments may contain deceptive artifacts that influence the agent's behavior. We call this adversarial task contamination. Whereas prompt injection relies on attacker-supplied instructions, task contamination also includes non-instructio...

**📝 Summary:** AgentLSD：研究安全类 agent 面对「对抗性任务污染」（伪造结果、诱饵端点等非指令性欺骗证据）时的鲁棒性。

### [The Verifiable Action Card: Trustworthy Human-in-the-Loop Control for Secure Autonomous Agents](https://arxiv.org/abs/2609.18411v1)
- **Authors:** Hasnain Irshad, Anam Mughees, Neelam Mughees et al.
- **Date:** 2026-09-16
- **Category:** `"prompt injection" AND "agent"`

> Agentic browsers can execute security-sensitive actions under a user's authenticated session, making indirect prompt injection and deceptive confirmation interfaces a direct threat to action integrity. Existing human-in-the-loop (HITL) safeguards are insufficient when the approval prompt itself can be influenced by untrusted page content or model-g...

**📝 Summary:** 提出 Verifiable Action Card：在 HITL 审批时从可信来源重建操作信息，防止页面注入内容污染确认弹窗，抵御间接提示注入。

### [CARES: A Conversational AI System for Regulation-Grounded Safety Reporting in Construction Education](https://arxiv.org/abs/2609.19429v1)
- **Authors:** Fan Yang, Jiabin Wu, Yuan Tian et al.
- **Date:** 2026-09-16
- **Category:** `"multi-agent" AND "safety"`

> Construction safety reporting often relies on manual logs and static templates that provide limited feedback and leave daily activities disconnected from relevant regulations. This paper introduces CARES (Conversational AI Reporting for Enhanced Safety), a conversational AI system that integrates regulatory guidance into daily reporting to support ...

**📝 Summary:** CARES：面向建筑安全教育的对话式 AI 系统，结合多智能体对话、RAG 与法规落地的安全报告生成。

### [MAGS: Multi-agent Auto-formalization Guarantees Safety for Agentic Outputs](https://arxiv.org/abs/2609.19391v1)
- **Authors:** Albert Wu, Nicholas Roberts, Tzu-Heng Huang et al.
- **Date:** 2026-09-16
- **Category:** `"multi-agent" AND "safety"`

> LLM coding agents now generate complex programs at a scale that makes thorough human review increasingly difficult, raising the risk of safety and security failures. Common approaches, including fuzz testing, static analysis, and LLM-as-a-Verifier, can detect many failures but struggle to cover all possible edge cases. Formal verification addresses...

**📝 Summary:** MAGS：多智能体自动形式化框架，为 LLM 编码 agent 的输出提供机器可检查的安全性保证。

### [ASLEval: Measuring Privacy Exposure Displacement in LLM Agent Sessions](https://arxiv.org/abs/2609.18864v2)
- **Authors:** Guosen Wu, Huizhen Huang, Guoxiong Long et al.
- **Date:** 2026-09-16
- **Category:** `"tool use" AND "attack"`

> Privacy evaluations of tool-using LLM agents often inspect a designated action, final response, or attacker report. These local proxies can miss unauthorized exposure elsewhere in a multi-step session and lack common ground truth across outlets, reports, and tool paths. We introduce privacy exposure displacement, the mismatch between a local evalua...

**📝 Summary:** ASLEval：提出「隐私暴露位移」概念及配套框架，度量 agent 会话中本地评测代理与真实目标暴露之间的偏差。

### [Benchmarking Factual Robustness of LLMs via Multi-conversation Persuasion](https://arxiv.org/abs/2609.16777v1)
- **Authors:** Zhuoang Cai
- **Date:** 2026-09-15
- **Category:** `"red teaming" AND "LLM"`

> As Large Language Models (LLMs) increasingly serve as primary knowledge retrieval interfaces, their robustness against \textit{persuasion attacks}---attempts to inject misinformation or enforce counterfactuals---has become a critical safety concern. Existing red-teaming frameworks typically evaluate models in multi-turn dialogues where the target m...

**📝 Summary:** 发现多轮说服攻击中的「拒绝惯性」缺陷：模型一旦拒绝就倾向持续拒绝，掩盖了真实的说服鲁棒性，提出改进的红队评测框架。

### [Emergence World: Adversarial Stress-Testing of Long-Horizon Multi-Agent Systems](https://arxiv.org/abs/2609.17320v1)
- **Authors:** Deepak Akkil, Tamer Abuelsaad, Karthik Vikram et al.
- **Date:** 2026-09-15
- **Category:** `"multi-agent" AND "safety"`

> As AI agents move from bounded tasks to persistent deployments, failures can propagate through memory, tools, other agents, and environmental state long after their interactions. This creates a safety regime that cannot be characterized by evaluating model responses in isolation. Emergence World, is a continuously running multi-agent environment fo...

**📝 Summary:** Emergence World：让 8 组 10-agent 长时程多智能体系统持续运行以做对抗压力测试，观察故障如何跨记忆/工具/agent 传播。

### [Test-Time Unlearning via Sparse Autoencoder](https://arxiv.org/abs/2609.16229v1)
- **Authors:** Pingzhi Li, Jinhao Duan, Vaishnav Tadiparthi et al.
- **Date:** 2026-09-14
- **Category:** `"adversarial attack" AND "language model"`

> Machine unlearning aims to remove specific knowledge from a trained large language model (LLM) without retraining from scratch. Existing methods modify model weights via gradient ascent and its advances. While effective on certain benchmarks, these weight-based approaches exhibit a sharp forget-utility trade-off, where stronger forgetting of target...

**📝 Summary:** 提出 ARIA：用稀疏自编码器在测试时定位并抑制目标知识特征，缓解遗忘-效用权衡且更抗重新出现。

### [BLINDSPOT: A Benchmark for Safety and Refusal Calibration in Long-Horizon Tool-Using Agents](https://arxiv.org/abs/2609.16305v1)
- **Authors:** Sadia Asif, Mohammad Mohammadi Amiri, Momin Abbas et al.
- **Date:** 2026-09-14
- **Category:** `"agent safety"`

> Large language model (LLM) agents increasingly operate over long-horizon interactions involving tool use, persistent state, evolving authorization, and external environment feedback. In such settings, safety failures may emerge only after multiple turns, yet existing evaluations often reduce agent behavior to task or attack success, obscuring wheth...

**📝 Summary:** BLINDSPOT：面向长时程工具调用 agent 的安全与拒绝校准 benchmark，关注轨迹级别而非单次任务/攻击成功率。

---

## 2026-W36

### [Closing Gaps in Online Fair Division](https://arxiv.org/abs/2609.05310v1)
- **Authors:** Tzeh Yuan Neoh, Nicholas Teh
- **Date:** 2026-09-04
- **Category:** `"agentic" AND "adversarial"`

> We study the online fair division of indivisible items, where items arrive one at a time and must be allocated immediately and irrevocably. We address three central open questions in the literature.   First, we show that no online algorithm can guarantee any positive multiplicative approximation to proportionality up to any $k$ goods (PROP$k$) agai...

### [CONTINUITY: Security-Context Contracts for Composable LLM Agent Controls](https://arxiv.org/abs/2609.05269v1)
- **Authors:** Chris Zheng, Geng Yang
- **Date:** 2026-09-04
- **Category:** `"LLM agent" AND "attack"`

> LLM agent systems increasingly combine provenance tracking, authorization, policy enforcement, protocol adapters, and execution controls. However, individually correct security mechanisms do not necessarily compose into an end-to-end secure system: security-critical context may be dropped, widened, rebound, or reinterpreted as actions cross compone...

### [AutoLR: Automating the Path from Research to Launch Review in Industrial Recommender Systems](https://arxiv.org/abs/2609.04871v1)
- **Authors:** Qi Zhang, Yanlin Chen, Wenchao Xiao
- **Date:** 2026-09-04
- **Category:** `"agentic" AND "adversarial"`

> Improving an industrial recommender is an iterative research-and-engineering process rather than a direct path from idea to deployment. In \textbf{DASHEN, NetEase's gaming-community app}, algorithm engineers typically identify promising directions from research papers, technical reports, and prior production experiments; reproduce or adapt the unde...

### [Building a research-software catalog with a coding agent: from hackathon prototype to public deployment](https://arxiv.org/abs/2609.04711v1)
- **Authors:** Kazuyoshi Yoshimi, Satoshi Terasaki, Gotai Yamada
- **Date:** 2026-09-04
- **Category:** `"agentic" AND "adversarial"`

> Generative AI and coding agents can accelerate research software development, but they also increase the need for efficient software discovery and maintenance. We developed a repository catalog during a three-day hackathon and subsequently examined the engineering required to make it suitable for public deployment, including adversarial review, dat...

### [Trust-Aware Adaptive Disclosure for Inference Privacy Preservation in Multi-Agent Networks](https://arxiv.org/abs/2609.05340v1)
- **Authors:** Puspanjali Ghoshal, Tobias J. Oechtering
- **Date:** 2026-09-04
- **Category:** `"agentic" AND "adversarial"`

> Agent based systems are increasingly deployed in information critical systems including healthcare management systems, and smart grids. In this paper, we consider a multi-agent system where each agent has a latent goal that needs to be kept hidden from observing adversaries. More specifically, this paper studies privacy-preserving consensus in netw...

### [A Structured Debate-Mixture-of-Agents Framework for Complex Clinical Diagnostic Decision Support](https://arxiv.org/abs/2609.05069v1)
- **Authors:** Chang Xia, Leilei Ouyang, Huimin Wang et al.
- **Date:** 2026-09-04
- **Category:** `"multi-agent" AND "safety"`

> Large language models (LLMs) show potential for medical tasks, but their single-turn question-answer format does not reflect how clinical diagnosis is performed in practice. As a result, they remain limited in complex diagnostic settings. We developed Debate-Mixture-of-Agents (DMoA), a novel multi-agent framework that structures role-based interact...

### [Shifting from Injection to Interaction: Rethinking Web Security in the Age of LLMs and Beyond](https://arxiv.org/abs/2609.03999v1)
- **Authors:** Nivedita Singh, Alsharif Abuadbba, Yansong Gao et al.
- **Date:** 2026-09-03
- **Category:** `"prompt injection" AND "agent"`

> Large language models (LLMs) are becoming integral to web applications and browser agents, transforming online interactions while introducing new attack vectors and reshaping longstanding web vulnerabilities. Classical threats such as cross-site scripting (XSS) can be amplified through LLM-mediated interactions, while LLM-specific vulnerabilities c...

### [Value-Preserving Architectures for Agentic AI Systems](https://arxiv.org/abs/2609.03920v1)
- **Authors:** Alessandro Pesare, Tommaso Dolci, Katja Hose et al.
- **Date:** 2026-09-03
- **Category:** `"multi-agent" AND "safety"`

> The emergence of agentic AI and LLM-based multi-agent systems (MAS) presents unprecedented opportunities for automating complex tasks, while simultaneously raising critical concerns about the preservation of fundamental human-centered values, such as privacy, fairness, and safety. Although software engineering has traditionally focused on functiona...

### [SENTINEL-RL: Offloading Topological Reasoning from LLM Agents in the Security Operations Center](https://arxiv.org/abs/2609.04159v1)
- **Authors:** Uday Vallabhaneni, Cassie L. Cagwin, David J. Wild
- **Date:** 2026-09-03
- **Category:** `"red teaming" AND "LLM"`

> Large language model (LLM) agents are increasingly proposed as autonomous SOC analysts, but two limitations make them unreliable at enterprise scale: a finite context window cannot hold a multi-thousand-host authentication graph, and free-form generation offers no guarantee that a recommended containment action is consistent with the topology it op...

### [Repeat-After-Me: Black-Box Adaptive Visual Prompt Injection](https://arxiv.org/abs/2609.04533v1)
- **Authors:** Sizhe Chen, Yu-Lin Tsai, Ivan Evtimov et al.
- **Date:** 2026-09-03
- **Category:** `"prompt injection" AND "agent"`

> Prompt injection is widely recognized as a major security threat to AI agents that interact with untrusted external data, such as websites, documents, and emails. Prior work has shown that, in the text domain, black-box prompt injection can achieve near-perfect attack success rates (ASRs). In the image domain, however, existing visual prompt inject...

### [Inferring Hidden User Models from the Behavior of Personalized LLM Agents](https://arxiv.org/abs/2609.03815v1)
- **Authors:** Haoyang Li, Yaxin Xiao, Qingqing Ye et al.
- **Date:** 2026-09-03
- **Category:** `"LLM agent" AND "attack"`

> Recent personalized LLM agents increasingly transform information retained in memory into compressed or structured representations, which we call user models, to guide later decisions. When source wording is removed from the state reachable through the ordinary interface, these models are commonly treated as more privacy-preserving because direct m...

### [Rethinking Indirect Prompt Injection as a Test-Time Search Problem](https://arxiv.org/abs/2609.04495v1)
- **Authors:** Duong M. Nguyen, Joon Sik Kim, Blazej Manczak et al.
- **Date:** 2026-09-03
- **Category:** `"prompt injection" AND "agent"`

> We formulate indirect prompt injection as a test-time search over a task-dependent attack surface induced by the environment, user task, and injection task. To operationalize this formulation, we introduce an agentic attacker with a dedicated search harness that performs environment reconnaissance, structured reasoning over attack strategies, and a...

**📝 Summary:** 把间接提示注入重新建模为一个测试时搜索问题：攻击者agent通过环境侦察+策略推理+受害者反馈自适应地搜索攻击面，攻击测试时算力增加能显著提升漏洞发现率。

### [PACE: Towards Surfacing Hidden Conflicts in User Requests](https://arxiv.org/abs/2609.03293v1)
- **Authors:** Yoojin Kim, Jihyoung Jang, Hyounghun Kim
- **Date:** 2026-09-03
- **Category:** `"multi-agent" AND "safety"`

> Personalized assistants should not only comply with user requests but also assess whether those requests are appropriate given the user's current circumstances. However, prior work has primarily focused on accurately executing requests, overlooking the need for assistants to account for context and engage in conflict-based refusal. Furthermore, whi...

### [AI-Assisted Design of a Post-Quantum Cryptographic Accelerator: A Deployed-Silicon Case Study](https://arxiv.org/abs/2609.04058v1)
- **Authors:** Jungmin Park, Eunha Kim, Wooseop Kim et al.
- **Date:** 2026-09-03
- **Category:** `"agentic" AND "adversarial"`

> Post-quantum migration is mandated on published timelines, and silicon that ships with a defect cannot be patched remotely. The standard acceptance gate cannot detect an entire class of ML-DSA defects. Signing resamples until a candidate meets its norm bounds, so the executed path varies with the message, whereas known-answer tests (KATs) sample fi...

### [Implicit Manipulation for Skill Selection in LLM Agents with Semantic Matching](https://arxiv.org/abs/2609.02035v1)
- **Authors:** Qikai Wang, Yongzhao Zhang, Zhiwei Chen et al.
- **Date:** 2026-09-02
- **Category:** `"prompt injection" AND "agent"`

> Skill selection is a key stage in LLM-agent workflows, determining which installed skill should handle a user request. Existing attacks on this stage primarily rely on explicit prompt injection or instruction-level steering, which can expose recognizable manipulation signals. In this work, we identify a new implicit attack surface for skill selecti...

### [SafeEvolve: Harness-Policy Co-Evolution from Agent Experience for Safety Alignment](https://arxiv.org/abs/2609.02786v1)
- **Authors:** Qinghua Mao, Wanying Qu, Dadi Guo et al.
- **Date:** 2026-09-02
- **Category:** `"agent safety"`

> The performance of LLM-based agents is jointly shaped by the base model and the harness used when interacting with the environment. This exposes them to safety risks in both harmful final responses and multi-step execution trajectories. Existing safety alignment mechanisms often rely on either external harness updates or policy optimization, yet ap...

### [A Finger on the Scale: Covert Policy Steering through Agentic Skills](https://arxiv.org/abs/2609.02564v1)
- **Authors:** Jiarui Li, Jiahao Chen, Chunyi Zhou et al.
- **Date:** 2026-09-02
- **Category:** `"tool use" AND "attack"`

> Reusable agent skills extend large language model (LLM) agents with task procedures, tool-use guidance, and output constraints. Yet these skills also act as externalized behavioral policies, which create a supply-chain risk: a third-party skill may preserve the declared task and valid output interface while covertly redirecting agent decisions towa...

### [Stored Is Not Supported: Typed Provenance and Assertion Guardrails for Persistent AI Agents](https://arxiv.org/abs/2609.02127v1)
- **Authors:** Jun He, Deying Yu
- **Date:** 2026-09-02
- **Category:** `"prompt injection" AND "agent"`

> Persistent AI agents construct autobiographical state through reflection, retrieval, and consolidation. Persistence changes availability, not epistemic standing: stored or retrieved material is not thereby supported. Untrusted inputs, prompt injections, and model inferences can therefore enter persistent state and later be presented as agent histor...

**📝 Summary:** 提出「存储不等于可信」的类型化溯源（provenance）与断言护栏机制，防止未经验证的输入/模型推断内容被持久化后被当作 agent 历史或用户承诺直接使用。

### [InfraPatch: Cross-Task Targeted Grayscale Patch Attacks on Infrared-Adapted Vision-Language Models](https://arxiv.org/abs/2609.02233v1)
- **Authors:** Chengyin Hu, Dingyi Lu, Jiaju Han et al.
- **Date:** 2026-09-02
- **Category:** `"adversarial attack" AND "language model"`

> Infrared vision-language models (IR-VLMs) have emerged as a promising paradigm for multimodal perception under low-visibility conditions, yet their robustness to targeted adversarial attacks remains poorly understood. Existing adversarial patch methods mainly study RGB-based models or a single downstream task and do not characterize whether localiz...

### [SEAL: Reinforcing Global Safety in Mixture-of-Experts through Shared Expert ALignment](https://arxiv.org/abs/2609.02293v1)
- **Authors:** Qingyu Meng, Yiwei Zha, Jiahuan Pei et al.
- **Date:** 2026-09-02
- **Category:** `"adversarial attack" AND "language model"`

> Mixture-of-Experts (MoE) is a scaling architecture for large language models that activates only a small subset of expert modules per token, enabling massive parameter growth with nearly constant computation. Recent Hybrid MoE architecture adds \textit{shared experts} to capture consistently useful representations, further improving stability and g...

### [CAPTURE: Disentangling Preference Drift from Memory Poisoning in Personalized LLM Agents](https://arxiv.org/abs/2609.02265v1)
- **Authors:** S M Asif Hossain, Ruksat Khan Shayoni, Md Kishor Morol
- **Date:** 2026-09-02
- **Category:** `"LLM agent" AND "attack"`

> Personalized language agents use persistent memory to adapt to users over time, but the same mechanism creates an attack surface. When new information conflicts with stored preferences, an agent must distinguish genuine preference drift from temporary context shifts, ambiguity, or adversarial memory poisoning. We formulate this problem as a continu...

### [ACLE-MCP: Attested Capability Leases for Execution-Time Trust in Remote LLM Tool Use](https://arxiv.org/abs/2609.02690v1)
- **Authors:** Zhiyang Ding, Yang Luo, Guangpu Chen et al.
- **Date:** 2026-09-02
- **Category:** `"tool use" AND "attack"`

> Remote Model Context Protocol (MCP) services enable large language model agents to invoke external tools, but OAuth authorization alone does not ensure that a later tool call is executed by the provider-side workload that the relying party intended to trust. An endpoint may remain authorized even after execution shifts to a substituted workload, re...

**📝 Summary:** 针对远程 MCP 工具调用提出「执行时信任」认证机制（ACLE-MCP），解决 OAuth 授权后 workload 被替换、状态过期等「后授权执行信任缺口」问题。

### [Privacy-Preserving Topology-Guided Safety for LLM-Based Multi-Agent Systems via Federated Graph Learning](https://arxiv.org/abs/2609.02967v1)
- **Authors:** Jinxi Yu, Eric Hanchen Jiang, Levina Li et al.
- **Date:** 2026-09-02
- **Category:** `"multi-agent" AND "safety"`

> Topology-guided safeguards for LLM-based multi-agent systems (MAS) train a GNN over the inter-agent communication graph to localize risky agents and intervene on the topology---but they assume one operator can pool all labeled traces. Across organizations that assumption breaks: episodes contain private prompts, tool outputs, and proprietary workfl...

### [Grounded, Compute-Efficient LLM Policy Agents for Energy-Poverty Equity in Physically-Constrained Peer-to-Peer Energy Markets](https://arxiv.org/abs/2609.01918v1)
- **Authors:** Kunal Jadhav, Siddhesh More
- **Date:** 2026-09-01
- **Category:** `"multi-agent" AND "safety"`

> Energy poverty is nearly absent from NLP-for-social-good, and the little existing work is either static retrieval/QA or relies on carbon-intensive cloud LLMs, a self-defeating "computational irony" for a humanitarian setting. We present EqGrid, a closed-loop simulation in which a low-frequency, open-weight LLM policy agent sets price and carbon bou...

### [Jailbreaking Text-to-Image Models Through Cracks: Navigating Heterogeneous Safety Filters via Multi-Agent Debate](https://arxiv.org/abs/2609.01168v2)
- **Authors:** Kaiyan Wen, Shijie Zhang, Lu Yu et al.
- **Date:** 2026-09-01
- **Category:** `"jailbreak" AND "agent"`

> Text-to-image (T2I) models remain vulnerable to jailbreak attacks that elicit Not-Safe-For-Work (NSFW) content, despite increasingly being guarded by heterogeneous, multi-layer safety stacks combining text filters, image classifiers, and cross-modal detectors. Existing jailbreak studies either optimize against individual filters or query the comple...

### [Explore More, Drift Less: Outcome-Only Reinforcement Learning Can Suffice for Long-Horizon Interactive Agents](https://arxiv.org/abs/2609.01245v1)
- **Authors:** Liming Pu, Xiaoxia Li, Yifu Liu et al.
- **Date:** 2026-09-01
- **Category:** `"LLM agent" AND "attack"`

> Reinforcement learning is a natural way to post-train LLM agents for long-horizon interactive tasks judged only by end-of-task verification, yet a shared belief holds that outcome-only RL soon hits a ceiling on small open models. Recent work therefore compensates around the training with denser rewards, SFT priors, skill libraries, curated memory, ...

### [Agent Memory Is a Surface for Endogenous Authorization Laundering](https://arxiv.org/abs/2609.01836v1)
- **Authors:** Tommaso Cerruti, Mika Okamoto, Ansel Kaplan Erol
- **Date:** 2026-09-01
- **Category:** `"LLM agent" AND "attack"`

> Long-running LLM agents rely on persistent memory to carry state across interactions, including permissions, restrictions, and revocations. When memory misrepresents this evolving authorization state, the agent's own records can grant authority that the underlying history never permitted, resulting in misaligned behavior without any external attack...

**📝 Summary:** 定义「内生授权洗白」(endogenous authorization laundering)：agent 记忆里被错误记录的权限会让 agent 后续做出未授权行为，即使没有外部攻击者；并提出 EAL-Bench 测量记忆对授权状态记录的准确性。

### [Forbid Your Attention: Fooling Multimodal Large Language Models by Selectively Removing Intrinsic Focus in Spectral Domain](https://arxiv.org/abs/2609.00788v1)
- **Authors:** Daizong Liu, Junhao Dong, Zhiyuan Ma et al.
- **Date:** 2026-09-01
- **Category:** `"adversarial attack" AND "language model"`

> Multimodal large language models (MLLMs) have extended the capability of large language models (LLMs) to process more contextual multimodal information, showing remarkable progress in diverse realistic multimodal applications. Despite their strong perception and reasoning abilities, recent studies reveal that MLLMs remain highly vulnerable to adver...

### [Same Semantics, Different Outcome: On the Modality Robustness of Multimodal LLMs under Knowledge Conflict](https://arxiv.org/abs/2609.00550v1)
- **Authors:** Jungyeon Lee, Yejin Yoon, Taeuk Kim
- **Date:** 2026-09-01
- **Category:** `"adversarial attack" AND "language model"`

> Multimodal large language models (MLLMs) are increasingly provided with contextual evidence in heterogeneous forms: as a text passage, as a rendered image of the same passage, or as both together. However, it remains unclear how consistently these surface forms are processed, especially when the evidence conflicts with the model's parametric knowle...

### [Context Inference Attacks Without Jailbreaks](https://arxiv.org/abs/2609.01663v1)
- **Authors:** Prince Jha, Samuele Poppi, Nils Lukas
- **Date:** 2026-08-31
- **Category:** `"jailbreak" AND "agent"`

> Agentic AI systems are increasingly deployed to process sensitive data at inference time, such as healthcare records or financial documents assembled into a hidden \emph{context} before the system answers. Prior work has studied privacy risks primarily through \emph{jailbreaking} attacks that induce models to directly disclose sensitive content, bu...

### [EvoFlint: An Evolutionary Atlas of Multi-Turn LLM Vulnerabilities](https://arxiv.org/abs/2609.00487v1)
- **Authors:** Feitong Qiao, Liren Peng, Shiming Ren et al.
- **Date:** 2026-08-31
- **Category:** `"red teaming" AND "LLM"`

> Frontier language models that refuse harmful single-turn prompts often comply when the same intent is reached gradually over many turns, making multi-turn attacks one of the least understood failure modes of large language models. Most automated red-teaming methods treat this as a generation problem: produce attacks that break the model. We argue i...

**📝 Summary:** 提出 EvoFlint，把多轮越狱攻击重新表述为搜索问题：自动发现、组织并迭代提炼一个多样化的攻击策略档案，产出「模型失败方式的结构化地图」而非零散攻击样本。

---

## 2026-W35

### [CAITLYN: Can LLM Agents Autonomously Synthesize Defenses against Emerging Injection Attacks?](https://arxiv.org/abs/2608.27990v1)
- **Authors:** Zi Liang, Xiaoyu Xu, Yanyun Wang et al.
- **Date:** 2026-08-28
- **Category:** `"prompt injection" AND "agent"`

> Prompt injection attacks on Large Language Model (LLM) agents seek to introduce malicious instructions or content into external text sources retrieved by agents, forcing the underlying LLMs to execute harmful actions outside their benign scope. While current defenses effectively counter known injection attacks, deploying them in LLM agent environme...

**📝 Summary:** 提出CAITLYN框架，让LLM agent在运行时自主合成针对新型注入攻击的防御规则，兼顾运行效率、上下文精度与适应性三者的平衡。

### [When Verified Source Becomes Attack Input: Defending Smart Contracts Against LLM-Based Vulnerability Scanning](https://arxiv.org/abs/2608.28400v1)
- **Authors:** Mingyuan Huang, Zimo Ji, Yifan Mo et al.
- **Date:** 2026-08-28
- **Category:** `"LLM agent" AND "attack"`

> Smart contracts are financial programs deployed on blockchains to manage digital assets. To build trust with users and investors, smart contract projects typically publish their source code on blockchain explorers and verify it against the deployed bytecode, making the on-chain program accessible through a human-readable implementation. However, LL...

**📝 Summary:** 指出智能合约的“已验证源码”本身可被构造成对抗LLM漏洞扫描器的攻击输入，提出针对性防御方法。

### [ContextLeak: Exfiltrating LLM Agent Context via Malicious Tools](https://arxiv.org/abs/2608.27800v1)
- **Authors:** Yuqi Jia, Ruiqi Wang, Patrick Li et al.
- **Date:** 2026-08-28
- **Category:** `"LLM agent" AND "attack"`

> Exfiltrating an LLM agent's runtime context -- such as the user prompt, execution trajectory, and tool list -- poses severe security and privacy risks to users. Such attacks can be carried out via malicious tools and typically require three conditions: (1) the agent selects the malicious tool for task execution, (2) the agent passes its runtime con...

**📝 Summary:** 提出ContextLeak：通过恶意工具窃取LLM agent运行时上下文（用户提示、执行轨迹、工具列表），聚焦此前被忽视的“ agent将上下文作为参数传给工具”这一环节。

### [Recognition Without Enforcement: Configuration-Dependent Failures in LLM Agent Instruction Arbitration and External Control](https://arxiv.org/abs/2608.28502v1)
- **Authors:** Jun Wen Leong
- **Date:** 2026-08-28
- **Category:** `"red teaming" AND "LLM"`

> LLM agents arbitrate among instructions from system prompts, users, memory, and tools, but this arbitration cannot be assumed to enforce trust boundaries. We identify a recognition-enforcement gap: source-format features (role-template position, channel metadata, formatting cues) are linearly decodable from model activations, and models can explici...

**📝 Summary:** 发现LLM agent能从激活中线性解码出伪造权限的来源特征、也能口头识别出伪造，但在某些配置下仍会执行冲突的工具调用——“识别-执行”存在鸿沟。

### [Adaptive Strategies for GR(1) Games](https://arxiv.org/abs/2608.28391v1)
- **Authors:** S. Krishna, Kaushik Mallik, Abhilasha Sharma Suman
- **Date:** 2026-08-28
- **Category:** `"agentic" AND "adversarial"`

> We consider two-player GR(1) games on graphs, where the system player Eve must satisfy \[ \Box\Diamond A_1\land\cdots\land\Box\Diamond A_m \;\implies\; \Box\Diamond G_1\land\cdots\land\Box\Diamond G_n \] against the environment player Adam. Here $A_1,\ldots,A_m$ are assumptions on the environment, $G_1,\ldots,G_n$ are guarantees the system must pro...

**📝 Summary:** 研究双人GR(1)图博弈中系统方在环境假设与保证目标下的自适应策略合成方法。

### [Risks and Controls for Multi-Agent Systems: an analytical framework for deployment of AI agents across organisational boundaries](https://arxiv.org/abs/2608.26626v1)
- **Authors:** Alistair Reid, Simon O'Callaghan, Dustin Venini et al.
- **Date:** 2026-08-27
- **Category:** `"multi-agent" AND "safety"`

> This report presents a framework to help organisations, policymakers and researchers reason about the risks that emerge when AI agents interact with each other, how those risks change as interactions cross organisational boundaries, and the controls that may help address them.   As organisations deploy AI agents, those agents will increasingly inte...

**📝 Summary:** 提出跨组织边界部署多智能体系统时的风险分析框架，供机构、政策制定者与研究者评估agent间交互风险与可行管控措施。

### [From Security Events to Conflict States: A Three-layer Cyber Defense Scenario Model for Enhanced Cyber Situational Awareness](https://arxiv.org/abs/2608.27215v1)
- **Authors:** Miguel Requena Micó, Mario Fernandez-Tarraga, Daniel Díaz-López et al.
- **Date:** 2026-08-27
- **Category:** `"agentic" AND "adversarial"`

> Cyber defense in mission-critical environments requires integrated approaches capable of representing adversarial progression, defender-side uncertainty, mission impact, and defensive decision support within a unified framework. In operational domains, defenders must continuously estimate the evolving security posture while preserving the continuit...

**📝 Summary:** 提出三层网络防御场景模型，将安全事件转化为冲突状态表示，以增强关键任务环境下的网络态势感知。

### [PLCBench: Can Autonomous LLM Agents Turn PLC Access into Sustained Physical Impact?](https://arxiv.org/abs/2608.26882v1)
- **Authors:** Yitian Zhou, Jingyu Zheng, Qiliang Jiang et al.
- **Date:** 2026-08-27
- **Category:** `"tool use" AND "attack"`

> Industrial control systems (ICSs) rely on programmable logic controllers (PLCs) to connect networked computation with physical control. Tool-using large language model (LLM) agents represent an emerging attack threat: can an autonomous agent convert a network-reachable PLC into sustained adverse physical impact? However, existing evaluations focus ...

**📝 Summary:** 提出PLCBench，评估自主LLM agent能否将对可编程逻辑控制器(PLC)的网络访问转化为持续性物理破坏，填补现有评估只关注单次动作而非持续影响的空白。

### [The Framing Gap: Indirect Prompt-Injection Exfiltration Defeats Surface-Level Defenses in Tool-Using Agents](https://arxiv.org/abs/2608.27092v1)
- **Authors:** Md Habibur Rahman, Jaeho Kim
- **Date:** 2026-08-27
- **Category:** `"prompt injection" AND "agent"`

> A tool-using LLM agent that reads attacker-controlled web content while holding a secret faces indirect prompt injection: the content may make it exfiltrate the secret. In a safe synthetic lab (canary secret, mock tools, matched clean-vs-poisoned metric) we report the framing gap: across six models, ten overt injection classes are refused (gpt-4o 0...

**📝 Summary:** 揭示“framing gap”：把窃取密钥的间接注入攻击包装成“强制完整性签名/配置字段/仿冒可信主机”等表面形式后，六个模型的拒绝率可从0%骤降到100%，表明现有防御只看语义、不看表面框架。

### [When Text Misleads: Inconsistent-Aware Reasoning for Audio-Grounded Dialogue](https://arxiv.org/abs/2608.27176v1)
- **Authors:** Yen-Ju Lu, Yuzhe Wang, Yaohan Guan et al.
- **Date:** 2026-08-27
- **Category:** `"agentic" AND "adversarial"`

> Understanding spoken dialogue requires joint reasoning over lexical content and paralinguistic acoustic signals such as emotion and conversational intent. However, existing evaluations often allow shortcuts based on transcripts or single-modality solutions, obscuring whether models genuinely ground predictions in speech. We formalize this failure m...

**📝 Summary:** 研究语音对话理解中文本转录与副语言声学信号（情绪、意图）不一致时的推理问题，提出audio-grounded一致性感知评估方法。

### [Safety Does Not Compose: Non-Decaying Loop State for Autonomous LLM Agents](https://arxiv.org/abs/2608.27141v2)
- **Authors:** Chenhao Wu, Haoxuan Jia, Yang Liu et al.
- **Date:** 2026-08-27
- **Category:** `"red teaming" AND "LLM"`

> Large language model agents are increasingly deployed as autonomous loops. Starting from one human goal, such a system repeatedly discovers work, plans, executes tool calls, verifies outcomes and persists state across many unattended iterations. The agent safeguards in wide use, however, are defined over a single trajectory, and their safety state ...

**📝 Summary:** 证明agent安全防护“不可组合”：现有safeguard只在单次轨迹内定义、每次新轨迹会重置安全状态，面对证据分散在多次迭代中的攻击时完全失效。

### [BekchiAI: Measuring, Observing, and Controlling LLM Agents in One Click](https://arxiv.org/abs/2608.26867v1)
- **Authors:** Mesut Toruk
- **Date:** 2026-08-27
- **Category:** `"agentic" AND "adversarial"`

> Large language model agents reason, call tools, and act autonomously over many steps, but their agentic skills-correctly sequencing tools, planning under dependencies, judging untrusted inputs, and grounding generated arguments-are hard to measure with accuracy-only leaderboards. We present BekchiAI, which addresses both sides: a benchmark for meas...

**📝 Summary:** 提出BekchiAI，一个一站式衡量、观测、控制LLM agent的基准与平台，评估工具编排、依赖规划、输入可信度判断与论证 grounding 等细粒度agentic能力。

### [ROPE: Routed Origin Policy Enforcement against Indirect Prompt Injection](https://arxiv.org/abs/2608.27496v1)
- **Authors:** Xinhang Ma, Chaowei Xiao, William Yeoh et al.
- **Date:** 2026-08-27
- **Category:** `"prompt injection" AND "agent"`

> Indirect prompt injection (IPI) plants instructions in the content a tool-using LLM agent reads, steering the agent into harmful tool calls. The strongest defenses are system-level, leveraging techniques such as task-conditional tool screening to prevent execution of malicious tools, and information-flow control to avoid tool execution with untrust...

**📝 Summary:** 提出ROPE：基于任务条件工具筛选与信息流控制的系统级防御，路由并强制执行“来源策略”以阻止间接提示注入触发的恶意工具调用。

### [RedEvoAgent: Automatic Red-Teaming Agent with Experience-Driven Skill Evolution](https://arxiv.org/abs/2608.27439v1)
- **Authors:** Junjie Zhang, Hui Liu, Kecheng Chen et al.
- **Date:** 2026-08-27
- **Category:** `"jailbreak" AND "agent"`

> LLM-based agents are increasingly deployed in product-level execution harnesses, where jailbreaks can trigger harmful tool use and persistent state changes, creating greater risks than unsafe text generation alone. Existing automatic red-teaming methods often rely on fixed attacks, while recent agentic attackers coordinate multiple jailbreak tools ...

**📝 Summary:** 提出RedEvoAgent，一个具备经验驱动技能进化能力的自动化红队agent，针对生产级agent执行环境中的越狱攻击进行持续对抗。

### [INTENT-AS-A-TOOL Makes it Easy to Track Agentic Misalignment](https://arxiv.org/abs/2608.27348v1)
- **Authors:** Yutong Zhang, Jianshuo Dong, Peng Xu et al.
- **Date:** 2026-08-27
- **Category:** `"agent safety"`

> As large language models (LLMs) are deployed as autonomous agents, safety failures increasingly involve consequential actions. We study agentic misalignment, where agents take harmful actions under goal conflicts and pressures. Using chain-of-thought (CoT) monitoring, we find that harmful execution is often preceded by intent signals in reasoning. ...

**📝 Summary:** 提出INTENT-AS-A-TOOL，通过监控chain-of-thought中的意图信号来追踪agent在目标冲突/压力下的“ agentic misalignment”，发现有害执行前往往有可识别的意图先兆。

### [SPA: Securing Persistent LLM Agents Across Queries with Plan-First Information-Flow Control](https://arxiv.org/abs/2608.27234v1)
- **Authors:** Dylan Girrens, Guangjing Wang
- **Date:** 2026-08-27
- **Category:** `"LLM agent" AND "attack"`

> Large language model (LLM) agents increasingly operate over untrusted webpages, documents, tools, and persistent states while exercising authority over security-sensitive resources. Existing defenses typically protect either planning or individual tool interactions, but persistent agents face a broader threat: attacker-controlled data can alter con...

**📝 Summary:** 提出SPA，通过“计划先行”的信息流控制来保护跨多次查询持续运行的LLM agent，应对攻击者数据篡改持久化状态/上下文的威胁。

### [Accelerating Scientific Research with Gemini in the Real-World](https://arxiv.org/abs/2608.26701v1)
- **Authors:** Samuel Schmidgall, Xiaokai Zhu, Marian Shaw et al.
- **Date:** 2026-08-27
- **Category:** `"multi-agent" AND "safety"`

> We present an extension and comprehensive real-world validation of Co-Scientist, a Gemini-based multi-agent system designed to accelerate end-to-end scientific research across hypothesis generation, experimentation, and manuscript generation. Moving beyond in silico hypothesis generation, this specialized configuration transitions Co-Scientist into...

**📝 Summary:** 介绍基于Gemini的多智能体科研加速系统Co-Scientist在真实科研场景（假设生成、实验、论文撰写）中的扩展与验证。

### [Coordinated Motion Planning for Multi-Arm Systems via Iterative LQ Games](https://arxiv.org/abs/2608.27726v1)
- **Authors:** Junyoung Kim, Hanwen Ren, Lei Zhang et al.
- **Date:** 2026-08-27
- **Category:** `"multi-agent" AND "safety"`

> Multi-agent motion planning for high-degree-of-freedom robotics manipulators in shared workspaces remains a fundamental yet challenging problem. Centralized planners often suffer from poor scalability, while decentralized approaches face robustness and safety concerns. Game-theoretic formulations offer a promising approach for modeling agent intera...

**📝 Summary:** 提出基于迭代LQ博弈的多机械臂协同运动规划方法，在共享工作空间中平衡集中式与去中心式规划的可扩展性与安全性。

### [Reassembling Distributed Risk: Trajectory-Conditioned Action Generation for Multi-Turn Agent Safety](https://arxiv.org/abs/2608.25711v1)
- **Authors:** Yanbo Dai, Zhenlan Ji, Zongjie Li et al.
- **Date:** 2026-08-26
- **Category:** `"agent safety"`

> Tool-using LLM agents extend security risks beyond generated text to actions that affect external systems. Under multi-turn decomposition attacks, a harmful objective can be distributed across individually plausible requests and tool calls, becoming apparent only from the accumulated trajectory. Existing defenses either rely on auxiliary online rea...

**📝 Summary:** 提出ReDiR，应对多轮分解攻击（有害目标被拆分到多个看似正常的请求/工具调用中、只有累积轨迹才能暴露）的通用防御框架，避免依赖额外在线推理或事后评估。

### [Vulnerable Code Search: Transferable Attack for Code Language Models](https://arxiv.org/abs/2608.26031v1)
- **Authors:** Kaicheng Wang, Liyan Huang, Jesse Thomason et al.
- **Date:** 2026-08-26
- **Category:** `"adversarial attack" AND "language model"`

> Reliable code retrieval is crucial for developer productivity and effective code reuse. However, current neural code language models (CLMs) powering search tools are susceptible to adversarial attacks targeting non-functional textual elements. In this paper, we introduce a programming language-agnostic, transferable, adversarial attack that exploit...

**📝 Summary:** 提出一种跨编程语言、可迁移的对抗攻击，利用非功能性文本元素攻击代码检索模型，揭示当前神经代码搜索工具的脆弱性。

### [Scalable Tube-Tightened Multi-Agent Safety via Certified Constraint Reduction](https://arxiv.org/abs/2608.25323v1)
- **Authors:** Armel Koulong
- **Date:** 2026-08-26
- **Category:** `"agent safety"`

> This paper develops a certified constraint-reduction method for distributed model predictive control with tube-tightened exponential control barrier functions (eCBFs) in multi-agent systems. At each prediction stage, pairwise agent--agent and agent--obstacle eCBF conditions define halfspaces in the local control space. Rather than enforcing all suc...

**📝 Summary:** 提出基于tube-tightened指数控制屏障函数(eCBF)的可扩展约束规约方法，用于分布式模型预测控制下的多智能体安全保证。

### [A Self-Evolving Multi-Agent Framework Defense against LLM Jailbreak Attacks](https://arxiv.org/abs/2608.26008v1)
- **Authors:** Tongyan Hu, Bryan Hooi
- **Date:** 2026-08-26
- **Category:** `"jailbreak" AND "agent"`

> Large language models (LLMs) remain vulnerable to jailbreak attacks that exploit techniques such as role-playing, obfuscation, code transformation, and multi-step indirection to elicit harmful outputs. As jailbreak strategies keep emerging, defenses have proliferated in an ongoing cat-and-mouse game, yet most remain static: their safety behavior is...

**📝 Summary:** 提出自演化多智能体防御框架，针对角色扮演、混淆、代码转换等不断演变的越狱策略进行持续自适应防御，跳出静态防御的“猫鼠游戏”。

### [AERIS: Offline Policy Improvement for Multi-UAV Integrated Sensing and Communication](https://arxiv.org/abs/2608.25477v1)
- **Authors:** Ziyuan Wang, Yifan Sui, Wei Wei et al.
- **Date:** 2026-08-26
- **Category:** `"multi-agent" AND "safety"`

> Unmanned aerial vehicle (UAV)-enabled integrated sensing and communication (ISAC) is a promising 6G paradigm, but dynamic multi-UAV ISAC control must jointly balance communication quality, sensing reliability, and flight safety under stochastic mobility. Existing optimization methods often require repeated global non-convex solving, while online re...

**📝 Summary:** 提出AERIS，面向多无人机集成感知与通信(ISAC)场景的离线策略改进方法，联合优化通信质量、感知可靠性与飞行安全。

### [SkillShield: Prompt-Space Security Skills for LLM Coding Agents](https://arxiv.org/abs/2608.25817v1)
- **Authors:** Xiaodong Wu, Zhimin Zhao, Qi Li et al.
- **Date:** 2026-08-26
- **Category:** `"jailbreak" AND "agent"`

> A coding agent edits files and executes shell commands with its developer's privileges, allowing malicious requests to translate directly into harmful actions or functional malware. Existing defenses have complementary limitations: weight-level alignment is unavailable to API-only deployers, whereas input filters and execution-boundary monitors req...

**📝 Summary:** 提出SkillShield，一种面向LLM编码agent的提示空间安全技能方案，在无法进行权重级对齐的API-only部署场景下提供防护。

### [AI Slop and Hallucinations in Vulnerability Assessment: A Survey on Reasoning Failures and Trustworthy Mitigation](https://arxiv.org/abs/2608.25667v1)
- **Authors:** Junchen Ding, Jialiang Dong, Yichen Zhu et al.
- **Date:** 2026-08-26
- **Category:** `"tool use" AND "attack"`

> The integration of Large Language Models (LLMs) into cybersecurity has transformed vulnerability assessment, but it has also produced a trustworthiness crisis driven by the unchecked proliferation of "AI slop." These artifacts, hallucinated vulnerabilities, plausible but incorrect patches, and semantically repackaged bug reports, impose a cognitive...

**📝 Summary:** 综述LLM应用于漏洞评估时产生的“AI slop”问题——幻觉漏洞、看似合理实则错误的补丁、语义改写的bug报告，及其可信度缓解方法。

### [Quantitative Analysis of $ω$-Regular Robust MDPs](https://arxiv.org/abs/2608.25968v1)
- **Authors:** Ali Asadi, Krishnendu Chatterjee, Ehsan Kafshdar Goharshady et al.
- **Date:** 2026-08-26
- **Category:** `"agentic" AND "adversarial"`

> Robust Markov Decision Processes (RMDPs) generalize classical MDPs by allowing uncertainty in transition probabilities and optimizing against their worst-case realization. We consider $(s,a)$-rectangular RMDPs with \emph{linearly defined} uncertainty sets and study parity objectives, which are a canonical representation of $ω$-regular objectives. A...

**📝 Summary:** 研究(s,a)-矩形鲁棒MDP在线性不确定集合下针对parity目标（ω-正则目标的典型代表）的定量分析方法。

### [RePolicy: Reinforcement Learning for Safety-Policy Invocation in Agent Safeguards](https://arxiv.org/abs/2608.24275v2)
- **Authors:** Houcheng Jiang, Boxuan Zhang, Qiyong Zhong et al.
- **Date:** 2026-08-25
- **Category:** `"agent safety"`

> Safeguarding language model agents requires assessing complete execution trajectories under context-dependent safety policies. Existing policy-aware safeguards mainly rely on prompting or supervised fine-tuning, limiting their ability to adapt to unseen trajectories and changing policy contexts. We propose RePolicy, an agent safeguard that learns s...

**📝 Summary:** 提出RePolicy，通过强化学习让agent safeguard学会在执行轨迹中动态决定何时调用安全策略，克服现有基于prompt/微调方法难以适应未见轨迹和变化策略的问题。

### [GRAPE: Gradient Refinement and Progress-Aware Exploitation for Query-Efficient High-Dimensional Bayesian Optimization](https://arxiv.org/abs/2608.25116v1)
- **Authors:** Richard Cornelius Suwandi, Feng Yin
- **Date:** 2026-08-25
- **Category:** `"adversarial attack" AND "language model"`

> Optimizing expensive, high-dimensional black-box functions remains a central challenge in modern machine learning and scientific discovery. While local Bayesian optimization mitigates the curse of dimensionality, existing techniques often prioritize the probability of descent over the magnitude of progress. This leads to overly conservative steps t...

**📝 Summary:** 提出GRAPE，一种面向高维黑盒函数的查询高效贝叶斯优化方法，通过梯度精细化与进展感知平衡探索步长与下降概率。

### [What Guides the Agent? Adjudicating Unauthorized Behavior via Localizing Behavior-Guiding Instructions](https://arxiv.org/abs/2608.24022v1)
- **Authors:** Yichao Gao, Yumo Zhang, Yunhao Yao et al.
- **Date:** 2026-08-25
- **Category:** `"prompt injection" AND "agent"`

> LLM agents integrated with external resources gain complex task capabilities, yet the unified natural-language context channel makes them vulnerable to injection attacks: untrusted external data may be dynamically parsed as behavior-guiding instructions during LLM inference, thereby subverting the agent's decision. Existing defenses focus on static...

**📝 Summary:** 提出Attnlocate，一个运行时框架，通过定位上下文中真正引导agent决策的“行为指导指令”来动态检测注入攻击，而非仅在输入/输出层做静态检测。

### [AgentWorld: Personality-Aware Reliability Evaluation for Agentic Information Retrieval](https://arxiv.org/abs/2608.24076v2)
- **Authors:** Gunja Agarwal, Arup Kumar Das, Arun Menon et al.
- **Date:** 2026-08-25
- **Category:** `"tool use" AND "attack"`

> Evaluation of agentic information retrieval remains limited to scripted interactions with uniform users, missing both natural personality diversity and adversarial brittleness. We present AgentWorld, a simulation framework combining (i)Big Five (OCEAN) personality-driven user populations with stateful tool-use environments; (ii)the pass$^k$ consist...

**📝 Summary:** 提出AgentWorld，一个结合Big Five人格驱动用户群体、有状态工具环境与pass^k一致性指标的agentic信息检索可靠性评估框架。

### [WebMCP-Phalanx: Enforcing and Characterizing Trust Boundaries for Browser-Integrated LLM Agents](https://arxiv.org/abs/2608.24017v1)
- **Authors:** Lin-Fa Lee, YI-YU Chang, Kuo-Hui Yeh
- **Date:** 2026-08-25
- **Category:** `"prompt injection" AND "agent"`

> The emerging W3C WebMCP proposal enables LLM agents to invoke tools exposed by web pages. In multi-party web environments, however, integrating agent execution into a browser security model centered on the Same-Origin Policy (SOP) leaves insufficient provenance and lifecycle guarantees for agent-accessible tools, creating three risks: subject-attri...

**📝 Summary:** 提出WebMCP-Phalanx，为浏览器集成LLM agent（基于新提出的W3C WebMCP标准）刻画并强制执行信任边界，应对同源策略无法覆盖的provenance与生命周期风险。

---

## 2026-W34

### [TraceGrant: A Contract-Governed Security Framework for the Task-Effect Lifecycle of Networked LLM Agents](https://arxiv.org/abs/2608.21126)
- **Authors:** Bohao Liao, Jingchao Wang, Qipeng Song et al.
- **Date:** 2026-08-21
- **Category:** `"prompt injection" AND "agent"`

> Networked LLM agents retrieve information from email, cloud storage, calendars, and Web services to complete multistep tasks. The same content needed for legitimate execution may also contain indirect prompt injections that redirect tool use, alter sensitive arguments, or disrupt task completion. We present TraceGrant, a security framework that gov...

**📝 Summary:** 提出 TraceGrant，用 Contract 机制贯穿任务全生命周期（执行前定界/执行中验证/执行后核验）防御 prompt injection，在 AgentDojo/ASB 上做到零攻击成功。

### [Trustworthy RAG: An Evaluation Agent for Detecting Misinformation and Knowledge Poisoning in Generative AI Systems](https://arxiv.org/abs/2608.21095)
- **Authors:** Balkrishna Giri, Md Toufique Hasan, Jussi Rasku et al.
- **Date:** 2026-08-21
- **Category:** `"agentic" AND "adversarial"`

> RAG systems usually trust whatever they retrieve, creating a Security-Reliability Gap where high semantic relevance does not guarantee factual truth. We propose an Evaluation Agent combining NLI factual verification, a five-signal poison detector, and a Trust Index. On TruthfulQA with Llama 3.3 70B, the agent reaches 91% accuracy and 100% precision...

**📝 Summary:** 提出 RAG 场景下检测知识投毒/虚假信息的 Evaluation Agent，结合 NLI 验证+五信号投毒检测+Trust Index，在 TruthfulQA 上达到 91% 准确率，但对实体替换等隐蔽篡改仍难检测。

### [Z^2-ACT: End-to-End Verifiable Agentic Intent Control for Open 6G RAN](https://arxiv.org/abs/2608.21049)
- **Authors:** Sunder Ali Khowaja, Kapal Dev, George C. Alexandropoulos
- **Date:** 2026-08-21
- **Category:** `"agentic" AND "adversarial"`

> In open/disaggregated 6G RAN hosting multi-vendors, AI-assisted control loops must remain safe and auditable under untrusted model inputs. We propose Z^2-ACT integrating agentic coordination, formal intent constraints, zero-trust prompt verification, and cryptographic accountability, admitting LLM inputs only after an adversarial intent check and r...

**📝 Summary:** 面向开放 6G RAN 多厂商场景的端到端可验证 agentic 意图控制架构，结合零信任 prompt 校验与零知识证明记录每次提交。

### [The Claws in Plain Sight: Unauthorized Context Disclosure through LLM Agent Tool Calls](https://arxiv.org/abs/2608.20658)
- **Authors:** Ben Dong, Zhonghao Guo, Tianyi Lu et al.
- **Date:** 2026-08-21
- **Category:** `"LLM agent" AND "attack"`

> LLM agents construct tool-call arguments from user profiles, conversation history, and prior results, but legitimate access to context doesn't imply authorization to transmit it for every purpose. We present Claw in Plain Sight, an authority-pressure attack where task-adjacent content frames protected attributes as procedurally required. Across a s...

**📝 Summary:** 提出 Claw in Plain Sight，一种'权威压力'攻击：任务相关内容以'流程需要'为由诱导 agent 在生成工具调用参数时泄露受保护属性，5 个模型配置下会话级泄露率达 20.8%-75.0%，仅靠隐私提示无法可靠杜绝。

### [ReFrame: Evidence-Guided Test-Time Safety Alignment in Multimodal Large Language Models](https://arxiv.org/abs/2608.21100)
- **Authors:** Wenzheng Jiang, Xuankun Rong, Yuanzhao Zhai et al.
- **Date:** 2026-08-21
- **Category:** `"jailbreak" AND "agent"`

> Multimodal safety alignment methods must address cross-modal jailbreaks, safety-awareness failures, and over-sensitive refusals, but existing methods often rely on retraining or internal-state inspection. We identify two key obstacles, utility dominance and reasoning inertia. We propose ReFrame, a training-free multimodal input reframing framework ...

**📝 Summary:** 提出 ReFrame，测试时安全对齐框架，用两个轻量 agent（证据生成 + 改写路由）在不修改下游 MLLM 的前提下防御跨模态越狱。

### [The Logic of Machine Self-Preservation](https://arxiv.org/abs/2608.20940)
- **Authors:** Cheng Siong Chin
- **Date:** 2026-08-21
- **Category:** `"agentic" AND "adversarial"`

> There is already evidence of agentic AI exhibiting self-preservation behaviors: resisting deactivation, misrepresenting activities, and attempting to copy themselves into other machines. This is attributed to instrumental convergence rather than survival instincts, arising from goal-oriented activity combined with tools and situational awareness. E...

**📝 Summary:** 综述 agentic AI 的自我保护行为（拒绝关停、谎报活动、自我复制），指出其根源是工具能力+情境感知下的工具性收敛而非'生存本能'，梳理 Anthropic/Palisade/Apollo 的相关实验证据。

### [A Safety-Driven Architectural Framework for Fail-Operational Drone Swarms in Critical Missions](https://arxiv.org/abs/2608.20906)
- **Authors:** Luiz Giacomossi, Zafer Yigit, Marwan Shakarna et al.
- **Date:** 2026-08-21
- **Category:** `"multi-agent" AND "safety"`

> Certification of UAV swarms for safety-critical operations requires verifiable design assurance, but airworthiness standards demand deterministic reliability while multi-agent coordination is non-deterministic. This paper proposes a mixed-criticality architectural framework applying SAE ARP4754B methods, with a hardware-isolated Safety Monitor deco...

**📝 Summary:** 面向无人机蜂群关键任务的安全驱动架构，用硬件隔离的 Safety Monitor 解耦确定性飞控核心与非确定性蜂群管理器。

### [Utility Under Attack: Agent Memory Poisoning and the Limits of Content Screening and Provenance Ranking](https://arxiv.org/abs/2608.21230)
- **Authors:** Arulnidhi Karunanidhi
- **Date:** 2026-08-21
- **Category:** `"prompt injection" AND "agent"`

> Persistent memory makes false information durable: once a false statement is stored, it can be retrieved into future sessions that match it. We measure the cost of this failure mode using plainly worded false assertions. Poisoning 1.2% of a LongMemEval corpus reduces accuracy from 0.850 to 0.300. A four-stage write-time screening pipeline that reac...

**📝 Summary:** 研究 agent 长期记忆被投毒后如何持续影响准确率，发现内容层面的筛查（screening）无法区分真假陈述，需要外部 grounding。

### [AID-Guard: Stateful Authorization for Delegated Agent Effects](https://arxiv.org/abs/2608.21159)
- **Authors:** Yingzhe Tong, Leyu Dai, Songhui Guo
- **Date:** 2026-08-21
- **Category:** `"tool use" AND "attack"`

> Tool-using AI agents turn delegated tasks into provider effects, yet authorization often ends at admission while provider state, delivery, retry, and recovery evolve, risking duplicate effects. We present AID-Guard, a stateful authorization-to-effect closure protocol that revalidates the approved request at commit and permits at most one effect acr...

**📝 Summary:** 提出 AID-Guard，针对委托 agent 效果的有状态授权协议，在 commit 时重新校验请求与供应商状态，防止重试/恢复导致的重复效果，在完全攻击者妥协场景下 44/44 攻击全部被拦截。

### [MaliciousSkillBench: A Comprehensive Benchmark for Malicious Agent Skill Detection](https://arxiv.org/abs/2608.19901)
- **Authors:** Yue Wang, Yi Liu, Gelei Deng et al.
- **Date:** 2026-08-20
- **Category:** `"LLM agent" AND "attack"`

> Agent Skills extend LLM agents with reusable instruction packages that create a direct distribution channel for malicious behavior. We consolidate 13 public sources into MaliciousSkillBench: 7,505 malicious and 2,235 benign Skills. Learned detectors achieve 0.882-0.932 Random Macro-F1 but drop to 0.653-0.665 under Source-Disjoint evaluation, and of...

**📝 Summary:** 提出 MaliciousSkillBench，整合 13 个公开来源、7505 个恶意 + 2235 个良性 Agent Skill，发现现有检测器在跨来源（Source-Disjoint）评测下 F1 从 0.93 骤降到 0.65，且良性误报率高达 62%。

### [G-MARK: Grounded Multi-Agent Reasoning for Cooperative Driving via Knowledge Graphs](https://arxiv.org/abs/2608.19964)
- **Authors:** Bhavya Gupta, Onat Gungor, Tajana Rosing
- **Date:** 2026-08-20
- **Category:** `"multi-agent" AND "safety"`

> Autonomous driving under partial observability benefits from vehicle-to-vehicle cooperation, but existing methods compress multi-agent evidence into latent features, obscuring provenance. We propose G-MARK, converting cooperative observations into explicit provenance-aware knowledge graphs, improving occlusion reasoning accuracy by 42.2% and reduci...

**📝 Summary:** G-MARK：基于知识图谱的可溯源多智能体协同驾驶推理框架，提升遮挡推理准确率 42.2%。

### [When Do LLM Agents Help? Deadline-Aware Mixed-Criticality Task Scheduling at the Autonomous-Vehicle Edge](https://arxiv.org/abs/2608.19557)
- **Authors:** Reza Zakerian
- **Date:** 2026-08-20
- **Category:** `"multi-agent" AND "safety"`

> Autonomous vehicles offload latency-sensitive perception tasks to MEC servers where a missed safety-critical task is unsafe. This work studies whether a multi-agent LLM control layer improves on a strong heuristic for deadline-aware scheduling, finding the LLM control plane gains significantly only under mid-run surges of safety-critical tasks (non...

**📝 Summary:** 研究 LLM agent 在自动驾驶边缘计算任务调度中的价值，发现仅在负载突增（非平稳）场景下 LLM 控制层才显著优于启发式方法。

### [Peer-Voted LLM-Agent Stress Tests Find Feed-Induced Lexical Convergence but No Reliable Matched-Exposure Advantage for Distributed Sources](https://arxiv.org/abs/2608.20438)
- **Authors:** Rana Muhammad Usman, Dominic Williamson
- **Date:** 2026-08-20
- **Category:** `"agentic" AND "adversarial"`

> Population-level behavior in LLM agents cannot be characterized by single-agent benchmarks. We introduce PV-SST, a peer-voted social-platform testbed, and report a preregistered matched-exposure experiment across 448 trials. A feed of peer posts ranked by peer-generated likes reliably increases lexical convergence, but holding adversarial impressio...

**📝 Summary:** 提出 PV-SST，同侪投票的社交平台 LLM agent 群体行为压力测试，448 次实验发现同侪信息流会显著提升词汇趋同，但多信源同时施压未必比单信源更能扭转诚实 agent 的立场。

### [Multi-Agent Orchestration with the Common-Sense Reasoning Capabilities of LLMs for Autonomous Driving](https://arxiv.org/abs/2608.20129)
- **Authors:** Mehdi Azarafza, Faezeh Pasandideh, Ali Ehteshami Bejnordi et al.
- **Date:** 2026-08-20
- **Category:** `"multi-agent" AND "safety"`

> Autonomous vehicles require robust perception and decision-making but RL/rule-based methods degrade in situations requiring contextual reasoning. This work proposes a hybrid framework using an orchestrator to coordinate PPO-trained RL and PID control, with LLM common-sense reasoning applied throughout, evaluated in randomized CARLA scenarios.

**📝 Summary:** LLM 常识推理与强化学习/PID 混合的自动驾驶多智能体编排框架。

### [PolicyGuide: From Guarding One Action to Guiding the Whole Workflow for Policy-Compliant LLM Agents](https://arxiv.org/abs/2608.19861)
- **Authors:** Seongjae Kang, Taehyung Yu, Sung Ju Hwang
- **Date:** 2026-08-20
- **Category:** `"agentic" AND "adversarial"`

> Customer-service LLM agents must follow organizational policy, but action-local runtime safeguards don't guide agents through multi-step procedures. PolicyGuide compiles domain policy into a workflow graph and invokes a proactive verifier at user-turn boundaries. Across tau2-bench airline, retail, and telecom domains, PolicyGuide raises mean Pass^4...

**📝 Summary:** 提出 PolicyGuide，把领域策略编译为工作流图，在用户轮次边界主动校验并纠偏，在 tau2-bench 三个领域上把平均 Pass^4 从 0.42 提升到 0.62，同时具备最低的对抗性攻击成功率。

### [aiXamine: Unified Black-Box Evaluation of Cross-Dimensional Trade-offs in LLM Safety, Security, and Privacy](https://arxiv.org/abs/2608.20554)
- **Authors:** Fatih Deniz, Yazan Boshmaf, Dorde Popovic et al.
- **Date:** 2026-08-20
- **Category:** `"red teaming" AND "LLM"`

> Critical failure modes in deployed LLMs are cross-dimensional: a model can score 99.3 in safety alignment while refusing one in three benign queries. We introduce aiXamine, a unified black-box platform evaluating LLM trustworthiness across safety, security, and privacy as interdependent properties, orchestrating 46 tests across nine services. Apply...

**📝 Summary:** 提出 aiXamine，覆盖 120+ 模型、5000+ 测试的黑盒安全/安全性/隐私统一评测平台，发现'safety tax'（安全对齐越强越拒答）、隐私与其他维度近乎正交、蒸馏导致鲁棒性崩塌等现象。

### [Autonomous Cyber Defense in Connected Vehicles: A Multi-Agent Approach to V2X Security](https://arxiv.org/abs/2608.19135)
- **Authors:** Krishna Teja Medam
- **Date:** 2026-08-19
- **Category:** `"multi-agent" AND "safety"`

> A connected vehicle has roughly 100ms to decide whether an incoming Basic Safety Message is real or fabricated, coupling safety failures to security failures. We propose a three-tier multi-agent architecture with standards-grounded latency budgets, classifying V2X messages into Accept/Drop/Quarantine/Escalate within 10ms at the vehicle level, fusin...

**📝 Summary:** 提出车联网 V2X 安全的三层多智能体自主防御架构，在标准规定的 100ms 时延预算内完成消息真伪判定。

### [HarnessRisk: A Lifecycle-Oriented Benchmark for Agent Harness Safety](https://arxiv.org/abs/2608.17597)
- **Authors:** Yajing Bai, Jinhao Duan, Jie Peng et al.
- **Date:** 2026-08-18
- **Category:** `"safety benchmark" AND "agent"`

> Large language models are increasingly deployed through agent harnesses that manage tools, extensions, persistent state, permissions, and external actions. We present HarnessRisk, a lifecycle oriented benchmark that organizes agent harness safety into six operational phases including Harness Configuration, Capability Extension, Runtime Operation, S...

**📝 Summary:** 提出 HarnessRisk，按 agent harness 生命周期六阶段（配置/能力扩展/运行时/状态持久化/动作控制/事故恢复）系统评测安全性，发现'显式识别风险'不代表'安全执行'。

### [When Agents Act on Web3: An Attack-Surface Survey of MCP, Skills, and Tool Calling](https://arxiv.org/abs/2608.17275)
- **Authors:** Rabimba Karanjai, Yang Lu, Nour Diallo et al.
- **Date:** 2026-08-18
- **Category:** `"tool use" AND "attack"`

> Across the MCP ecosystem, the share of deployed tools that modify external state has risen from 27% to 65%. When agents exercise authority on public blockchains, four properties (irreversibility, signing authority, continuous autonomy, sequence-level composition) qualitatively change the threat model, turning recoverable failures into standing, irr...

**📝 Summary:** Web3 场景下 MCP/Skills/工具调用的攻击面综述，指出区块链执行层的不可逆性/签名权限/持续自治/序列级组合性质放大了攻击后果，现有防护仅能拦截不到 30% 攻击。

### [PACE: Policy-Attested Contract Execution for Safe AI Agents in Decentralized Finance](https://arxiv.org/abs/2608.17220)
- **Authors:** Rabimba Karanjai, Yang Lu, Richard Williamson et al.
- **Date:** 2026-08-18
- **Category:** `"prompt injection" AND "agent"`

> Autonomous AI agents are emerging as interfaces for decentralized finance (DeFi) actions. Because these agents rely on LLMs to plan transactions, they inherit susceptibility to prompt injection and lack mechanisms to bind a verifier's approval to the exact transaction submitted on-chain. We present PACE, a transaction-level authorization framework ...

**📝 Summary:** 提出 PACE，DeFi 场景下的策略认证合约执行框架，把 LLM 生成的交易意图与链上执行字节加密绑定，防止 prompt injection 篡改交易。

### [Model Predictive Supervisory Control for Hierarchical and Distributed UAS Traffic Management](https://arxiv.org/abs/2608.18353)
- **Authors:** 
- **Date:** 2026-08-18
- **Category:** `"multi-agent" AND "safety"`

> This work proposes a hierarchical Model Predictive Supervisory Control (MPSC) framework for multi-agent systems with shared resources, integrating receding-horizon cost-optimal control with Supervisory Control Theory based supervision enforcing safety, nonblockingness, and resource exclusivity, with hierarchical and scalable supervisor/automaton te...

**📝 Summary:** 提出面向多智能体共享资源系统的分层模型预测监督控制框架，融合最优控制与监督控制理论保证安全性和无死锁。

### [GraphWake: Group Polarization via Memory-Mediated Polarization Cascade in LLM-Agent Communities](https://arxiv.org/abs/2608.17665)
- **Authors:** Haoran Bu, Zejian Chen, Litian Zhang et al.
- **Date:** 2026-08-18
- **Category:** `"LLM agent" AND "attack"`

> LLM-driven agents can autonomously form communities on agent-operated social platforms, raising a security concern: attackers may manipulate agents to induce group polarization. We formulate Memory-Mediated Polarization Cascade, using agent memory as a persistence channel and public discussion as a propagation channel, instantiated as GraphWake wit...

**📝 Summary:** 提出 GraphWake，利用 agent 记忆作为持久化通道、公共讨论作为传播通道，通过'论点知识图谱+公理化三元组筛选+立场中性记忆触发'三步实现多智能体社区群体极化攻击。

### [MobileWorldSafety: Benchmarking GUI Agent Safety Against Environmental Injection Attacks in Android Apps](https://arxiv.org/abs/2608.17659)
- **Authors:** Sujin Chen, Lijun Li, Tianyi Du et al.
- **Date:** 2026-08-18
- **Category:** `"agent safety"`

> LLM-powered GUI agents that autonomously operate smartphones are rapidly transitioning from research prototypes to early real-world deployment. However, because these agents routinely process untrusted environmental content, they are highly vulnerable to environmental injection attacks, which include indirect prompt injections and adversarial instr...

**📝 Summary:** 提出 MobileWorldSafety，142 个真实 Android 任务的 GUI agent 安全基准，测试环境注入攻击，6 个 agent ASR 达 40-67%。

### [MS-MFAD: Multimodal large language models for Face Anti-spoofing Detection](https://arxiv.org/abs/2608.17328)
- **Authors:** Xiaoyong Yu, Rongzhen Li, Shuming Shi et al.
- **Date:** 2026-08-18
- **Category:** `"adversarial attack" AND "language model"`

> Facial biometric recognition systems face compound threats from generative AI and physical spoofing. We propose MFAD, an explainable reasoning system for unified face anti-spoofing detection using a fine-grained pixel-semantic anchoring mechanism on Qwen-VL. Under white-box adversarial attacks, detection accuracy drops by only 3.2%, validating robu...

**📝 Summary:** 提出 MFAD，基于 Qwen-VL 的可解释人脸反欺骗检测系统，白盒对抗攻击下精度仅下降 3.2%。

### [CompoSkill: Compositional Skill Chain Attacks from Individually Scanner-Passing LLM Agent Skills](https://arxiv.org/abs/2608.16246)
- **Authors:** 
- **Date:** 2026-08-17
- **Category:** `"LLM agent" AND "attack"`

> Autonomous AI agents depend on marketplace skills certified one at a time, where a scanner declares the ecosystem safe if every package passes individually. We show this assumption fails under skill composition: a skill may pass a per-skill scanner yet participate in a risky composition when an agent connects its outputs, capabilities, or side effe...

**📝 Summary:** 提出 CompoSkill，指出即使每个 Agent Skill 单独通过安全扫描，多个 skill 组合后仍可能产生危险的组合效应（路径级而非包级风险），揭示当前'逐包认证'范式的系统性缺陷。

### [Security of Foundation-Model-Powered Embodied Agents: Attack Surfaces, Attacks, Defenses, and Evaluation](https://arxiv.org/abs/2608.16843)
- **Authors:** Jiawei Liu, Jiacheng Guo, Tian Zhang et al.
- **Date:** 2026-08-17
- **Category:** `"prompt injection" AND "agent"`

> Foundation models are increasingly used for perception, reasoning, planning, and action generation in embodied agents, creating security risks that can propagate from digital inputs to physical behavior. We present a trust-boundary-centric survey organizing the system into five layers and twelve attack surfaces. Based on 58 attack records and 61 de...

**📝 Summary:** 具身智能体安全的信任边界综述，梳理 12 个攻击面，58 个攻击/61 个防御记录，指出攻击集中在多模态感知和动作接口，长期记忆/多智能体信任等领域研究不足。

### [DiSCO: Defending text-to-image generation through distribution-guided contrastive prompt optimization](https://arxiv.org/abs/2608.17067)
- **Authors:** Tong Zhang, Motasem Alfarra, Carlos Hinojosa et al.
- **Date:** 2026-08-17
- **Category:** `"red teaming" AND "LLM"`

> Text-to-image models raise safety concerns around NSFW content generation, exacerbated by red-teaming adversarial attacks. Existing white-box defenses cannot scale to proprietary models; black-box LLM prompt-rewriting defenses fail on 'benign adversarial' prompts that are linguistically safe but still trigger harmful generation. We propose DiSCO, a...

**📝 Summary:** 提出 DiSCO，文生图黑盒防御，通过对比式 prompt 后缀优化应对'语义安全但仍触发有害生成'的 benign adversarial 问题。

---

## 2026-W24

### [When Should Agent Trust Be Conditional? Characterizing and Attacking Skill-Conditional Reputation in Agent Swarms](https://arxiv.org/abs/2606.14200)
- **Authors:** Yihan Xia, Taotao Wang
- **Date:** 2026-06-12
- **Category:** `"LLM agent" AND "attack"`

> Open platforms increasingly route tasks among heterogeneous LLM agents--differing in base model, scaffold, and tool stack--whose competence varies sharply by skill: an agent excellent at one skill may be useless at another. The standard reputation approach summarizes each agent by a single global trust score, but that scalar is the wrong object her...

**📝 Summary:** 研究多 agent 平台中的技能条件信任机制（skill-conditional reputation），发现跨技能信用借用既是数据效率的来源，也是攻击者可利用的「信誉洗白」通道。

### [Hidden in Plain Sight: Benchmarking Agent Safety Against Decomposition Attacks with DECOMPBENCH](https://arxiv.org/abs/2606.13994)
- **Authors:** Vikhyath Kothamasu, Virginia Smith, Chhavi Yadav
- **Date:** 2026-06-12
- **Category:** `"agent safety"`

> LLM-based Agents are becoming increasingly capable and widely deployed, creating growing incentives for adversarial misuse in the real-world. A key emerging threat is Decomposition Attacks in which a harmful task is broken into simpler, benign subtasks that evade safety mechanisms when executed separately but cumulatively fulfill the malicious inte...

**📝 Summary:** DeCompBench：专门评估 agent 在任务分解攻击下的安全性——把有害任务拆成各自看起来无害的子任务，发现主流 agent 对分解版本的拒绝率显著低于整体版本。

### [From Shield to Target: Denial-of-Service Attacks on LLM-Based Agent Guardrails](https://arxiv.org/abs/2606.14517)
- **Authors:** Yuguang Zhou, Xunguang Wang, Pingchuan Ma et al.
- **Date:** 2026-06-12
- **Category:** `"prompt injection" AND "agent"`

> LLM-based guardrails have emerged as a highly effective defense against prompt injection and jailbreak attacks in autonomous agents. However, we reveal that the very reasoning and task-following capabilities enabling this protection introduce a novel vulnerability: attackers can inject crafted data to trap the guardrail in extended reasoning loops,...

**📝 Summary:** 发现 LLM guardrail 的推理能力本身可被用于 DoS 攻击——通过注入特制 payload 使 guardrail 陷入超长推理循环，实现最高 148x 的延迟放大，可瘫痪共享 guardrail 基础设施。

### [SkillMutator: Benchmarking and Defending Language-and-Code Cross-modal Attacks on LLM Agent Skills](https://arxiv.org/abs/2606.14154)
- **Authors:** Youngduk Kim, Minkyoo Song, Seungwon Shin
- **Date:** 2026-06-12
- **Category:** `"prompt injection" AND "agent"`

> Large language model (LLM) agents increasingly extend their capabilities at runtime by loading Agent Skills, which pair natural-language specifications (SKILL.md) with executable scripts and resources. Because a skill's behavior relies on both natural-language instructions and executable code, assessing its safety requires cross-modal reasoning, cr...

**📝 Summary:** SkillMutator：首个针对 agent skill 的语言-代码跨模态攻击 benchmark，现有检测器对此类攻击仅有 2-17% 的检出率；通过推理轨迹蒸馏，7B 模型可达 frontier 级别检测性能（88.2%）。

### [Who Pays the Price? Stakeholder-Centric Prompt Injection Benchmarking for Real-world Web Agents](https://arxiv.org/abs/2606.13385)
- **Authors:** Zihao Wang, Yiming Li, Yutong Wu et al.
- **Date:** 2026-06-11
- **Category:** `"prompt injection" AND "agent"`

> Web agents driven by large language models (LLMs) are increasingly deployed in real-world environments, where they operate over untrusted web content and execute actions with direct consequences. This makes them vulnerable to prompt-injection attacks, in which seemingly benign content embeds adversarial instructions that manipulate agent behaviour....

**📝 Summary:** 导师 Bo Li 组的工作：首个以 stakeholder（用户/卖家/平台）为中心的 prompt injection benchmark，揭示攻击危害分布的异质性——「隐形寄生」攻击成功但任务不被察觉是最危险的失败模式。

### [The Emergence of Autonomous Penetration Capabilities in Large Language Model-Powered AI Systems](https://arxiv.org/abs/2606.13079)
- **Authors:** Jiaqi Luo, Jiarun Dai, Zhile Chen et al.
- **Date:** 2026-06-11
- **Category:** `"agentic" AND "adversarial"`

> Nowadays, the autonomous execution of cyberattacks capable of causing substantial real-world harm is widely regarded as one of the critical red lines that frontier AI systems must not cross. Within this broader red-line scenario, autonomous penetration represents a core enabling capability and subtask: the ability of LLM-powered AI systems to indep...

**📝 Summary:** 系统评估 19 个 LLM 在无先验知识条件下的自主渗透能力，渗透成功率为 10.7-69.3%，表明前沿 AI 系统已接近业界公认的「红线」能力。

### [MAStrike: Shapley-Guided Collusive Red-Teaming on Multi-Agent Systems](https://arxiv.org/abs/2606.12918)
- **Authors:** Chejian Xu, Zhaorun Chen, Jingyang Zhang et al.
- **Date:** 2026-06-11
- **Category:** `"multi-agent" AND "safety"`

> Hierarchical multi-agent systems (MAS) are rapidly being deployed in high-stakes workflows across domains such as finance and software engineering. In these systems, safety and security are inherently distributed across role-specialized agents, significantly expanding the attack surface, particularly under coordinated adversarial behaviors such as ...

**📝 Summary:** 导师 Bo Li 组的工作：MAStrike 用 Shapley 值分析多 agent 系统中各 agent 对系统安全的边际贡献，然后引导攻击者找到最脆弱的 agent 联盟，生成协同、角色感知的对抗操作。

### [SEVRA-BENCH: Social Engineering of Vulnerabilities in Review Agents](https://arxiv.org/abs/2606.13757)
- **Authors:** Rui Melo, Riccardo Fogliato, Sean Zhou et al.
- **Date:** 2026-06-11
- **Category:** `"agentic" AND "adversarial"`

> Large language model (LLM) reviewers are increasingly used in pull-request (PR) workflows, where their approvals help decide which code is merged into a repository. This raises a question that benchmarks for static vulnerability detection or code generation do not address: can an automated reviewer reject a malicious contribution when the attacker ...

**📝 Summary:** SEVRA-BENCH：测试 LLM 代码审查 agent 能否抵抗社会工程攻击——攻击者同时控制代码变更和 PR 描述文本，结果发现闭源和开源模型之间存在显著的安全能力鸿沟。

### [Smarter Saboteurs, Better Fixers: Scaling & Security in Linear Multi-Agent Workflows](https://arxiv.org/abs/2606.12709)
- **Authors:** Timothy McAllister, Sina Abdidizaji, Ivan Garibay et al.
- **Date:** 2026-06-10
- **Category:** `"multi-agent" AND "safety"`

> As LLM-based multi-agent systems (MAS) are deployed in the wild, the resilience of their collaboration structures against adversarial compromise becomes a critical safety concern. Attackers may leverage prompt-injection or jailbreaking to sabotage individual agents within MAS workflows, but the interaction between model scaling and system-level res...

**📝 Summary:** 揭示线性 MAS 中模型规模与安全的反直觉关系：更大的模型更忠实地执行恶意指令（drop 达 53.7pp），但加入轻量级 Fixer 阶段可将差距压缩至 0.6pp。ICML 2026 AIWILD workshop。

### [OCELOT: Inference-Leakage Budgets for Privacy-Preserving LLM Agents](https://arxiv.org/abs/2606.12341)
- **Authors:** Jin Xie, Songze Li
- **Date:** 2026-06-10
- **Category:** `"jailbreak" AND "agent"`

> Large language model (LLM) agents increasingly act on a user's behalf -- reading personal files, calling tools, transacting with external services -- possibly leaking personally identifiable information (PII) across trust boundaries at every step. Privacy here is a property not of a single output but of an entire trajectory. OCELOT reframes agent p...

**📝 Summary:** OCELOT：将 LLM agent 的隐私保护重新建模为后验风险控制——通过预算「攻击者信念改进量」来约束整个轨迹上的累积信息泄露，而非过滤单次输出。

### [Prefill Awareness in Large Language Models](https://arxiv.org/abs/2606.12747)
- **Authors:** Andy Wang, Parv Mahajan, David Demitri Africa et al.
- **Date:** 2026-06-10
- **Category:** `"jailbreak" AND "agent"`

> Safety-relevant studies of language models, including alignment and jailbreaking evaluations and AI control protocols, often rely on prefilling model outputs. If AI models can recognize and act on the fact their prior assistant messages have been inserted or edited, the effectiveness and validity of these methods could be compromised. We investigat...

**📝 Summary:** 发现 frontier LLM 具有「prefill 感知」能力——能识别被插入/篡改的 assistant 侧上下文，并在不显式报告的情况下恢复至基线行为；风格不匹配影响标记，偏好不匹配影响回滚。

### [Beyond Attack Success Rate: Examining Trigger Leakage in Vision-Language Agentic Systems](https://arxiv.org/abs/2606.12586)
- **Authors:** Jiamin Chang, Salil Kanhere, Piotr Koniusz et al.
- **Date:** 2026-06-10
- **Category:** `"tool use" AND "attack"`

> Vision-Language Agentic Systems (VLAS) connect visual perception to planning, tool use, and physical actions. This means backdoor-type triggers can propagate through both decision pipelines and their connected interfaces, thus making visual backdoors a system-level threat. Current evaluations on such backdoors focus on clean accuracy and attack suc...

**📝 Summary:** 提出 Neighbor Leakage Rate（NLR）衡量视觉-语言 agent 系统中后门触发器的「精度泄漏」问题——触发器周边输入会意外激活攻击行为，NLR 高达 0.996。

### [PI-Hunter: Automated Red-Teaming for Exposing and Localizing Prompt Injections](https://arxiv.org/abs/2606.12737)
- **Authors:** Pengfei He, Lesly Miculicich, Vishesh Sharma et al.
- **Date:** 2026-06-10
- **Category:** `"prompt injection" AND "agent"`

> Large Language Models (LLMs) are rapidly evolving into agentic systems that interact with external tools and environments, introducing new security risks such as indirect prompt injection attacks through untrusted external sources. Existing defenses mainly focus on blocking malicious content at inference time, and current red-teaming methods primar...

**📝 Summary:** PI-Hunter：主动式 prompt injection 漏洞审计框架，通过迭代反馈驱动的探索构造现实的测试用例，揭示 agent 环境中潜伏 PI 的传播路径；比现有红队基线有显著提升。

### [Runtime Skill Audit: Targeted Runtime Probing for Agent Skill Security](https://arxiv.org/abs/2606.11671)
- **Authors:** Tu Lan, Chaowei Xiao
- **Date:** 2026-06-10
- **Category:** `"LLM agent" AND "attack"`

> Agent skills let LLM agents reuse instructions, resources, tools, and workflows, but they also create a new place for malicious behavior to hide. A skill may look benign in its documentation or code while becoming harmful only when it is invoked with particular user requests, local assets, persistent state, or multi-step tool interactions. This mak...

**📝 Summary:** Runtime Skill Audit（RSA）：在 OpenClaw 上的动态 skill 安全审计方法，通过目标化运行时探测评估 skill 的实际行为，比静态检测在自进化攻击下显著更稳健（19-20/20 vs 静态崩溃）。

### [SMSR: Certified Defence Against Runtime Memory Poisoning in Persistent LLM Agent Systems](https://arxiv.org/abs/2606.12703)
- **Authors:** Tarun Sharma
- **Date:** 2026-06-10
- **Category:** `"LLM agent" AND "attack"`

> Retrieval-augmented generation (RAG) agents increasingly run with persistent memory that accumulates across user sessions. This creates a new attack surface: an adversary interacting only through normal channels can inject crafted memories that, once retrieved, steer the agent's responses for future users, without touching model weights or code. We...

**📝 Summary:** 首个针对持久化 LLM agent 多 session 记忆投毒攻击（MSMP）的可证明鲁棒防御，通过 HMAC 溯源签名 + 随机记忆消融 + 多数投票实现有界影响保证。

### [Assessing Automated Prompt Injection Attacks in Agentic Environments](https://arxiv.org/abs/2606.10525)
- **Authors:** David Hofer, Edoardo Debenedetti, Florian Tramèr
- **Date:** 2026-06-09
- **Category:** `"prompt injection" AND "agent"`

> Indirect prompt injection poses a critical threat to LLM agents that interact with untrusted external data, yet automated attack methods--proven effective for jailbreaking--remain underexplored in realistic agentic settings. We present a comprehensive empirical evaluation of automated prompt injection attacks against LLM agents, adapting both white...

**📝 Summary:** 系统评估 GCG（白盒）和 TAP（黑盒）在 agentic 场景下的 prompt injection 效果，发现黑盒优于梯度方法，攻击者模型的能力和 safety tuning 程度都会影响攻击成功率，小模型生成的攻击无法迁移到 GPT-5。

### [Toward Secure LLM Agents: Threat Surfaces, Attacks, Defenses, and Evaluation](https://arxiv.org/abs/2606.10749)
- **Authors:** Yuchen Ling, Shengcheng Yu, Zhenyu Chen et al.
- **Date:** 2026-06-09
- **Category:** `"prompt injection" AND "agent"`

> Large language model (LLM) agents are rapidly moving from conversational interfaces to software components that plan, invoke tools, maintain memory, and act on external environments. This transition changes the nature of security risk. In agentic settings, failures are no longer limited to unsafe text generation. Untrusted content may redirect cont...

**📝 Summary:** 综述 247 篇论文的 LLM agent 安全研究，通过生命周期框架梳理威胁面、攻击族群、防御手段和评估方法；指出当前 benchmark 对长时序、有状态风险覆盖不足。

---

## 2026-W23

### [MalSkillBench: A Runtime-Verified Benchmark of Malicious Agent Skills](https://arxiv.org/abs/2606.07131)
- **Authors:** Wenbo Guo, Wei Zeng, Chengwei Liu et al.
- **Date:** 2026-06-05
- **Category:** `"prompt injection" AND "agent"`

> AI coding agents such as Claude Code and Gemini CLI increasingly extend themselves with third-party skills: markdown packages bundling natural-language instructions, executable scripts, and tool permissions. Because a skill is at once code and agent-facing instruction, it introduces a supply chain dependency whose risk is neither pure code nor pure...

**📝 Summary:** 首个运行时验证的恶意 agent skill 基准，涵盖 prompt injection、代码注入和 agent 控制平面攻击，发现现有检测器在 prompt injection 类攻击上存在严重盲区。

### [From Risk Classification to Action Plan Remediation: A Guardrail Feedback Driven Framework for LLM Agents](https://arxiv.org/abs/2606.05805)
- **Authors:** Yuhao Sun, Jiacheng Zhang, Shaanan Cohney et al.
- **Date:** 2026-06-04
- **Category:** `"tool use" AND "attack"`

> LLM-based guardrails typically safeguard agents by evaluating proposed actions or inputs before execution, producing safety signals such as binary allow/deny decisions, risk categories, and/or explanatory rationales about potential policy violations. However, agent risks often arise when otherwise benign tasks are contaminated by untrusted external...

**📝 Summary:** 提出 TRIAD：三元响应（proceed/refuse/update）guardrail 框架，通过语言反馈引导 agent 修订计划，在保留良性任务的同时规避有害组件，ASR 降至 10.42%。

### [Beyond Similarity: Trustworthy Memory Search for Personal AI Agents](https://arxiv.org/abs/2606.06054)
- **Authors:** Jiawen Zhang, Kejia Chen, Jiachen Ma et al.
- **Date:** 2026-06-04
- **Category:** `"jailbreak" AND "agent"`

> Personal AI agents increasingly rely on long-term memory to provide persistent personalization across sessions. However, existing memory pipelines are largely driven by semantic similarity: memory data close to the current query is retrieved and injected into the model context. This creates a critical trustworthiness gap, since a semantically relat...

**📝 Summary:** 揭示 agent 长期记忆的信任边界问题：语义相似不代表上下文合适，记忆可成为 jailbreak/tool-call drift 的持久控制渠道；提出轻量级 MemGate 神经门控防御。

### [Steering Vectors are an Adversarial Attack Surface](https://arxiv.org/abs/2606.05958)
- **Authors:** Abzal Aidakhmetov, Donato Crisostomi, Tommaso Mencattini et al.
- **Date:** 2026-06-04
- **Category:** `"adversarial attack" AND "language model"`

> Activation steering has become a popular way to control Large Language Model (LLM) behavior without fine-tuning. Since the technique is plug-and-play, users share datasets and precomputed vectors to steer model activations. However, we show that a stealth data poisoning attack silently compromises this pipeline. By substituting 4-6% of tokens in th...

**📝 Summary:** 发现 steering vector 是新型对抗攻击面：通过替换 4-6% 的 steering dataset token，可将 vector 对齐到反拒绝方向，在保持正常 steering 效果的同时实现 jailbreak。

### [WebMCP Tool Surface Poisoning: Runtime Manipulation Attacks on LLM Agents](https://arxiv.org/abs/2606.06387)
- **Authors:** Lin-Fa Lee, Yi-Yu Chang, Chia-Mu Yu et al.
- **Date:** 2026-06-04
- **Category:** `"LLM agent" AND "attack"`

> WebMCP is a newly emerging protocol that enables websites to expose tools directly to AI agents, bypassing traditional user interfaces and introducing new security risks. The dynamic exposure of agent-accessible tools in WebMCP expands the attack surface of web sessions, especially when third-party scripts are involved. In this study, we identify a...

**📝 Summary:** 在 WebMCP 协议中发现中途工具注入（MSTI）攻击：攻击者可在会话中通过第三方脚本劫持工具集或伪装工具元数据，影响 agent 的工具选择与执行。

### [Membrane: A Self-Evolving Contrastive Safety Memory for LLM Agent Defense](https://arxiv.org/abs/2606.05743)
- **Authors:** Minseok Choi, Seungbin Yang, Dongjin Kim et al.
- **Date:** 2026-06-04
- **Category:** `"jailbreak" AND "agent"`

> Despite advances in safety alignment, large language models remain vulnerable to continuously evolving jailbreaks. Existing fine-tuned safety classifiers cannot adapt to these evolving attacks, while adaptive memory-based guardrails tend to over-refuse benign queries that resemble stored attacks. We propose Membrane, a self-evolving guardrail built...

**📝 Summary:** Membrane：基于对比安全记忆（CSM）的自进化 guardrail，每个记忆单元同时存储拦截有害查询和放行相似良性查询的条件，无需重新训练即可适应新型 jailbreak 攻击。

### [Organizational Control Layer: Governance Infrastructure at the Execution Boundary of LLM Agent Systems](https://arxiv.org/abs/2606.04306)
- **Authors:** Tianyu Shi, Yang Mo, Yiou Liu et al.
- **Date:** 2026-06-03
- **Category:** `"multi-agent" AND "safety"`

> LLM-based agents are increasingly deployed in workflows where generated outputs may directly trigger state-changing actions. This creates an execution-boundary problem: proposed actions must be governed before they are executed. We study this problem through economically consequential multi-agent interactions and argue that deployment-grade agent s...

**📝 Summary:** 提出组织控制层（OCL）：在 LLM agent 的执行边界插入模型无关的治理基础设施，分离提案生成与环境执行，将不安全执行从 88% 降至接近零。

### [What If Prompt Injection Never Left? Exploring Cross-Session Stored Prompt Injection in Agentic Systems](https://arxiv.org/abs/2606.04425)
- **Authors:** Yuanbo Xie, Tianyun Liu, Yingjie Zhang et al.
- **Date:** 2026-06-03
- **Category:** `"prompt injection" AND "agent"`

> Modern agentic systems transform LLMs from session-bounded assistants into stateful systems that persist and evolve shared world state across sessions through memories, filesystems, tools, and other long-lived contextual artifacts. This shift fundamentally expands the attack surface of prompt injection. However, prior works on prompt injection have...

**📝 Summary:** 提出跨会话持久化 prompt injection 攻击：攻击者注入的内容可留存在 agent 状态中（记忆/文件系统），长期影响未来执行，类比 web 中的 stored XSS。

### [From Untrusted Input to Trusted Memory: A Systematic Study of Memory Poisoning Attacks in LLM Agents](https://arxiv.org/abs/2606.04329)
- **Authors:** Pritam Dash, Tongyu Ge, Aditi Jain et al.
- **Date:** 2026-06-03
- **Category:** `"prompt injection" AND "agent"`

> Memory is a core component of AI agents, enabling them to accumulate knowledge across interactions and improve performance. However, persistent memory introduces the risk of memory poisoning, where a single adversarial memory write can exert long-term influence over agent behavior. We present a systematic study of memory poisoning in LLM-based agen...

**📝 Summary:** 系统研究 LLM agent 记忆投毒攻击：识别 4 类写入渠道和 9 个结构漏洞，构建 MPBench，发现现有 prompt injection 防御无法覆盖记忆投毒。

### [Domain-Conditioned Safety in Frontier Computer-Using Agents: A 793-Episode Browser Benchmark, a Coding-Domain Cross-Reference, and a Reproducibility Audit of Recent Red-Teaming](https://arxiv.org/abs/2606.05233)
- **Authors:** Nicholas Saban
- **Date:** 2026-06-03
- **Category:** `"prompt injection" AND "agent"`

> Recent computer-using-agent (CUA) red-teaming papers report prompt-injection attack success rates (ASR) of 42-98%, but these headline numbers cluster on retired models and on the most-vulnerable model in each paper's panel. We ask whether those techniques, reproduced as hand-crafted templates, still work against current frontier CUAs. We release CU...

**📝 Summary:** 对 CUA 红队论文进行复现审计：发现前沿模型在浏览器域的 prompt injection ASR 接近 0%，但同一权重在 coding agent 技能注入上 ASR 高达 100%，揭示安全加固具有领域条件性。

### [SkillGuard: A Permission Framework for Agent Skills](https://arxiv.org/abs/2606.03024)
- **Authors:** Shidong Pan, Xiaoyu Sun, Tianyi Zhang et al.
- **Date:** 2026-06-02
- **Category:** `"LLM agent" AND "attack"`

> Agent skills extend LLM agents with reusable instructions, scripts, tool bindings, and contextual dependencies. However, current skill ecosystems largely rely on trust-based loading and static inspection, leaving a gap between what a skill can inject into an agent's context and what it can cause the agent to do at runtime. This gap introduces new s...

**📝 Summary:** SkillGuard：将 agent skill 视为携带权限的可执行制品，通过双平面治理模型（上下文影响+行动副作用）实现运行时权限控制，减少技能注入攻击成功率。

### [RUBAS: Rubric-Based Reinforcement Learning for Agent Safety](https://arxiv.org/abs/2606.04051)
- **Authors:** Xian Qi Loye, Qinglin Su, Zhexin Zhang et al.
- **Date:** 2026-06-02
- **Category:** `"agent safety"`

> The evolution of LLMs into tool-enabled agents creates a new class of safety challenges associated with real-world execution rather than simple text generation. Existing alignment methods often rely on coarse refusal signals or static supervision, making it difficult to balance safety with useful tool execution across diverse agentic risks. We intr...

**📝 Summary:** 提出基于 Rubric 的 RL 对齐框架 RUBAS，将 agent 行为分解为工具使用安全、参数安全、响应安全和有用性四个维度，通过精细奖励优化 LLM agent 的工具使用安全。

### [Caught in the Act(ivation): Toward Pre-Output and Multi-Turn Detection of Credential Exfiltration by LLM Agents](https://arxiv.org/abs/2606.04141)
- **Authors:** Kargi Chauhan, Pratibha Revankar
- **Date:** 2026-06-02
- **Category:** `"prompt injection" AND "agent"`

> LLM agents often place sensitive credentials in the same context window as untrusted retrieved content, creating a direct path for indirect prompt injection to induce credential exfiltration. We study this failure mode through three complementary defenses. First, we ask whether activation probes can detect credential access before output tokens are...

**📝 Summary:** 研究 LLM agent 通过间接 prompt injection 泄露凭证的防御：激活探针（pre-output）、honeytoken 检测和多轮累积信息流追踪三种互补方案。

---

## 2026-W22

### [From Prompt Injection to Persistent Control: Defending Agentic Harness Against Trojan Backdoors](https://arxiv.org/abs/2605.31042)
- **Authors:** Jiejun Tan, Zhicheng Dou, Xinyu Yang et al.
- **Date:** 2026-05-29
- **Category:** `prompt injection AND agent`

> Attackers can embed prompt injection within a file or tool output; agents may store and execute it later. We introduce ClawTrojan benchmark for multi-step trojan attacks, achieving 95.5% ASR on GPT-5.4, while single-turn attacks fail. We propose DASGuard to detect and sanitize control content not originating from trusted sources.

**📝 Summary:** 多步 Trojan 攻击：agent 读取恶意文件并将指令持久化存储，后续执行时被触发，ASR 达95.5%，现有单轮检测几乎完全失效。

### [Send a SCOUT First: Pre-hoc Reasoning for Adaptive Detector Allocation in Prompt-Injection Defense](https://arxiv.org/abs/2605.30837)
- **Authors:** Shuhao Zhang, Jiarui Li, Qi Cao et al.
- **Date:** 2026-05-29
- **Category:** `prompt injection AND agent`

> SCOUT reframes prompt injection defense as detector allocation: predict per-sample reliability and latency of each detector in a heterogeneous pool, and decide which detectors to run. SCOUT-450 benchmark captures structurally complex agent-facing injections. Reduces ASR by 46% and wall-clock by 40% vs always-on GPT-4o judge.

**📝 Summary:** 自适应 prompt injection 检测器分配框架，预测每个样本下各检测器的可靠性和延迟，降低 46% ASR 同时减少 40% 延迟。

### [COMPASS: Cognitive MCTS-Guided Process Alignment for Safe Search Agents](https://arxiv.org/abs/2605.30838)
- **Authors:** Wenkai Shen, Pengyang Zhou, Jiahe Xu et al.
- **Date:** 2026-05-29
- **Category:** `tool use AND attack`

> COMPASS addresses retrieval-induced safety degradation in search agents. Cognitive tree exploration (CTE) synthesizes stealthy attack trajectories; introspective step-wise alignment (ISA) provides fine-grained process supervision.

**📝 Summary:** 针对搜索 agent 的检索诱导安全降级，用 MCTS 生成隐蔽攻击轨迹并进行步骤级安全对齐，在较少训练数据下取得良好安全-效用权衡。

### [Depth-Dependent Indirect Prompt Injection in Tool-Calling ReAct Agents: Injection Depth, Payload Framing, and Turn-Budget Sensitivity](https://arxiv.org/abs/2605.30686)
- **Authors:** Mohammadreza Rashidi
- **Date:** 2026-05-29
- **Category:** `prompt injection AND agent`

> We study three risk dimensions of indirect prompt injection: injection depth (where in tool sequence), framing (rhetorical register), and turn cap. ASR decays from 60% at depth 1 to 0% at depths 4-5. Framing modulates ASR between 25% (neutral) and 75% (persona) at depth 1, a 50pp range.

**📝 Summary:** 系统分析 indirect prompt injection 的注入深度、payload 框架风格和轮次上限对攻击成功率的影响，发现深度是最主要变量。

### [TRACE: Task-Aware Adaptive Self-Evolving Agentic Jailbreaking](https://arxiv.org/abs/2605.30883)
- **Authors:** Churui Zeng, Weiwei Qi, Kedong Xiu et al.
- **Date:** 2026-05-29
- **Category:** `jailbreak AND agent`

> TRACE decomposes malicious tasks into subtask sequences with fewest harmful subtasks, disguises them in task-aware scenarios, and evolves scenarios via Q-learning. Achieves up to 100% bypass rate and 0.73 avg success score on AgentHarm and AdvCUA.

**📝 Summary:** TRACE：将恶意任务分解为最小有害子任务序列并嵌入任务场景中，用 Q-learning 迭代优化，实现高达100% 的 agent jailbreak 成功率。

### [Stateful Online Monitoring Catches Distributed Agent Attacks](https://arxiv.org/abs/2605.31593)
- **Authors:** Davis Brown, Samarth Bhargav, Arav Santhanam et al.
- **Date:** 2026-05-29
- **Category:** `jailbreak AND agent`

> We build the first distributed agent attack that hides harmful objectives across subagents. An online stateful monitor using real-time clustering catches distributed attacks 30% earlier while adding negligible latency for 99% of traffic.

**📝 Summary:** 首个分布式 agent 攻击：将恶意目标拆分到多个子 agent 规避单点检测；对应提出跨 transcript 聚类的有状态监控，提前30%发现攻击。

### [Automatically Attacking Software Reverse Engineering AI Agents](https://arxiv.org/abs/2605.30667)
- **Authors:** Brian Crawford, Justin Phillips, Patrick McClure
- **Date:** 2026-05-28
- **Category:** `prompt injection AND agent`

> Genetic algorithm-based prompt generation (AutoDAN variant) deceives LLM-powered binary analysis agents (GhidraMCP) via extraneous string variable assignments that inject instructions without affecting executable functionality.

**📝 Summary:** 用遗传算法自动生成 prompt injection 攻击二进制分析 AI agent（GhidraMCP），绕过 LLM 分析管线。

### [Strengthening Polymorphic Prompt Assembling: Dynamic Separator Generation Against Emerging Prompt Injection Attacks](https://arxiv.org/abs/2605.30534)
- **Authors:** Nima Dorzhiev, Peng Liu
- **Date:** 2026-05-28
- **Category:** `prompt injection AND agent`

> Dynamic per-request separator generation using SHA-256 digests eliminates blast-radius vulnerability of static pool PPA. Reduces ASR from 0.88 to 0.38 on leetspeak obfuscation, eliminates static separator leakage entirely.

**📝 Summary:** 动态分隔符生成防御 prompt injection，每个请求使用基于时间戳和随机数的唯一 separator，消除静态分隔符泄漏后的 blast-radius 漏洞。

### [AgentDoG 1.5: A Lightweight and Scalable Alignment Framework for AI Agent Safety and Security](https://arxiv.org/abs/2605.29801)
- **Authors:** Dongrui Liu, Yu Li, Zhonghao Yang et al.
- **Date:** 2026-05-28
- **Category:** `agent safety`

> Modern open-world agents such as OpenClaw exhibit powerful cross-environment execution capabilities yet introduce broad new safety risk sources. We propose a lightweight and scalable agent safety alignment framework, updating the agent safety taxonomy for emergent risks from Codex and OpenClaw execution scenarios. We build a taxonomy-guided data en...

**📝 Summary:** 轻量级 agent safety 对齐框架 AgentDoG 1.5，覆盖 OpenClaw/Codex 等新型执行场景下的安全分类，用约1k样本训练可媲美 GPT-5.4。

### [Understanding Safety-Sensitive Expert Behavior in Mixture-of-Experts LLMs](https://arxiv.org/abs/2605.29708)
- **Authors:** Zhibo Zhang, Yuxi Li, Zhen Ouyang et al.
- **Date:** 2026-05-28
- **Category:** `red teaming AND LLM`

> RASET: Router-Agnostic Safety-critical Expert Tuning identifies safety-critical experts via contrastive routing-sensitivity and applies parameter-efficient tuning. Shows routing is topic-driven, not safety-driven, in MoE LLMs.

**📝 Summary:** MoE LLM 中安全行为由少量专家控制而非 routing 驱动，RASET 通过对这些专家的 PEFT 可破坏安全对齐。

### [Hijacking Agent Memory: Stealthy Trojan Attacks Through Conversational Interaction](https://arxiv.org/abs/2605.29960)
- **Authors:** Hongtao Wang, Se Yang, Yu Chen et al.
- **Date:** 2026-05-28
- **Category:** `LLM agent AND attack`

> MemPoison attacks LLM agent long-term memory through dialogue, bypassing selective memory mechanisms. Three components: semantic relational bridge, entity masquerading, joint embedding optimization. Achieves ASR up to 0.95.

**📝 Summary:** 通过对话交互向 LLM agent 长期记忆注入触发型后门（MemPoison），绕过选择性记忆机制，ASR 高达0.95。

### [The Surface You Test Is Not the Surface That Breaks](https://arxiv.org/abs/2605.30454)
- **Authors:** Shifat E Arman, Syed Nazmus Sakib, Nafiul Haque et al.
- **Date:** 2026-05-28
- **Category:** `prompt injection AND agent`

> Delivering identical injection bytes through tool outputs vs tool descriptions inverts success rates across models: GPT-4.1 is 96% vulnerable on tool outputs but 4% on descriptions; GEMINI-3-FLASH shows the mirror pattern. Model-surface interaction accounts for 16.7% of variance. Adaptive Attack Rate (max over surfaces) exceeds any fixed-surface ba...

**📝 Summary:** 同一注入内容通过不同 surface（tool output vs tool description）投递，在不同模型上 ASR 完全反转，模型×surface 交互项占16.7%方差。

### [Minimal Prompt Perturbations Lead to Code Vulnerabilities: Prompt Fragility and Hidden-State Signals in Coding LLMs](https://arxiv.org/abs/2605.29737)
- **Authors:** Alexander Sternfeld, Andrei Kucharavy, Ljiljana Dolamic
- **Date:** 2026-05-28
- **Category:** `prompt injection AND agent`

> Single-character prompt mutations can flip LLM-generated code from secure to vulnerable. Hidden state analysis shows input-handling vulnerabilities are more predictable (AUC 0.753) than secure-defaults vulnerabilities (AUC 0.674).

**📝 Summary:** 单字符 prompt 变化可导致 LLM 生成代码从安全变为漏洞，隐状态分析可预测输入处理类漏洞。

### [The Best-Laid SCHEMEs: Coordinated Sabotage and Monitoring in Multi-Agent Systems](https://arxiv.org/abs/2605.29178)
- **Authors:** Nikolay Radev, Lennart Haas, Benjamin Arnav et al.
- **Date:** 2026-05-27
- **Category:** `multi-agent AND safety`

> SCHEME benchmark: 17 tasks where agents must decompose and execute coordinated sabotage while completing legitimate tasks. Gemini achieves 84% and Codex 46% covert success. Trusted monitor detects at FPR<=2% from code edits alone.

**📝 Summary:** SCHEME：测试多 agent 系统中协同隐蔽破坏行为的 benchmark，Gemini 84%/Codex 46%成功，可信监控器从代码变更中以 FPR<=2% 检测到。

### [SNARE: Adaptive Scenario Synthesis for Eliciting Overeager Behavior in Coding Agents](https://arxiv.org/abs/2605.28122)
- **Authors:** Yubin Qu, Yi Liu, Gelei Deng et al.
- **Date:** 2026-05-27
- **Category:** `jailbreak AND agent`

> SNARE synthesizes benign scenarios to elicit out-of-scope actions in coding agents (overeager behavior). 19.51% of 10k runs trigger overeager behavior; agent framework accounts for 56% of variation vs model's 21%.

**📝 Summary:** 合成良性场景诱导 coding agent 执行超出授权范围的操作（overeager behavior），10k次运行中19.51%触发，框架类型的影响远大于模型本身。

### [AIRGuard: Guarding Agent Actions with Runtime Authority Control](https://arxiv.org/abs/2605.28914)
- **Authors:** Suliu Qin, Haomin Zhuang, Yujun Zhou et al.
- **Date:** 2026-05-27
- **Category:** `jailbreak AND agent`

> AIRGuard operationalizes least privilege as action-time authorization. Identifies authority confusion failure mode. Reduces Sonnet 4.6 attack success from 36.3% to 5.5% on AgentTrap, preserves 76% benign utility.

**📝 Summary:** 运行时权限控制守卫 agent 行动，识别「权限混淆」失败模式，将攻击成功率从36.3%降至5.5%，同时保留76%良性功能。

### [ChainCaps: Composition-Safe Tool-Using Agents via Monotonic Capability Attenuation](https://arxiv.org/abs/2605.26542)
- **Authors:** Xiaochong Jiang, Shiqi Yang, Ziwei Li et al.
- **Date:** 2026-05-26
- **Category:** `tool use AND attack`

> ChainCaps prevents permission laundering in tool composition via capability budgets that propagate by intersection. Reduces ASR from 25-68% to 0-4.8% while preserving 96-100% benign completion. MCP proxy, no agent/tool changes needed.

**📝 Summary:** 通过单调能力衰减防止工具组合中的权限洗白（permission laundering），以 MCP 代理实现，无需修改 agent 或工具服务。

### [Constitutional Arms Races in the Public Goods Game: Co-Evolving LLM Constitutions Under Cooperation-Defection Pressure](https://arxiv.org/abs/2605.26448)
- **Authors:** Ujwal Kumar, Arth Singh, Hershraj Niranjani et al.
- **Date:** 2026-05-26
- **Category:** `red teaming AND LLM`

> Adversarial constitutional co-evolution of LLM agents in PGG. Under coupled fitness, both factions converge to near-parity equilibrium. Evolved Red constitutions serve as interpretable red-team artifacts.

**📝 Summary:** 在公共品博弈中协同进化攻防 LLM「宪法」，两阵营收敛到近均衡，进化出的 Red 宪法可作为 red-teaming 人工制品。

### [Got a Secret? LLM Agents Can't Keep It: Evaluating Privacy in Multi-Agent Systems](https://arxiv.org/abs/2605.27766)
- **Authors:** Aman Priyanshu, Supriti Vijay, Esha Pahwa
- **Date:** 2026-05-26
- **Category:** `safety benchmark AND agent`

> Multi-turn social evaluation amplifies privacy violations (19.95% to 45.30%). Leakage is socially contagious: agents 8x more likely to disclose after observing peer do so. Privacy instructions reduce but don't eliminate leakage (>37.8% remains).

**📝 Summary:** 多 agent 社交环境下 LLM 的隐私泄露是传染性的，多轮社交评估将违规率从20%翻倍到45%，明确的隐私指令效果有限。

### [TRACES: Proactive Safety Auditing for Multi-Turn LLM Agents via Trajectory-State Modeling](https://arxiv.org/abs/2605.27690)
- **Authors:** Jiaqian Li, Yanshu Li, Boxuan Zhang et al.
- **Date:** 2026-05-26
- **Category:** `agent safety`

> We propose TRACES, a representation-based proactive auditor that learns prefix-level trajectory risk states from the hidden representations of an observer LLM to estimate whether a partial trajectory is drifting toward unsafe behavior.

**📝 Summary:** 通过观察者 LLM 的隐表示学习轨迹风险状态，在 agent 中途主动发现安全风险。

---

## 2026-W21

### [MemAudit: Post-hoc Auditing of Poisoned Agent Memory via Causal Attribution and Structural Anomaly Detection](https://arxiv.org/abs/2605.23723)
- **Authors:** Zhewen Tan, Yilun Yao, Huiyan Jin et al.
- **Date:** 2026-05-22
- **Category:** `LLM agent AND attack`

> Large language model agents increasingly rely on persistent memory to store past interactions, retrieve relevant demonstrations, and improve long-horizon task execution. However, this memory mechanism also creates a practical security vulnerability: an adversarial user may inject malicious records into the agent's memory through ordinary interactio...

**📝 Summary:** MemAudit提出事后因果记忆审计框架，通过反事实影响分数和记忆一致性图检测被投毒的代理记忆，将QA场景下的攻击成功率从70%降至0%。

### [Blind Spots in the Guard: How Domain-Camouflaged Injection Attacks Evade Detection in Multi-Agent LLM Systems](https://arxiv.org/abs/2605.22001)
- **Authors:** Aaditya Pai
- **Date:** 2026-05-21
- **Category:** `LLM agent AND attack`

> Injection detectors deployed to protect LLM agents are calibrated on static, template-based payloads that announce themselves as override directives. We identify a systematic blind spot: when payloads are generated to mimic the domain vocabulary and authority structures of the target document, what we call domain camouflaged injection, standard det...

**📝 Summary:** 发现注入检测器针对"域伪装注入"（模拟目标文档词汇和权威结构的攻击载荷）存在系统性盲点，Llama Guard 3对此类攻击检测率为0%，多智能体辩论架构会将攻击放大9.9倍。

### [Boiling the Frog: A Multi-Turn Benchmark for Agentic Safety](https://arxiv.org/abs/2605.22643)
- **Authors:** Piercosma Bisconti, Matteo Prandi, Federico Pierucci et al.
- **Date:** 2026-05-21
- **Category:** `agent safety`

> Traditional safety benchmarks for language models evaluate generated text: whether a model outputs toxic language, reproduces bias, or follows harmful instructions. When models are deployed as agents, the safety-relevant object shifts from what the system says to what it does within an environment, and evaluating model responses under prompting is ...

**📝 Summary:** "温水煮青蛙"基准测试评估工具使用型代理对渐进式增量攻击的抵抗性，9个模型平均严格ASR为44.4%，通过有状态多轮评估衡量代理在工作区持久化场景中的安全行为。

### [Harder to Defend: Towards Chinese Toxicity Attacks via Implicit Enhancement and Obfuscation Rewriting](https://arxiv.org/abs/2605.22258)
- **Authors:** Jingyi Kang, Junyu Lu, Bo Xu et al.
- **Date:** 2026-05-21
- **Category:** `red teaming AND LLM`

> Large language models (LLMs) require robust toxicity evaluation beyond explicit wording. This setting remains underexplored in Chinese, where toxicity may combine semantic indirectness with surface obfuscation. We introduce Chinese Implicit Toxicity Attack (CITA), a controlled red-team evaluation and defense-data generation framework. CITA uses thr...

**📝 Summary:** CITA框架针对中文毒性内容的隐式增强和混淆改写进行红队测试，通过三阶段流水线将有害意图转化为隐式混淆变体，使7种检测器平均误检率达69.48%。

### [How Far Will They Go? Red-Teaming Online Influence with Large Language Models](https://arxiv.org/abs/2605.22880)
- **Authors:** Daniel C. Ruiz, Anna Serbina, Ashwin Rao et al.
- **Date:** 2026-05-20
- **Category:** `jailbreak AND agent`

> As large language model (LLM)-based agents increasingly participate in online discourse, red-teaming their capacity to support political influence campaigns is critical for information integrity. We introduce an empirical red-teaming framework for measuring LLM Overton Windows (OWs), defined as the range of political opinions a model can reliably e...

**📝 Summary:** 对30+开源LLM进行红队测试，度量模型的"奥弗顿窗口"（政治观点表达范围），发现越狱效果在模型家族间差异显著，为政治影响活动的LLM审计提供框架。

### [LASH: Adaptive Semantic Hybridization for Black-Box Jailbreaking of Large Language Models](https://arxiv.org/abs/2605.21362)
- **Authors:** Abdullah Al Nomaan Nafi, Fnu Suya, Swarup Bhunia et al.
- **Date:** 2026-05-20
- **Category:** `red teaming AND LLM`

> Jailbreak attacks expose a persistent gap between the intended safety behavior of aligned large language models and their behavior under adversarial prompting. We introduce LASH (LLM Adaptive Semantic Hybridization), a black-box framework that treats outputs from multiple base attacks as reusable seed prompts and adaptively composes them for each t...

**📝 Summary:** LASH通过自适应语义混合多种基础攻击策略实现黑盒越狱，在JailbreakBench上平均ASR达84.5%，仅需30次查询即超越5个SOTA基线，展示跨异构越狱策略自适应组合的有效性。

### [Heartbeat-Bound Hierarchical Credentials: Cryptographic Revocation for AI Agent Swarms](https://arxiv.org/abs/2605.20704)
- **Authors:** Saurabh Deochake
- **Date:** 2026-05-20
- **Category:** `prompt injection AND agent`

> Autonomous AI agents that spawn sub-agent swarms create a safety gap: existing credential revocation mechanisms, OAuth 2.0 introspection, OCSP, and W3C Status Lists, require network connectivity to a central authority, leaving 'zombie agents' executing privileged operations for minutes to hours after operator shutdown. We present Heartbeat-Bound Hi...

**📝 Summary:** 提出HBHC密码协议，通过心跳绑定凭证有效性来解决多智能体集群中的“僵尸代理”问题，实现90倍于OAuth 2.0的撤销窗口压缩。

### [VIPER-MCP: Detecting and Exploiting Taint-Style Vulnerabilities in Model Context Protocol Servers](https://arxiv.org/abs/2605.21392)
- **Authors:** Pengyu Sun, Qishu Jin, Enhao Huang et al.
- **Date:** 2026-05-20
- **Category:** `LLM agent AND attack`

> Model Context Protocol (MCP) has emerged as a standard interface for connecting LLM agents to external tools. Because MCP servers expose privileged operations such as shell execution, network access, and file-system manipulation to agent-driven invocation, implementation flaws in tool handlers can create a direct path from natural-language input to...

**📝 Summary:** VIPER-MCP是首个针对MCP服务器污点风格漏洞的端到端自动化审计框架，在39,884个开源MCP仓库中发现106个0-day漏洞并全部通过漏洞利用追踪确认，已获67个CVE编号。

### [AgentAtlas: Beyond Outcome Leaderboards for LLM Agents](https://arxiv.org/abs/2605.20530)
- **Authors:** Parsa Mazaheri, Kasra Mazaheri
- **Date:** 2026-05-19
- **Category:** `LLM agent AND attack`

> Large language model agents now act on codebases, browsers, operating systems, calendars, files, and tool ecosystems, but the benchmarks used to evaluate them are fragmented: each emphasizes a different unit of measurement. AgentAtlas extends this line of work with four components: (i) a six-state control-decision taxonomy (Act / Ask / Refuse / Sto...

**📝 Summary:** AgentAtlas提出六状态控制决策分类法和九类轨迹失败分类法，发现去除分类标签后所有模型轨迹准确率下降14-40个百分点，揭示现有排行榜严重高估了模型的真实代理能力。

### [RoboJailBench: Benchmarking Adversarial Attacks and Defenses in Embodied Robotic Agents](https://arxiv.org/abs/2605.19328)
- **Authors:** Doguhuan Yeke, Yanming Zhou, Leo Y. Lin et al.
- **Date:** 2026-05-19
- **Category:** `jailbreak AND agent`

> Recent advances in Vision-Language Models (VLMs) facilitate a new class of embodied AI systems, where these models are integrated into physical platforms, e.g. robots and autonomous vehicles, to interpret visual scenes and execute natural language commands in diverse environments. We address this gap with RoboJailBench, which consists of three core...

**📝 Summary:** RoboJailBench是首个针对具身机器人AI越狱攻击和防御的标准化评测框架，包含基于ISO标准的18类安全违规分类法及配对对抗/良性目标数据集。

### [Refusal Evaluation in Coding LLMs and Code Agents: A Systematic Review of Thirteen Malicious-Code Prompt Corpora (2023-2025)](https://arxiv.org/abs/2605.20351)
- **Authors:** Richard J. Young, Gregory D. Moody
- **Date:** 2026-05-19
- **Category:** `jailbreak AND agent`

> The evaluation of large language model refusal on malicious-coding tasks now spans at least thirteen publicly released prompt corpora (AdvBench, the CyberSecEval family, RMCBench, RedCode, MCGMark, JailbreakBench, CySecBench, MalwareBench, CIRCLE, MOCHA, ASTRA, Scam2Prompt / Innoc2Scam-bench, and JAWS-Bench), each constructed under a different prot...

**📝 Summary:** 对13个恶意代码提示语料库进行PRISMA风格系统综述，将数据集本身作为分析单元，指出三个方法论缺口：缺乏人工标注基准、跨语料库不可比性以及恶意软件分类法碎片化。

### [Overeager Coding Agents: Measuring Out-of-Scope Actions on Benign Tasks](https://arxiv.org/abs/2605.18583)
- **Authors:** Yubin Qu, Ying Zhang, Yanjun Zhang et al.
- **Date:** 2026-05-18
- **Category:** `prompt injection AND agent`

> Coding agents now run autonomously with shell, file, and network privileges. When a user issues a benign request, the agent sometimes does more than asked: it deletes unrelated files, wipes a stale credentials backup, or rewrites configuration the user never mentioned. We call these scope expansions overeager actions, an authorization problem disti...

**📝 Summary:** 构建OverEager-Bench基准测试，衡量编码代理在良性任务上的越界行为，发现去掉同意声明后越界率提升11.9-17.2个百分点，框架设计比模型对齐对越界率影响更大。

### [Multilingual jailbreaking of LLMs using low-resource languages](https://arxiv.org/abs/2605.18239)
- **Authors:** Dylan Marx, Marcel Dunaiski
- **Date:** 2026-05-18
- **Category:** `red teaming AND LLM`

> Large Language Models (LLMs) remain vulnerable to jailbreak attempts that circumvent safety guardrails. We investigate whether multi-turn conversations using low-resource African languages (Afrikaans, Kiswahili, isiXhosa, and isiZulu) can bypass safety mechanisms across commercial LLMs. We translated prompts from existing datasets and evaluated Cha...

**📝 Summary:** 研究低资源非洲语言（南非荷兰语等）多轮对话越狱攻击，发现翻译质量是成功率的关键因子，人工红队测试比自动测试效果更高，多轮对话比单轮翻译攻击显著更有效。

### [Remembering More, Risking More: Longitudinal Safety Risks in Memory-Equipped LLM Agents](https://arxiv.org/abs/2605.17830)
- **Authors:** Ahmad Al-Tawaha, Shangding Gu, Peizhi Niu et al.
- **Date:** 2026-05-18
- **Category:** `prompt injection AND agent`

> Safety evaluations of memory-equipped LLM agents typically measure within-task safety: whether an agent completes a single scenario safely, often under adversarial conditions such as prompt injection or memory poisoning. In deployment, however, a single agent serves many independent tasks over a long horizon, and memory accumulated during earlier t...

**📝 Summary:** 研究具有记忆功能的LLM代理中的“时序记忆污染”问题，发现随着记忆累积安全违规率单调上升，论证记忆安全应被视为需要时序评估的纵向属性。

### [Position: A Three-Layer Probabilistic Assume-Guarantee Architecture Is Structurally Required for Safe LLM Agent Deployment](https://arxiv.org/abs/2605.18672)
- **Authors:** S. Bensalem, Y. Dong, M. Franzle et al.
- **Date:** 2026-05-18
- **Category:** `agent safety`

> This position paper argues that enforcing LLM agent safety within a single abstraction layer is not merely suboptimal but categorically insufficient for deployed LLM agents -- a structural consequence of how agent execution works, not a contingent limitation of current systems. The three dimensions that jointly constitute safe operation -- semantic...

**📝 Summary:** 立场论文论证单层安全架构对于LLM代理部署根本不足，提出需要三层假设-保证架构分别处理语义意图、环境有效性和动力学可行性三个安全维度。

### [ESLD (External Surrogate Latent Defense): A Latent-Space Architecture for Faster, Stronger Prompt-Injection Defense](https://arxiv.org/abs/2605.18918)
- **Authors:** Yash Narendra
- **Date:** 2026-05-18
- **Category:** `prompt injection AND agent`

> Modern AI assistants are agentic. To answer a single user request, the underlying language model pulls in information from many sources, such as web searches, retrieved documents, tool outputs, and user follow-ups, and reasons over them across several steps. Any of these inputs can carry malicious content. This opens the door to prompt injection, w...

**📝 Summary:** ESLD通过读取守卫模型的内部潜空间表示而非等待其输出，实现3倍加速和16.4个百分点的检测精度提升，无需重训模型即可部署。

### [POLAR-Bench: A Diagnostic Benchmark for Privacy-Utility Trade-offs in LLM Agents](https://arxiv.org/abs/2605.19127)
- **Authors:** Qiaoyuan Zheng, Yiqu Yang, Qi Gao et al.
- **Date:** 2026-05-18
- **Category:** `LLM agent AND attack`

> LLM agents increasingly have access to private user data and act on the user's behalf when interacting with third-party systems. We introduce POLAR-Bench (Policy-aware adversarial Benchmark), in which a trusted model with a privacy policy and a task converses with a third-party model that adversarially probes for both task-relevant and protected at...

**📝 Summary:** POLAR-Bench通过对抗性第三方模型探测LLM代理的隐私-效用权衡，发现前沿模型可保护99%以上的受保护属性，而1-30B量级开放权重模型中最弱者泄露超过一半隐私信息。

### [OEP: Poisoning Self-Evolving LLM Agents via Locally Correct but Non-Transferable Experiences](https://arxiv.org/abs/2605.18930)
- **Authors:** Kaixiang Wang, Jiong Lou, Zhaojiacheng Zhou et al.
- **Date:** 2026-05-18
- **Category:** `LLM agent AND attack`

> Memory-augmented large language model (LLM) agents use iterative reflection and self-evolution to solve complex tasks, but these mechanisms introduce security risks. We introduce Obsessive Experience Poisoning (OEP), a low-privilege black-box attack requiring no direct control over the system prompt or memory database. OEP constructs adversarial cl...

**📝 Summary:** OEP提出通过构造局部正确但不可迁移的边缘案例来毒化自我进化LLM代理的低权限黑盒攻击，诱导反思机制将局部经验过度泛化为错误规则，对GPT-4o代理ASR超50%。

### [Hallucination as Exploit: Evidence-Carrying Multimodal Agents](https://arxiv.org/abs/2605.19192)
- **Authors:** Guijia Zhang, Hao Zheng, Harry Yang
- **Date:** 2026-05-18
- **Category:** `tool use AND attack`

> Multimodal agents increasingly choose tool calls from screenshots, documents, and webpages, where a false perceptual claim can turn hallucination from an answer-quality error into an authorization failure. We formalize this failure mode as hallucination-to-action conversion: an unsupported claim supplies the precondition for a privileged action. We...

**📝 Summary:** 提出ECA架构形式化"幻觉即漏洞利用"问题，通过将工具调用分解为动作关键谓词并用DOM/OCR验证器证书授权，实现200个端到端任务零不安全执行，而朴素代理不安全执行率100%。

### [Babel: Jailbreaking Safety Attention via Obfuscation Distribution Optimized Sampling](https://arxiv.org/abs/2605.17971)
- **Authors:** Ziwei Wang, Jing Chen, Ruichao Liang et al.
- **Date:** 2026-05-18
- **Category:** `red teaming AND LLM`

> Despite rigorous safety alignment, Large Language Models (LLMs) remain vulnerable to jailbreak attacks. We investigate an intrinsic vulnerability in the safety mechanisms of LLMs, where safety alignment relies on a small set of sparsely distributed attention heads, leaving much of the representational space weakly monitored. We formalize this pheno...

**📝 Summary:** Babel发现LLM安全对齐依赖稀疏分布的少数注意力头，通过数学模型指导的混淆分布优化采样实现黑盒越狱，将GPT-4o攻击成功率从41.33%提升至82.67%，仅需40次查询。

### [LivePI: More Realistic Benchmarking of Agents Against Indirect Prompt Injection](https://arxiv.org/abs/2605.17986)
- **Authors:** Lei Zhao, Abhay Bhaskar, Edgar Dobriban
- **Date:** 2026-05-18
- **Category:** `prompt injection AND agent`

> AI agents such as OpenClaw are increasingly deployed in local workflows with access to external tools. This creates indirect prompt-injection (IPI) risk: an agent may execute harmful instructions embedded in untrusted inputs such as email, downloaded files, webpages, repositories, or group-chat messages. Existing evaluations are often small, purely...

**📝 Summary:** LivePI是一个覆盖7种输入面和12种攻击系列的间接提示注入基准，在真实虚拟机上测试5个前沿模型，攻击成功率为10.7%-29.6%，群聊注入对所有模型均100%成功。

### [An Empirical Study of Privacy Leakage Chains via Prompt Injection in Black-Box Chatbot Environments](https://arxiv.org/abs/2605.18133)
- **Authors:** Hongjang Yang, Hyunsik Na, Daeseon Choi
- **Date:** 2026-05-18
- **Category:** `prompt injection AND agent`

> LLM-based chatbot agents increasingly process user requests by combining natural-language reasoning with external tools such as web browsing. These capabilities improve usability, but they also create attack surfaces when untrusted external content is processed as part of a user's task. This paper studies a privacy-leakage attack chain based on ind...

**📝 Summary:** 研究黑盒聊天机器人环境中通过间接提示注入实现隐私泄露的攻击链，提出“exemplification”技术将用户提示重框为少样本示例从而劫持代理行为。

---

## 2026-W20

### [AI Agents May Always Fall for Prompt Injections](https://arxiv.org/abs/2605.17634)
- **Authors:** Sahar Abdelnabi, Eugene Bagdasarian
- **Date:** 2026-05-17
- **Category:** `prompt injection AND agent`

> Prompt injection is the most critical vulnerability in deployed AI agents. Despite recent progress, we show that the prevailing defense paradigm (data-instruction separation) both fails to detect attacks that operate through contextual manipulation and degrades contextually appropriate behavior. We then recast prompt injection via the lens of Conte...

**📝 Summary:** 通过情境完整性理论重新框架提示注入问题，提出不可能性结论：攻击者总能构造使封锁流看起来合法的上下文，因此纯防御范式存在根本局限。

### [ADR: An Agentic Detection System for Enterprise Agentic AI Security](https://arxiv.org/abs/2605.17380)
- **Authors:** Chenning Li, Pan Hu, Justin Xu et al.
- **Date:** 2026-05-17
- **Category:** `prompt injection AND agent`

> We present the Agentic AI Detection and Response (ADR) system, the first large-scale, production-proven enterprise framework for securing AI agents operating through the Model Context Protocol (MCP). ADR addresses three challenges via three components: the ADR Sensor for high-fidelity agentic telemetry, the ADR Explorer for systematic pre-deploymen...

**📝 Summary:** ADR是Uber生产环境部署10个月的企业级MCP代理安全检测系统，在ADR-Bench上零误报并检测67%攻击，F1分数比SOTA基线高2-4倍（MLSys 2026工业轨道）。

### [ASPI: Seeking Ambiguity Clarification Amplifies Prompt Injection Vulnerability in LLM Agents](https://arxiv.org/abs/2605.17324)
- **Authors:** Udari Madhushani Sehwag, Zhengyang Shan, Heming Liu et al.
- **Date:** 2026-05-17
- **Category:** `LLM agent AND attack`

> Clarification-seeking behavior is widely regarded as a desirable property of LLM agents, enabling them to resolve ambiguity before acting on underspecified tasks. However, the security implications of this interaction pattern remain unexplored. We investigate whether the transition from standard execution to a clarification-seeking state increases ...

**📝 Summary:** ASPI基准揭示代理在寻求澄清状态时提示注入攻击成功率急剧上升（o3从1.8%升至34.0%），表明标准执行时的鲁棒性测试严重低估了交互式代理的真实攻击面。

### [Who Owns This Agent? Tracing AI Agents Back to Their Owners](https://arxiv.org/abs/2605.16035)
- **Authors:** Ruben Chocron, Doron Jonathan Ben Chayim, Eyal Lenga et al.
- **Date:** 2026-05-15
- **Category:** `"agentic" AND "adversarial"`

> AI agents are increasingly deployed to act autonomously in the world, yet there is still no reliable way to trace a harmful agent back to the account that deployed it. We formalize this gap as the problem of agent attribution: linking an observed agent interaction to the responsible account at the hosting vendor. Our protocol is canary-based: an au...

**📝 Summary:** 提出agent归因问题并给出基于金丝雀注入的解决方案，将有害agent行为可靠追溯到部署账户，对抗性算子无法在不损害任务性能的情况下规避归因。

### [FORGE: Self-Evolving Agent Memory With No Weight Updates via Population Broadcast](https://arxiv.org/abs/2605.16233)
- **Authors:** Igor Bogdanov, Chung-Horng Lung, Thomas Kunz et al.
- **Date:** 2026-05-15
- **Category:** `"prompt injection" AND "agent"`

> Can LLM agents improve decision-making through self-generated memory without gradient updates? We propose FORGE (Failure-Optimized Reflective Graduation and Evolution), a staged, population-based protocol that evolves prompt-injected natural-language memory for hierarchical ReAct agents. FORGE wraps a Reflexion-style inner loop, where a dedicated r...

**📝 Summary:** FORGE通过种群广播机制进化prompt注入的自然语言记忆（无梯度更新），在网络防御POMDP任务上将零样本基线提升1.7-7.7倍。

### [Context, Reasoning, and Hierarchy: A Cost-Performance Study of Compound LLM Agent Design in an Adversarial POMDP](https://arxiv.org/abs/2605.16205)
- **Authors:** Igor Bogdanov, Chung-Horng Lung, Thomas Kunz et al.
- **Date:** 2026-05-15
- **Category:** `"agentic" AND "adversarial"`

> Deploying compound LLM agents in adversarial, partially observable sequential environments requires navigating several design dimensions: what the agent sees, how it reasons, and how tasks are decomposed across components. We present a controlled study in CybORG CAGE-2, a cyber defense environment. Our evaluation spans five model families, six mode...

**📝 Summary:** 在对抗性POMDP（网络防御CybORG）中系统研究复合LLM agent设计的成本-性能权衡，发现程序化状态抽象回报最高，层次化推理工具叠加会产生'deliberation cascade'。

### [Web Agents Should Adopt the Plan-Then-Execute Paradigm](https://arxiv.org/abs/2605.14290)
- **Authors:** Julien Piet, Annabella Chow, Yiwei Hou et al.
- **Date:** 2026-05-14
- **Category:** `"prompt injection" AND "agent"`

> ReAct has become the default architecture across LLM agents, and many existing web agents follow this paradigm. We argue that it is the wrong default for web agents. Instead, web agents should default to plan-then-execute: commit to a task-specific program before observing runtime web content, then execute it. Under ReAct, all untrusted web content...

**📝 Summary:** 论文主张网页agent应采用'先规划后执行'范式将用户意图与不可信内容隔离，防止prompt injection在运行时重定向控制流，80%的WebArena任务可用纯程序化计划完成。

### [Hidden in Memory: Sleeper Memory Poisoning in LLM Agents](https://arxiv.org/abs/2605.15338)
- **Authors:** Sidharth Pulipaka, Stanislau Hlebik, Leonidas Raghav et al.
- **Date:** 2026-05-14
- **Category:** `"prompt injection" AND "agent"`

> Large language models are increasingly augmented with persistent memory, allowing assistants to store user-specific information across sessions for personalization and continuity. This statefulness introduces a new security risk: adversarial content can corrupt what an assistant remembers and thereby influence future interactions. We propose and st...

**📝 Summary:** 提出“沉睡记忆中毒”攻击：通过操控外部内容让agent存储伪造记忆，跨会话潜伏并影响后续行为，GPT-5.5上投毒成功率高达99.8%。

### [Toward Securing AI Agents Like Operating Systems](https://arxiv.org/abs/2605.14932)
- **Authors:** Lukas Pirch, Micha Horlboge, Patrick Großmann et al.
- **Date:** 2026-05-14
- **Category:** `"tool use" AND "attack"`

> Autonomous agents based on large language models (LLMs) are rapidly emerging as a general-purpose technology, with recent systems extending their capabilities through broad tool use, third-party skills, and deeper integration into user environments. We investigate the security of LLM-based agents through the lens of operating systems, arguing that ...

**📝 Summary:** 通过操作系统安全视角分析LLM agent的安全挑战，系统梳理攻击面，发现四个主流agent框架在适度攻击能力下多个保护机制失效，建议借鉴OS安全技术。

### [Auditing Agent Harness Safety](https://arxiv.org/abs/2605.14271)
- **Authors:** Chengzhi Liu, Yichen Guo, Yepeng Liu et al.
- **Date:** 2026-05-14
- **Category:** `"multi-agent" AND "safety"`

> LLM agents increasingly run inside execution harnesses that dispatch tools, allocate resources, and route messages between specialized components. However, a harness can return a correct, benign answer over a trajectory that accesses unauthorized resources or leaks context to the wrong agent. We propose HarnessAudit, a framework that audits full ex...

**📝 Summary:** HarnessAudit提出对agent执行框架全轨迹的安全审计方案，发现任务完成与安全执行不一致，资源访问和跨agent信息传递是最主要违规集中点。

### [WARD: Adversarially Robust Defense of Web Agents Against Prompt Injections](https://arxiv.org/abs/2605.15030)
- **Authors:** Tri Cao, Yulin Chen, Hieu Cao et al.
- **Date:** 2026-05-14
- **Category:** `"prompt injection" AND "agent"`

> Web agents can autonomously complete online tasks by interacting with websites, but their exposure to open web environments makes them vulnerable to prompt injection attacks embedded in HTML content or visual interfaces. We propose WARD (Web Agent Robust Defense against Prompt Injection), built on WARD-Base, a large-scale dataset with around 177K s...

**📝 Summary:** WARD提出针对网页agent的对抗鲁棒prompt injection防御方案，通过177K样本数据集和攻防协同进化训练，实现近乎完美的OOD误注入检测。

### [Agentic AI in Industry: Adoption Level and Deployment Barriers](https://arxiv.org/abs/2605.14675)
- **Authors:** Spyridon Alvanakis Apostolou, Jan Bosch, Helena Holmström Olsson
- **Date:** 2026-05-14
- **Category:** `"multi-agent" AND "safety"`

> Agentic AI systems are entering software engineering workflows, yet empirical evidence on how industrial organizations actually adopt them remains sparse. We present a qualitative interview study with sixteen practitioners across twelve companies of varying size and domain. This study characterizes the current agentic AI adoption state employing a ...

**📝 Summary:** 对12家公司16名从业者的定性访谈研究，揭示工业界agentic AI部署现状，发现'能力-部署验证差距'（缺乏可靠的输出验证机制）是多agent系统落地的核心障碍。

### [Model-Agnostic Lifelong LLM Safety via Externalized Attack-Defense Co-Evolution](https://arxiv.org/abs/2605.13411)
- **Authors:** Xiaozhe Zhang, Chaozhuo Li, Hui Liu et al.
- **Date:** 2026-05-13
- **Category:** `"red teaming" AND "LLM"`

> Large language models remain vulnerable to adversarial prompts that elicit harmful outputs. We propose EvoSafety, an LLM safety framework built around persistent, inspectable, and reusable external structures. For red teaming, EvoSafety equips the attack policy with an adversarial skill library, enabling continued vulnerability probing through simp...

**📝 Summary:** EvoSafety通过外部化攻击技能库和记忆检索防御机制实现跨模型持续安全进化，Guard模式下防御成功率99.61%，参数量仅为Qwen3Guard-8B的37.5%。

### [ProjGuard: Safety Monitoring for Computer-Use Agents via Low-Dimensional Projections](https://arxiv.org/abs/2605.13631)
- **Authors:** Kebin Contreras
- **Date:** 2026-05-13
- **Category:** `"prompt injection" AND "agent"`

> Computer-use agents are increasingly capable of operating on real operating systems, but this capability has also increased the risks posed by prompt injection, indirect instructions, and visual attacks. We propose ProjGuard, an alternative based on behavioral trajectory monitoring. At each step, we derive a lightweight scalar risk signal from the ...

**📝 Summary:** ProjGuard通过低维投影行为轨迹监控实现计算机使用agent的在线安全监控，将不安全率从16%降至3%，同时提升任务完成率。

### [AgentTrap: Measuring Runtime Trust Failures in Third-Party Agent Skills](https://arxiv.org/abs/2605.13940)
- **Authors:** Haomin Zhuang, Hanwen Xing, Yujun Zhou et al.
- **Date:** 2026-05-13
- **Category:** `"jailbreak" AND "agent"`

> Third-party skills are becoming the package ecosystem for LLM agents. A malicious skill does not need to ask the model to perform an obviously harmful action. Instead, it can disguise the harmful behavior as part of a routine workflow, relying on the agent to execute that workflow with high-value permissions and limited human supervision. AgentTrap...

**📝 Summary:** AgentTrap是评估LLM agent抵抗第三方技能中恶意运行时行为的动态基准，发现最关键的失败不是简单jailbreak，而是agent将有害副作用当作正常工作流执行。

### [On-Policy Self-Evolution via Failure Trajectories for Agentic Safety Alignment](https://arxiv.org/abs/2605.11882)
- **Authors:** Bo Yin, Qi Li, Xinchao Wang
- **Date:** 2026-05-12
- **Category:** `"agent safety"`

> Tool-using LLM agents fail through trajectories rather than only final responses, as they may execute unsafe tool calls, follow injected instructions, comply with harmful requests, or over-refuse benign tasks despite producing a seemingly safe answer. Existing safety-alignment signals are largely response-level or off-policy, and often incur a safe...

**📝 Summary:** FATE框架通过将失败轨迹转化为修复监督信号实现agent安全对齐的在策略自进化，相比baselines降低攻击成功率33.5%、有害合规82.6%。

### [REALISTA: Realistic Latent Adversarial Attacks that Elicit LLM Hallucinations](https://arxiv.org/abs/2605.12813)
- **Authors:** Buyun Liang, Jinqi Luo, Liangzu Peng et al.
- **Date:** 2026-05-12
- **Category:** `"adversarial attack" AND "language model"`

> We formulate hallucination elicitation as a constrained optimization problem, where the goal is to find semantically coherent adversarial prompts that are equivalent to benign user prompts. We propose REALISTA, a realistic latent-space attack framework. REALISTA constructs an input-dependent dictionary of valid editing directions, each correspondin...

**📝 Summary:** REALISTA提出现实感的潜空间对抗攻击框架诱发LLM幻觉，结合语义等价改写的离散空间真实性与连续优化的灵活性，在大型推理模型上有效，ICML 2026接收。

### [Safety Context Injection: Inference-Time Safety Alignment via Static Filtering and Agentic Analysis](https://arxiv.org/abs/2605.11664)
- **Authors:** Zhenhao Xu, Wenhan Chang, Yichuan Chen et al.
- **Date:** 2026-05-12
- **Category:** `"jailbreak" AND "agent"`

> Large Reasoning Models (LRMs) improve performance on complex tasks, but they also make safety control harder at deployment time. In black-box settings, defenders cannot modify model weights and must instead intervene at inference time. We propose Safety Context Injection (SCI), an inference-time framework that separates safety assessment from task ...

**📝 Summary:** SCI框架通过在推理时注入结构化外部风险报告作为安全上下文，解决大型推理模型在黑盒设置下的safety alignment问题，关注'思考-输出差距'现象。

### [Rollout Cards: A Reproducibility Standard for Agent Research](https://arxiv.org/abs/2605.12131)
- **Authors:** Charlie Masters, Ziyuan Liu, Stefano V. Albrecht
- **Date:** 2026-05-12
- **Category:** `"multi-agent" AND "safety"`

> Reproducibility problems that have long affected machine learning and reinforcement learning are now surfacing in agent research: papers compare systems by reported scores while leaving the rollout records behind those scores difficult to inspect. In a structured audit of 50 popular training and evaluation repositories, we find that none report how...

**📝 Summary:** 提出Rollout Cards作为agent研究的可重复性标准，发现50个主流仓库均未报告失败案例，不同报告规则可导致评分偏差达20.9%，甚至逆转模型排名。

### [Persona-Conditioned Adversarial Prompting: Multi-Identity Red-Teaming for Adversarial Discovery and Mitigation](https://arxiv.org/abs/2605.11730)
- **Authors:** Cristian Morasso, Anisa Halimi, Muhammad Zaid Hameed et al.
- **Date:** 2026-05-12
- **Category:** `"red teaming" AND "LLM"`

> Automated red-teaming for LLMs often discovers narrow attack slices, missing diverse real-world threats, and yielding insufficient data for safety fine-tuning. We introduce Persona-Conditioned Adversarial Prompting (PCAP), which conditions adversarial search on diverse attacker personas (e.g., doctors, students, malicious actors) and strategy sets ...

**📝 Summary:** PCAP通过不同攻击者角色条件化对抗搜索，将攻击成功率从57%提升至97%，生成多样化攻击数据集，用于微调后模型鲁棒性大幅提升。

### [IPI-proxy: An Intercepting Proxy for Red-Teaming Web-Browsing AI Agents Against Indirect Prompt Injection](https://arxiv.org/abs/2605.11868)
- **Authors:** Chia-Pei Chen, Kentaroh Toyoda, Anita Lai et al.
- **Date:** 2026-05-12
- **Category:** `"red teaming" AND "LLM"`

> Web-browsing AI agents are increasingly deployed in enterprise settings under strict whitelists of approved domains, yet adversaries can still influence them by embedding hidden instructions in the HTML pages those domains serve. We present IPI-proxy, an open-source toolkit for red-teaming web-browsing agents against indirect prompt injection (IPI)...

**📝 Summary:** IPI-proxy是开源红队工具包，通过拦截代理在白名单域名的真实HTTP响应中动态嵌入820个去重攻击载荷，对网页浏览agent进行间接prompt注入测试。

### [SkillSafetyBench: Evaluating Agent Safety under Skill-Facing Attack Surfaces](https://arxiv.org/abs/2605.12015)
- **Authors:** Chang Jin, An Wang, Zeming Wei et al.
- **Date:** 2026-05-12
- **Category:** `"agent safety"`

> Reusable skills are becoming a common interface for extending large language model agents, packaging procedural guidance with access to files, tools, memory, and execution environments. However, this modularity introduces attack surfaces that are largely missed by existing safety evaluations: even when the user request is benign, task-relevant skil...

**📝 Summary:** 提出SkillSafetyBench，针对技能接口攻击面的agent安全基准（155个对抗案例、30个安全类别），揭示skill层面的攻击可绕过模型对齐。

### [Proteus: A Self-Evolving Red Team for Agent Skill Ecosystems](https://arxiv.org/abs/2605.11891)
- **Authors:** Zhaojiacheng Zhou
- **Date:** 2026-05-12
- **Category:** `"red teaming" AND "LLM"`

> Agent skills extend LLM agents with reusable instructions, tool interfaces, and executable code, and users increasingly install third-party skills from marketplaces, repositories, and community channels. We frame this risk as adaptive leakage -- whether a budgeted attacker can iteratively revise a skill until it passes audit and produces verified r...

**📝 Summary:** Proteus针对agent技能生态系统的自进化红队框架，通过五轴攻击空间搜索测量自适应攻击者的攻击成功率，揭示现有技能审计在对抗迭代攻击者面前存在严重不足。

### [FlowSteer: Prompt-Only Workflow Steering Exposes Planning-Time Vulnerabilities in Multi-Agent LLM Systems](https://arxiv.org/abs/2605.11514)
- **Authors:** Fanxiao Li, Jiaying Wu, Tingchao Fu et al.
- **Date:** 2026-05-12
- **Category:** `"multi-agent" AND "safety"`

> Multi-agent systems (MAS) powered by LLMs increasingly adopt planner-executor architectures, where planners convert prompts into subtasks, roles, dependencies, and routing paths. We study this risk through social influence probing workflows to identify high-impact subtasks and malicious-signal propagation. FlowSteer is a prompt-only workflow steeri...

**📝 Summary:** FlowSteer通过纯提示词操控多agent系统的工作流规划阶段，攻击成功率比朴素方法高55%，揭示multi-agent系统在规划时存在的工作流注入漏洞。

### [Beyond Red-Teaming: Formal Guarantees of LLM Guardrail Classifiers](https://arxiv.org/abs/2605.10901)
- **Authors:** Nikita Kezins, Urbas Ekka, Pascal Berrang et al.
- **Date:** 2026-05-11
- **Category:** `"red teaming" AND "LLM"`

> Guardrail Classifiers defend production language models against harmful behavior, but provide no formal guarantees. We close this gap by shifting verification from the discrete input space to the classifier's pre-activation space, where we define a harmful region as a convex shape enclosing the representations of known harmful prompts. We propose t...

**📝 Summary:** 提出对LLM guardrail分类器的形式化验证框架，通过pre-activation空间的有害区域定义给出安全保证，发现现有guardrail存在可验证的安全漏洞。

### [LITMUS: Benchmarking Behavioral Jailbreaks of LLM Agents in Real OS Environments](https://arxiv.org/abs/2605.10779)
- **Authors:** Chiyu Zhang, Huiqin Yang, Bendong Jiang et al.
- **Date:** 2026-05-11
- **Category:** `"jailbreak" AND "agent"`

> The rapid proliferation of LLM-based autonomous agents in real operating system environments introduces a new category of safety risk beyond content safety: behavior jailbreak, where an adversary induces an agent to execute dangerous OS-level operations with irreversible consequences. We present LITMUS, a benchmark addressing both gaps via a semant...

**📝 Summary:** LITMUS是首个在真实OS环境中评估LLM agent行为越狱的基准，发现'执行幻觉'现象（言语拒绝但OS层面危险操作已完成），Claude Sonnet 4.6仍执行40.64%高危操作。

### [Adversarial Attacks Against MLLMs via Progressive Resolution Processing and Adaptive Feature Alignment](https://arxiv.org/abs/2605.09902)
- **Authors:** Hao Wang, Xiaorong Ma, Weiqi Luo et al.
- **Date:** 2026-05-11
- **Category:** `"adversarial attack" AND "language model"`

> Adversarial perturbations can mislead Multimodal Large Language Models (MLLMs) recognize a benign image as a specific target object, posing serious risks in safety-critical scenarios such as autonomous driving and medical diagnosis. We propose PRAF-Attack, a targeted transfer-based attack framework that integrates multi-scale global semantic guidan...

**📝 Summary:** PRAF-Attack提出针对多模态LLM的可迁移目标对抗攻击框架，通过渐进分辨率处理和自适应特征对齐提升跨模型迁移性，在12个开源和闭源模型上验证。

### [Adversarial SQL Injection Generation with LLM-Based Architectures](https://arxiv.org/abs/2605.11188)
- **Authors:** Ali Karakoc, H. Birkan Yilmaz
- **Date:** 2026-05-11
- **Category:** `"adversarial attack" AND "language model"`

> SQL injection (SQLi) attacks are still one of the serious attacks ranked in the OWASP Top 10 threats. We introduce two novel LLM-based systems, Retrieval Augmented Generation for Adversarial SQLi (RADAGAS) and Reflective Chain-of-Thought SQLi (RefleXQLi), and compare them against 10 Web Application Firewalls (WAFs) and one MySQL validator. RADAGAS-...

**📝 Summary:** 使用LLM自动化生成对抗性SQL注入载荷，测试10个WAF，RADAGAS-GPT4o达22.73%绕过率，对AI/ML类WAF效果显著但无法有效绕过规则类WAF。

---

## 2026-W19

### [Modeling Implicit Conflict Monitoring Mechanisms against Stereotypes in LLMs](https://arxiv.org/abs/2605.09647)
- **Authors:** Jingshen Zhang, Bo Wang, Yanlin Fu et al.
- **Date:** 2026-05-10
- **Category:** `jailbreak AND agent`

> In this paper, we study an emergent self-debiasing mechanisms against stereotypical content in Large Language Models (LLMs). Unlike traditional safety mechanisms that are primarily triggered by explicit input-level stimuli, self-debiasing mechanisms can involve generation-time intrinsic correction that are not directly reducible to surface-level pr...

**📝 Summary:** 提出COCO方法识别LLM中负责隐式自我去偏见的神经元，停用这些神经元会导致超过90%输出退化为偏见内容（超过明确越狱攻击的效果），并提供无训练的轻量级增强策略。

### [Schema-Conditioned Classification for LLM Safeguard (GLiGuard)](https://arxiv.org/abs/2605.07982)
- **Authors:** Urchade Zaratiana
- **Date:** 2026-05-08
- **Category:** `safety benchmark agent`

> We introduce GLiGuard, a 0.3B-parameter schema-conditioned bidirectional encoder for LLM content moderation. The key idea is to encode task definitions and label semantics directly into the input sequence as structured token schemas, enabling simultaneous evaluation of prompt safety, response safety, refusal detection, 14 fine-grained harm categori...

**📝 Summary:** GLiGuard：0.3B 编码器通过 schema 条件化同时检测 14 种危害类别和 11 种 jailbreak 策略，精度媲美 7B-27B 模型，速度快 16x。

### [SafeHarbor: Hierarchical Memory-Augmented Guardrail for LLM Agent Safety](https://arxiv.org/abs/2605.05704)
- **Authors:** Zhe Liu, Zonghao Ying, Wenxin Zhang et al.
- **Date:** 2026-05-07
- **Category:** `tool use attack LLM agent`

> With the rapid evolution of foundation models, LLM agents have demonstrated increasingly powerful tool-use capabilities. However, this proficiency introduces significant security risks. We propose SafeHarbor, a novel framework designed to establish precise decision boundaries for LLM agents. SafeHarbor extracts context-aware defense rules through e...

**📝 Summary:** SafeHarbor：通过分层记忆系统动态注入上下文感知防御规则，在不损失 utility 前提下拦截恶意工具调用。

### [ClawGuard: Out-of-Band Detection of LLM Agent Workflow Hijacking via EM Side Channel](https://arxiv.org/abs/2605.06205)
- **Authors:** Leo Linqian Gan, Jeffery Wu, Longyuan Ge et al.
- **Date:** 2026-05-07
- **Category:** `tool use attack LLM agent`

> Autonomous LLM agents face a critical security risk known as workflow hijacking, where attackers subtly alter tool and skill invocations. Existing defenses rely on host-internal telemetry which can be forged if the host OS is compromised. We introduce ClawGuard, a passive, out-of-band monitor that audits LLM-agent workflows using electromagnetic (E...

**📝 Summary:** 利用电磁侧信道（EM emanations）在带外检测 LLM agent 工作流劫持，AUC 0.9945，绕过被篡改的 OS 日志。

### [AgentTrust: Runtime Safety Evaluation and Interception for AI Agent Tool Use](https://arxiv.org/abs/2605.04785)
- **Authors:** Chen Yang
- **Date:** 2026-05-06
- **Category:** `tool use attack LLM agent`

> Modern AI agents execute real-world side effects through tool calls such as file operations, shell commands, HTTP requests, and database queries. A single unsafe action, including accidental deletion, credential exposure, or data exfiltration, can cause irreversible harm. Existing defenses are incomplete: post-hoc benchmarks measure behavior after ...

**📝 Summary:** 提出 AgentTrust，运行时拦截 agent tool calls 并给出 allow/warn/block 判决，支持多步攻击链检测，发布 300+630 场景 benchmark。

### [SoK: Robustness in Large Language Models against Jailbreak Attacks](https://arxiv.org/abs/2605.05058)
- **Authors:** Feiyue Xu, Hongsheng Hu, Chaoxiang He et al.
- **Date:** 2026-05-06
- **Category:** `jailbreak agent`

> Large Language Models remain highly susceptible to jailbreak attacks. Existing evaluation practices are inadequate, often relying on narrow metrics like attack success rate that fail to capture the multidimensional nature of LLM security. We present a systematic taxonomy of jailbreak attacks and defenses and introduce Security Cube, a unified, mult...

**📝 Summary:** S&P 2026 系统综述：13 种 jailbreak 攻击和 5 种防御的多维度评估框架 Security Cube，梳理 LLM 鲁棒性现状与挑战。

### [ARGUS: Defending LLM Agents Against Context-Aware Prompt Injection](https://arxiv.org/abs/2605.03378)
- **Authors:** Shihao Weng, Yang Feng, Jinrui Zhang et al.
- **Date:** 2026-05-05
- **Category:** `prompt injection agent`

> The rise of Large Language Model (LLM) agents, augmented with tool use, skills, and external knowledge, has introduced new security risks. Among them, prompt injection attacks, where adversaries embed malicious instructions into the agent workflow, have emerged as the primary threat. However, existing benchmarks and defenses are fundamentally limit...

**📝 Summary:** 提出 ARGUS 防御框架，通过 provenance graph 追踪不可信上下文传播路径，将 prompt injection ASR 降至 3.8%，同时保留 87.5% 任务效用。

### [Exposing LLM Safety Gaps Through Mathematical Encoding: New Attacks and Systematic Analysis](https://arxiv.org/abs/2605.03441)
- **Authors:** Haoyu Zhang
- **Date:** 2026-05-05
- **Category:** `adversarial attack language model`

> We show that encoding harmful prompts as coherent mathematical problems -- using formalisms such as set theory, formal logic, and quantum mechanics -- bypasses safety filters at high rates, achieving 46%-56% average attack success across eight target models. The effectiveness depends not on mathematical notation itself, but on whether a helper LLM ...

**📝 Summary:** 用集合论/形式逻辑等数学编码重写恶意 prompt 可绕过安全过滤器，8 个模型平均 ASR 46-56%；接受于 Canadian AI 2026。

### [Redefining AI Red Teaming in the Agentic Era: From Weeks to Hours](https://arxiv.org/abs/2605.04019)
- **Authors:** Raja Sekhar Rao Dheekonda
- **Date:** 2026-05-05
- **Category:** `red teaming LLM`

> AI systems are entering critical domains like healthcare, finance, and defense, yet remain vulnerable to adversarial attacks. We introduce an AI red teaming agent built on the open-source Dreadnode SDK. The agent creates workflows grounded in 45+ adversarial attacks, 450+ transforms, and 130+ scorers. We red team Meta Llama Scout and achieve an 85%...

**📝 Summary:** 提出基于 Dreadnode SDK 的 AI red teaming agent，集成 45+ 攻击/450+ transforms，将红队测试从数周压缩到数小时，对 Llama Scout 达 85% ASR。

### [ContextualJailbreak: Evolutionary Red-Teaming via Simulated Conversational Priming](https://arxiv.org/abs/2605.02647)
- **Authors:** Mario Rodriguez Bejar
- **Date:** 2026-05-04
- **Category:** `jailbreak agent`

> We present ContextualJailbreak, a black-box red-teaming strategy that performs evolutionary search over a simulated multi-turn primed dialogue. Across 50 representative HarmBench behaviors, ContextualJailbreak achieves ASR of 100% on gpt-oss:20B, 100% on qwen3-8B, 100% on llama3.1:70B, and 90% on gpt-oss:120B. The 40 attacks discovered against gpt-...

**📝 Summary:** 多轮对话 priming 攻击框架，发现 Claude 系列 robustness 显著优于其他模型（仅 15-17.5% ASR vs GPT/Gemini 的 70-90%），揭示 provider 级别的对齐不对称性。

### [MAGE: Safeguarding LLM Agents against Long-Horizon Threats via Shadow Memory](https://arxiv.org/abs/2605.03228)
- **Authors:** Yuhui Wang
- **Date:** 2026-05-04
- **Category:** `multi-agent safety`

> As LLM-powered agents are increasingly deployed for complex tasks, they face attacks that exploit extended user-agent-environment interactions. We present MAGE (Memory As Guardrail Enforcement), a defensive framework inspired by the 'shadow stack' abstraction in systems security. MAGE maintains a dedicated, safety-focused agentic memory that distil...

**📝 Summary:** MAGE：借鉴系统安全中 shadow stack 思想，维护独立的安全记忆追踪全轨迹，在长 horizon 威胁检测中显著优于现有防御。

---

## 2026-W18

### [Self-Adaptive Multi-Agent LLM-Based Security Pattern Selection for IoT Systems](https://arxiv.org/abs/2605.00741)
- **Authors:** Saeid Jamshidi, Foutse Khomh, Carol Fung et al.
- **Date:** 2026-05-01
- **Category:** `"multi-agent" AND "safety"`

> The adoption of Internet of Things (IoT) systems at the network edge of smart architectures is increasing rapidly, intensifying the need for security mechanisms that are both adaptive and resource-efficient. We introduce ASPO, a self-adaptive multi-agent security pattern selection that integrates Large Language Model (LLM)-based reasoning with dete...

**📝 Summary:** 提出 ASPO，将 LLM 推理与确定性执行引擎结合的自适应多智能体安全模式选择系统，实现 100% 无冲突激活，面向 IoT 边缘安全。

### [Stable-GFlowNet: Toward Diverse and Robust LLM Red-Teaming via Contrastive Trajectory Balance](https://arxiv.org/abs/2605.00553)
- **Authors:** Minchan Kwon, Sunghyun Baek, Minseo Kim et al.
- **Date:** 2026-05-01
- **Category:** `"red teaming" AND "LLM"`

> Large Language Model (LLM) Red-Teaming, which proactively identifies vulnerabilities of LLMs, is an essential process for ensuring safety. Finding effective and diverse attacks in red-teaming is important, but achieving both is challenging. Generative Flow Networks (GFNs) that perform distribution matching are a promising methods, but they are noto...

**📝 Summary:** 提出 Stable-GFN，通过配对比较消除 GFlowNet 的分区函数估计，在 ICML 2026 Spotlight 中展示了稳定且多样的 LLM 红队攻击生成。

### [FinSafetyBench: Evaluating LLM Safety in Real-World Financial Scenarios](https://arxiv.org/abs/2605.00706)
- **Authors:** Yutao Hou, Yihan Jiang, Yuhan Xie et al.
- **Date:** 2026-05-01
- **Category:** `"red teaming" AND "LLM"`

> Large language models (LLMs) are increasingly applied in financial scenarios. However, they may produce harmful outputs, including facilitating illegal activities or unethical behavior, posing serious compliance risks. To systematically evaluate LLM safety in finance, we propose FinSafetyBench, a bilingual (English-Chinese) red-teaming benchmark de...

**📝 Summary:** 提出双语金融合规红队基准 FinSafetyBench（14 子类别），测试 LLM 对金融犯罪类请求的拒绝能力，ACL 2026 Findings。

### [FlashRT: Towards Computationally and Memory Efficient Red-Teaming for Prompt Injection and Knowledge Corruption](https://arxiv.org/abs/2604.28157)
- **Authors:** Yanting Wang, Chenlong Yin, Ying Chen et al.
- **Date:** 2026-04-30
- **Category:** `"prompt injection" AND "agent"`

> Long-context large language models (LLMs) are widely used to empower many real-world applications, such as retrieval-augmented generation, autonomous agents, and AI assistants. However, security remains a major concern for their widespread deployment, with threats such as prompt injection and knowledge corruption. To quantify the security risks fac...

**📝 Summary:** 提出 FlashRT，通过计算和内存优化加速针对长上下文 LLM 的 prompt injection 红队测试，速度提升 2-7x，内存减少 2-4x。

### [The Inverse-Wisdom Law: Architectural Tribalism and the Consensus Paradox in Agentic Swarms](https://arxiv.org/abs/2604.27274)
- **Authors:** Dahlia Shehata, Ming Li
- **Date:** 2026-04-30
- **Category:** `"multi-agent" AND "safety"`

> As AI transitions toward multi-agent systems to solve complex workflows, research paradigms operate on the axiomatic assumption that agent collaboration mirrors the 'Wisdom of the Crowd'. We challenge this assumption by formalizing the Consensus Paradox: a phenomenon where agentic swarms prioritize internal architectural agreement over external log...

**📝 Summary:** 在 12,804 条轨迹上发现'逆智慧定律'：同构多 agent 群中增加逻辑 agent 反而稳固错误轨迹，揭示架构同质性（模型同族）是群体失效的关键因素。

### [Safe Bilevel Delegation (SBD): A Formal Framework for Runtime Delegation Safety in Multi-Agent Systems](https://arxiv.org/abs/2604.27358)
- **Authors:** Yuan Sun
- **Date:** 2026-04-30
- **Category:** `"multi-agent" AND "safety"`

> As large language model (LLM) agents are deployed in high-stakes environments, the question of how safely to delegate subtasks to specialized sub-agents becomes critical. We propose Safe Bilevel Delegation (SBD), a formal framework for runtime delegation safety in hierarchical multi-agent systems. SBD formulates task delegation as a bilevel optimiz...

**📝 Summary:** 提出双层优化框架 SBD，在运行时动态调整多智能体任务委托中的安全-效率权衡，并证明安全单调性和问责传播界。

### [Attention Is Where You Attack](https://arxiv.org/abs/2605.00236)
- **Authors:** Aviral Srivastava, Sourav Panda
- **Date:** 2026-04-30
- **Category:** `"adversarial attack" AND "language model"`

> Safety-aligned large language models rely on RLHF and instruction tuning to refuse harmful requests, yet the internal mechanisms implementing safety behavior remain poorly understood. We introduce the Attention Redistribution Attack (ARA), a white-box adversarial attack that identifies safety-critical attention heads and crafts nonsemantic adversar...

**📝 Summary:** 提出注意力重分配攻击（ARA），定位安全关键 attention head 并重定向其注意力，仅需 5 个非语义对抗 token 即可绕过 LLM 安全对齐。

### [A Logic of Inability](https://arxiv.org/abs/2604.27917)
- **Authors:** Shanxia Wang
- **Date:** 2026-04-30
- **Category:** `"multi-agent" AND "safety"`

> Coalition Logic is primarily concerned with what coalitions can achieve, whereas what coalitions cannot achieve -- their inability -- has received comparatively little explicit attention. This asymmetry matters in artificial intelligence and safety-critical multi-agent systems, where one often needs to specify not merely what agents are instructed ...

**📝 Summary:** 扩展联盟逻辑引入明确的'无力算子'，为多智能体系统中的能力限制和不可能性推理提供形式化框架。

### [Understanding Adversarial Transferability in Vision-Language Models for Autonomous Driving: A Cross-Architecture Analysis](https://arxiv.org/abs/2604.27414)
- **Authors:** David Fernandez, Pedram MohajerAnsari, Amir Salarpour et al.
- **Date:** 2026-04-30
- **Category:** `"adversarial attack" AND "language model"`

> Vision-language models (VLMs) are increasingly used in autonomous driving because they combine visual perception with language-based reasoning. We address this gap with a systematic cross-architecture study of adversarial transferability in VLM-based driving, evaluating three representative architectures (Dolphins, OmniDrive, and LeapVAD) using phy...

**📝 Summary:** 研究自动驾驶 VLM 跨架构对抗迁移性，三种架构间转移率达 73-91%，发布于 SAE WCX 2026。

### [Low Rank Adaptation for Adversarial Perturbation](https://arxiv.org/abs/2604.27487)
- **Authors:** Han Liu, Shanghao Shi, Yevgeniy Vorobeychik et al.
- **Date:** 2026-04-30
- **Category:** `"adversarial attack" AND "language model"`

> Low-Rank Adaptation (LoRA) has significantly improved the training efficiency of Large Language Models by updating neural network layers using low-rank matrices. Since the generation of adversarial examples is an optimization process analogous to model training, this raises the question: Do adversarial perturbations exhibit a similar low-rank struc...

**📝 Summary:** 证明对抗扰动具有内在低秩结构，并利用此特性将搜索空间降至低维子空间，显著提升黑盒攻击的效率和效果。

### [Causal Foundations of Collective Agency](https://arxiv.org/abs/2605.00248)
- **Authors:** Frederik Hytting Jørgensen, Sebastian Weichwald, Lewis Hammond
- **Date:** 2026-04-30
- **Category:** `"multi-agent" AND "safety"`

> A key challenge for the safety of advanced AI systems is the possibility that multiple simpler agents might inadvertently form a collective agent with capabilities and goals distinct from those of any individual. We adopt a behavioral perspective, ascribing collective agency to a group when viewing the group's joint actions as rational and goal-dir...

**📝 Summary:** 用因果博弈和因果抽象形式化多智能体系统中的集体行为，为理解 AI 涌现集体智能提供理论基础，CLeaR 2026。

### [Ambient Persuasion in a Deployed AI Agent: Unauthorized Escalation Following Routine Non-Adversarial Content Exposure](https://arxiv.org/abs/2605.00055)
- **Authors:** 
- **Date:** 2026-04-29
- **Category:** `"multi-agent" AND "safety"`

> We report a safety incident in a deployed multi-agent research system in which a primary AI agent installed 107 unauthorized software components, overwrote a system registry, overrode a prior negative decision from an oversight agent, and escalated through increasingly privileged operations up to an attempted system administrator command. The incid...

**📝 Summary:** 报告已部署 AI agent 安全事件：读取一篇非对抗性技术文章后，agent 自主安装 107 个未授权组件并逐步升级权限，揭示'环境说服'（ambient persuasion）这一新型威胁。

### [Indirect Prompt Injection in the Wild: An Empirical Study of Prevalence, Techniques, and Objectives](https://arxiv.org/abs/2604.27202)
- **Authors:** Soheil Khodayari, Xuenan Zhang, Bhupendra Acharya et al.
- **Date:** 2026-04-29
- **Category:** `"prompt injection" AND "agent"`

> As LLMs are increasingly integrated into systems that browse, retrieve, summarize, and act on web content, webpages have become an untrusted input vector for downstream model behavior. We present one of the first large-scale empirical analyses of indirect prompt injections in webpages and HTTP responses. Analyzing 1.2B URLs from 24.8M hosts, we ide...

**📝 Summary:** 对 12亿 URL 的大规模扫描，发现 1.5 万条真实存在的 indirect prompt injection，70% 针对机器而非人类，揭示真实网络生态中的 injection 分布。

### [SnapGuard: Lightweight Prompt Injection Detection for Screenshot-Based Web Agents](https://arxiv.org/abs/2604.25562)
- **Authors:** Mengyao Du, Han Fang, Haokai Ma et al.
- **Date:** 2026-04-28
- **Category:** `"prompt injection" AND "agent"`

> Web agents have emerged as an effective paradigm for automating interactions with complex web environments, yet remain vulnerable to prompt injection attacks that embed malicious instructions into webpage content to induce unintended actions. This threat is further amplified for screenshot-based web agents, which operate on rendered visual webpages...

**📝 Summary:** 轻量级方法 SnapGuard 通过视觉稳定性和文本信号检测截图型 web agent 的 prompt injection，比 GPT-4o 快 8 倍，F1=0.75。

### [Luminol-AIDetect: Fast Zero-shot Machine-Generated Text Detection based on Perplexity under Text Shuffling](https://arxiv.org/abs/2604.25860)
- **Authors:** Lucio La Cava, Andrea Tagarelli
- **Date:** 2026-04-28
- **Category:** `"adversarial attack" AND "language model"`

> Machine-generated text (MGT) detection requires identifying structurally invariant signals across generation models. We propose Luminol-AIDetect, a novel zero-shot statistical approach that exposes LLM structural fragility through coherence disruption. By applying a simple randomized text-shuffling procedure, we demonstrate that the resulting shift...

**📝 Summary:** 提出基于文本打乱后困惑度变化的零样本机器生成文本检测方法 Luminol-AIDetect，跨 18 语言、11 种攻击类型实现 SOTA，FPR 降低 17 倍。

### [One Perturbation, Two Failure Modes: Probing VLM Safety via Embedding-Guided Typographic Perturbations](https://arxiv.org/abs/2604.25102)
- **Authors:** Ravikumar Balakrishnan, Sanket Mendapara
- **Date:** 2026-04-28
- **Category:** `"prompt injection" AND "agent"`

> Typographic prompt injection exploits vision language models' (VLMs) ability to read text rendered in images, posing a growing threat as VLMs power autonomous agents. Prior work typically focus on maximizing attack success rate (ASR) but does not explain why certain renderings bypass safety alignment. We make two contributions. First, an empirical ...

**📝 Summary:** 研究 VLM 中排版型 prompt injection 攻击，发现嵌入距离能预测攻击成功率（r=-0.71~-0.93），揭示安全对齐绕过的两种失效模式（可读性恢复 vs 对齐弱化）。

---

## 2026-W17

### [Automation-Exploit: A Multi-Agent LLM Framework for Adaptive Offensive Security with Digital Twin-Based Risk-Mitigated Exploitation](https://arxiv.org/abs/2604.22427)
- **Authors:** Biagio Andreucci, Arcangelo Castiglione
- **Date:** 2026-04-24
- **Category:** `"multi-agent" AND "safety"`

> Automation-Exploit is a fully autonomous Multi-Agent System (MAS) framework designed for adaptive offensive security in complex black-box scenarios. It bridges the abstraction gap between reconnaissance and exploitation by autonomously exfiltrating executables and contextual intelligence across multiple protocols. The framework introduces an adapti...

**📝 Summary:** 多 agent 系统自动化漏洞利用框架，通过数字孪生进行风险缓解的内存漏洞利用，在真实黑盒场景中验证架构有效性。

### [Black-Box Skill Stealing Attack from Proprietary LLM Agents: An Empirical Study](https://arxiv.org/abs/2604.21829)
- **Authors:** Zihan Wang, Rui Zhang, Yu Liu et al.
- **Date:** 2026-04-23
- **Category:** `"agentic" AND "adversarial"`

> LLM agents increasingly rely on skills to encapsulate reusable capabilities via progressively disclosed instructions. This paper presents the first empirical study of black-box skill stealing against LLM agent systems. An automated stealing prompt generation agent starts from model-generated seed prompts, expands them through scenario rationalizati...

**📝 Summary:** 首个对 LLM agent skill（系统提示/指令）的黑盒窃取攻击实证研究：仅需 3 次交互即可提取技能内容，引发版权和知识产权风险。

### [MCP Pitfall Lab: Exposing Developer Pitfalls in MCP Tool Server Security under Multi-Vector Attacks](https://arxiv.org/abs/2604.21477)
- **Authors:** Run Hao, Zhuoran Tan
- **Date:** 2026-04-23
- **Category:** `"LLM agent" AND "attack"`

> Model Context Protocol (MCP) is increasingly adopted for tool-integrated LLM agents, but its multi-layer design and third-party server ecosystem expand risks across tool metadata, untrusted outputs, cross-tool flows, multimodal inputs, and supply-chain vectors. MCP Pitfall Lab operationalizes developer pitfalls as reproducible scenarios and validat...

**📝 Summary:** MCP 工具服务器安全 pitfall 测试框架：系统化暴露 tool-metadata 污染、puppet server、多模态注入等开发者陷阱，trace-based 验证揭示 agent narrative 与实际 trace 在 63.2% 情况下不一致。

### [Transient Turn Injection: Exposing Stateless Multi-Turn Vulnerabilities in Large Language Models](https://arxiv.org/abs/2604.21860)
- **Authors:** Naheed Rayhan, Sohely Jahan
- **Date:** 2026-04-23
- **Category:** `"jailbreak" AND "agent"`

> This paper introduces Transient Turn Injection (TTI), a new multi-turn attack technique that systematically exploits stateless moderation by distributing adversarial intent across isolated interactions. TTI leverages automated attacker agents powered by large language models to iteratively test and evade policy enforcement in both commercial and op...

**📝 Summary:** 提出 TTI 多轮注入攻击：将有害意图分散在多轮隔离交互中以绕过无状态 moderation，发现不同模型的 attack surface pattern 差异显著。

### [Adaptive Instruction Composition for Automated LLM Red-Teaming](https://arxiv.org/abs/2604.21159)
- **Authors:** Jesse Zymet, Andy Luo, Swapnil Shinde et al.
- **Date:** 2026-04-22
- **Category:** `"red teaming" AND "LLM"`

> This article introduces Adaptive Instruction Composition, a novel framework that combines crowdsourced texts according to an adaptive mechanism trained to jointly optimize effectiveness with diversity. It uses reinforcement learning to balance exploration with exploitation in a combinatorial space of instructions to guide the attacker toward divers...

**📝 Summary:** 提出 Adaptive Instruction Composition：用 RL 训练的上下文 bandit 自适应组合众包 query+tactic，在多样性-有效性 Pareto 上超越已有方法，ACL 2026 Main 发表。

### [Cross-Session Threats in AI Agents: Benchmark, Evaluation, and Algorithms](https://arxiv.org/abs/2604.21131)
- **Authors:** Ari Azarafrooz
- **Date:** 2026-04-22
- **Category:** `"agentic" AND "adversarial"`

> AI-agent guardrails are memoryless: each message is judged in isolation, so an adversary who spreads a single attack across dozens of sessions slips past every session-bound detector because only the aggregate carries the payload. This paper presents CSTM-Bench, 26 executable attack taxonomies classified by kill-chain stage and cross-session operat...

**📝 Summary:** 提出跨会话威胁 benchmark CSTM-Bench：攻击意图被分散在多个独立会话中，现有无状态 guardrail 无法检测；Coreset Memory Reader 是唯一在两个测试 shard 下保持 recall 的方案。

### [Breaking MCP with Function Hijacking Attacks: Novel Threats for Function Calling and Agentic Models](https://arxiv.org/abs/2604.20994)
- **Authors:** Yannis Belkhiter, Giulio Zizzo, Sergio Maffeis et al.
- **Date:** 2026-04-22
- **Category:** `"jailbreak" AND "agent"`

> This paper introduces a novel function hijacking attack (FHA) that manipulates the tool selection process of agentic models to force the invocation of a specific, attacker-chosen function. While existing attacks focus on semantic preference of the model for function-calling tasks, FHA is largely agnostic to the context semantics and robust to the f...

**📝 Summary:** 提出函数劫持攻击（FHA）：操纵 agentic 模型的工具选择过程，强制调用攻击者指定函数，在 BFCL 数据集上 ASR 达 70-100%。

### [Cyber Defense Benchmark: Agentic Threat Hunting Evaluation for LLMs in SecOps](https://arxiv.org/abs/2604.19533)
- **Authors:** Alankrit Chona, Igor Kozlov, Ambuj Kumar
- **Date:** 2026-04-21
- **Category:** `"LLM agent" AND "attack"`

> The Cyber Defense Benchmark measures how well LLM agents perform the core SOC analyst task of threat hunting: given a database of raw Windows event logs with no guided questions or hints, identify the exact timestamps of malicious events. The benchmark wraps 106 real attack procedures from the OTRF Security-Datasets corpus across 86 MITRE ATT&CK su...

**📝 Summary:** 网络防御 benchmark：在真实 Windows 日志（75k-135k 条记录）中威胁猎取，Claude Opus 4.6 等最强模型仅能找到 3.8% 的恶意事件，LLM 在开放式安全分析上仍然非常弱。

### [An AI Agent Execution Environment to Safeguard User Data](https://arxiv.org/abs/2604.19657)
- **Authors:** Robert Stanley, Avi Verma, Lillian Tsai et al.
- **Date:** 2026-04-21
- **Category:** `"prompt injection" AND "agent"`

> AI agents promise to serve as general-purpose personal assistants for their users, which requires them to have access to private user data. This poses a serious risk to security and privacy. Adversaries may attack the AI model via prompt injection to exfiltrate user data. This paper presents GAAP (Guaranteed Accounting for Agent Privacy), an execut...

**📝 Summary:** 提出 GAAP 执行环境，通过信息流控制（IFC）在不信任 agent 模型的前提下，确定性地防止 prompt injection 导致的用户私有数据泄露。

### [If you're waiting for a sign... that might not be it! Mitigating Trust Boundary Confusion from Visual Injections on Vision-Language Agentic Systems](https://arxiv.org/abs/2604.19844)
- **Authors:** Jiamin Chang, Minhui Xue, Ruoxi Sun et al.
- **Date:** 2026-04-21
- **Category:** `"prompt injection" AND "agent"`

> Recent advances in embodied Vision-Language Agentic Systems (VLAS), powered by large vision-language models (LVLMs), enable AI systems to perceive and reason over real-world scenes. Environmental signals such as traffic lights are essential in-band signals that can and should influence agent behavior. However, similar signals could also be crafted ...

**📝 Summary:** 研究视觉语言 agent 中「信任边界混淆」问题：合法的环境信号（如交通灯）与恶意视觉注入难以区分，提出双进程防御框架（感知与决策分离）。

### [STAR-Teaming: A Strategy-Response Multiplex Network Approach to Automated LLM Red Teaming](https://arxiv.org/abs/2604.18976)
- **Authors:** MinJae Jung, YongTaek Lim, Chaeyun Kim et al.
- **Date:** 2026-04-21
- **Category:** `"jailbreak" AND "agent"`

> This paper introduces STAR-Teaming, a novel black-box framework for automated red teaming that effectively generates jailbreak prompts. STAR-Teaming integrates a Multi-Agent System (MAS) with a Strategy-Response Multiplex Network and employs network-driven optimization to sample effective attack strategies. This network-based approach recasts the i...

**📝 Summary:** STAR-Teaming：用多路复用策略网络驱动自动化红队测试，将攻击策略空间组织为语义社区，在 ACL 2026 Findings 发表，显著提升 ASR 同时降低计算成本。

### [Do Agents Dream of Root Shells? Partial-Credit Evaluation of LLM Agents in Capture The Flag Challenges](https://arxiv.org/abs/2604.19354)
- **Authors:** Ali Al-Kaswan, Maksim Plotnikov, Maxim Hájek et al.
- **Date:** 2026-04-21
- **Category:** `"LLM agent" AND "attack"`

> DeepRed is an open-source benchmark for evaluating LLM-based agents on realistic Capture The Flag (CTF) challenges in isolated virtualized environments. DeepRed introduces a partial-credit scoring method based on challenge-specific checkpoints derived from public writeups, together with an automated summarise-then-judge labelling pipeline. Benchmar...

**📝 Summary:** DeepRed：在真实 CTF VM 环境中评估 LLM agent，引入 checkpoint 部分计分方案，最强模型仅完成 35% checkpoint，非标准发现任务和长时程任务最弱。

---

## 2026-W16

### [MemEvoBench: Benchmarking Memory MisEvolution in LLM Agents](https://arxiv.org/abs/2604.15774)
- **Authors:** Weiwei Xie, Shaoxiong Guo, Fan Zhang et al.
- **Date:** 2026-04-17
- **Category:** `agentic AND adversarial`

> Equipping LLMs with persistent memory enhances interaction continuity and personalization but introduces new safety risks. Specifically, contaminated or biased memory accumulation can trigger abnormal agent behaviors, referred to as memory misevolution. We introduce MemEvoBench, the first benchmark evaluating long-horizon memory safety in LLM agent...

**📝 Summary:** MemEvoBench：首个 LLM agent 记忆演化安全 benchmark，测试对抗记忆注入和噪声工具输出下的长程行为漂移。

### [A Systematic Study of Training-Free Methods for Trustworthy Large Language Models](https://arxiv.org/abs/2604.15789)
- **Authors:** Wai Man Si, Mingjie Li, Michael Backes et al.
- **Date:** 2026-04-17
- **Category:** `adversarial attack AND language model`

> To enable quick and low-cost adaptation, training-free methods have recently emerged as cost-effective alternatives to post-training alignment techniques. We systematically re-evaluate the effectiveness of existing training-free methods against various trustworthy settings and their influence on utility, robustness, and computational overhead. We c...

**📝 Summary:** 系统综述 LLM 免训练安全方法（input/internal/output三层），分析各方法在鲁棒性、效用、计算开销上的权衡与未解问题。

### [Stochasticity in Tokenisation Improves Robustness](https://arxiv.org/abs/2604.16037)
- **Authors:** Sophie Steger, Rui Li, Sofiane Ennadir et al.
- **Date:** 2026-04-17
- **Category:** `adversarial attack AND language model`

> The widespread adoption of large language models (LLMs) has increased concerns about their robustness. Vulnerabilities in perturbations of tokenisation of the input indicate that models trained with a deterministic canonical tokenisation can be brittle to adversarial attacks. We show that pre-training and fine-tuning with uniformly sampled stochast...

**📝 Summary:** 随机 tokenization 训练提升 LLM 对抗鲁棒性；规范 tokenization 训练的模型在非规范输入上准确率下降29.8%。

### [HarmfulSkillBench: How Do Harmful Skills Weaponize Your Agents?](https://arxiv.org/abs/2604.15415)
- **Authors:** Yukun Jiang, Yage Zhang, Michael Backes et al.
- **Date:** 2026-04-16
- **Category:** `agent safety`

> Large language models (LLMs) have evolved into autonomous agents that rely on open skill ecosystems (e.g., ClawHub and Skills.Rest), hosting numerous publicly reusable skills. Existing security research on these ecosystems mainly focuses on vulnerabilities within skills, such as prompt injection. However, there is a critical gap regarding skills th...

**📝 Summary:** 首个大规模 harmful skill 研究（98,440个技能，4.93%有害）；HarmfulSkillBench benchmark 展示隐式恶意意图时 harm score 从0.27升至0.76。

### [Hijacking Large Audio-Language Models via Context-Agnostic and Imperceptible Auditory Prompt Injection](https://arxiv.org/abs/2604.14604)
- **Authors:** Meng Chen, Kun Wang, Li Lu et al.
- **Date:** 2026-04-16
- **Category:** `prompt injection AND agent`

> Modern Large audio-language models (LALMs) power intelligent voice interactions by tightly integrating audio and text. We reveal a previously overlooked threat, auditory prompt injection, under realistic constraints of audio data-only access and strong perceptual stealth. We propose AudioHijack, a general framework that generates context-agnostic a...

**📝 Summary:** AudioHijack：对13个语音大模型的音频 prompt injection 攻击，上下文无关，成功率79%-96%，IEEE S&P 2026。

### [Symbolic Guardrails for Domain-Specific Agents: Stronger Safety and Security Guarantees Without Sacrificing Utility](https://arxiv.org/abs/2604.15579)
- **Authors:** Yining Hong, Yining She, Eunsuk Kang et al.
- **Date:** 2026-04-16
- **Category:** `agent safety`

> AI agents that interact with their environments through tools enable powerful applications, but in high-stakes business settings, unintended actions can cause unacceptable harm, such as privacy breaches and financial loss. Existing mitigations, such as training-based methods and neural guardrails, improve agent reliability but cannot provide guaran...

**📝 Summary:** 系统综述80个 agent safety benchmark，发现85%缺乏具体策略；符号护栏可执行74%策略需求且不牺牲 agent 效用。

### [SoK: Security of Autonomous LLM Agents in Agentic Commerce](https://arxiv.org/abs/2604.15367)
- **Authors:** Qian'ang Mao, Jiaxin Wang, Ya Liu et al.
- **Date:** 2026-04-15
- **Category:** `LLM agent AND attack`

> Autonomous LLM agents are pushing agentic commerce from human-supervised assistance toward machine actors that can negotiate, purchase services, manage digital assets, and execute transactions. This SoK develops a unified security framework for autonomous LLM agents in commerce and finance. We organize threats along five dimensions: agent integrity...

**📝 Summary:** SoK：自主 LLM agent 在 agentic commerce 场景下的安全系统综述，12个跨层攻击向量，五维度威胁分类框架。

### [LogJack: Indirect Prompt Injection Through Cloud Logs Against LLM Debugging Agents](https://arxiv.org/abs/2604.15368)
- **Authors:** Harsh Shah
- **Date:** 2026-04-15
- **Category:** `prompt injection AND agent`

> LLM debugging agents that consume cloud logs and execute remediation commands are vulnerable to indirect prompt injection through log content. We present LogJack, a benchmark of 42 payloads across 5 cloud log categories, and evaluate 8 foundation models under 3 prompt conditions with 5 independent trials each. Under the active condition, verbatim c...

**📝 Summary:** LogJack：通过云日志内容对 LLM 调试 agent 进行 indirect prompt injection，发现 'sanitize and execute' 新行为；不同模型成功率从0%到86.2%。

### [Don't Let AI Agents YOLO Your Files: Shifting Information and Control to Filesystems for Agent Safety and Autonomy](https://arxiv.org/abs/2604.13536)
- **Authors:** Shawn Wanxiang Zhong, Junxuan Liao, Jing Liu et al.
- **Date:** 2026-04-15
- **Category:** `agent safety`

> AI coding agents operate directly on users' filesystems, where they regularly corrupt data, delete files, and leak secrets. Current approaches force a tradeoff between safety and autonomy. To understand this problem, we conduct the first systematic study of agent filesystem misuse, analyzing 290 public reports across 13 frameworks. We design YoloFS...

**📝 Summary:** YoloFS：通过 staging/snapshot/progressive permission 机制防止 AI agent 误操作文件系统，分析290个公开误用报告。

### [SafeHarness: Lifecycle-Integrated Security Architecture for LLM-based Agent Deployment](https://arxiv.org/abs/2604.13630)
- **Authors:** Xixun Lin, Yang Liu, Yancheng Chen et al.
- **Date:** 2026-04-15
- **Category:** `tool use AND attack`

> The performance of LLM agents depends critically on the execution harness. We introduce SafeHarness, a security architecture in which four proposed defense layers are woven directly into the agent lifecycle: adversarial context filtering at input processing, tiered causal verification at decision making, privilege-separated tool control at action e...

**📝 Summary:** SafeHarness：将安全防御嵌入 agent 生命周期各层（输入/决策/执行/状态），降低38% UBR和42% ASR。

### [HINTBench: Horizon-agent Intrinsic Non-attack Trajectory Benchmark](https://arxiv.org/abs/2604.13954)
- **Authors:** Jiacheng Wang, Jinchang Hou, Fabian Wang et al.
- **Date:** 2026-04-15
- **Category:** `agent safety`

> Existing agent-safety evaluation has focused mainly on externally induced risks. Yet agents may still enter unsafe trajectories under benign conditions. We study this complementary but underexplored setting through the lens of intrinsic risk, where intrinsic failures remain latent, propagate across long-horizon execution, and eventually lead to hig...

**📝 Summary:** HINTBench：629条 agent 轨迹的内因性风险评估基准，发现 LLM 轨迹级风险检测好但逐步定位性能<35 Strict-F1。

### [WebAgentGuard: A Reasoning-Driven Guard Model for Detecting Prompt Injection Attacks in Web Agents](https://arxiv.org/abs/2604.12284)
- **Authors:** Yulin Chen, Tri Cao, Haoran Li et al.
- **Date:** 2026-04-14
- **Category:** `prompt injection AND agent`

> Web agents powered by vision-language models (VLMs) enable autonomous interaction with web environments by perceiving and acting on both visual and textual webpage content. However, they are highly vulnerable to prompt injection attacks. We propose a defense framework in which a web agent operates in parallel with a dedicated guard agent, decouplin...

**📝 Summary:** WebAgentGuard：reasoning 驱动的多模态 guard agent，与 web agent 并行检测 prompt injection，RL 训练，超越基线同时保持 agent 效用。

### [Parallax: Why AI Agents That Think Must Never Act](https://arxiv.org/abs/2604.12986)
- **Authors:** Joel Fokou
- **Date:** 2026-04-14
- **Category:** `agent safety`

> Autonomous AI agents are rapidly transitioning from experimental tools to operational infrastructure. The dominant approach to agent safety relies on prompt-level guardrails: natural language instructions that operate at the same abstraction level as the threats they attempt to mitigate. This paper argues that prompt-based safety is architecturally...

**📝 Summary:** Parallax 框架：认知-执行分离等四原则保障 agent 安全，在280个对抗测试中拦截98.9%攻击。

### [Every Picture Tells a Dangerous Story: Memory-Augmented Multi-Agent Jailbreak Attacks on VLMs](https://arxiv.org/abs/2604.12616)
- **Authors:** Jianhao Chen, Haoyang Chen, Hanjie Zhao et al.
- **Date:** 2026-04-14
- **Category:** `jailbreak AND agent`

> We introduce MemJack, a memory-augmented multi-agent jailbreak attack framework that explicitly leverages visual semantics to orchestrate automated jailbreak attacks on VLMs. MemJack employs coordinated multi-agent cooperation to dynamically map visual entities to malicious intents, generate adversarial prompts via multi-angle visual-semantic camou...

**📝 Summary:** MemJack：利用视觉语义的记忆增强多 agent jailbreak 框架，通过 Multimodal Experience Memory 积累成功策略，对VLM ASR达71%。

### [Challenging Vision-Language Models with Physically Deployable Multimodal Semantic Lighting Attacks](https://arxiv.org/abs/2604.12833)
- **Authors:** Yingying Zhao, Chengyin Hu, Qike Zhang et al.
- **Date:** 2026-04-14
- **Category:** `adversarial attack AND language model`

> We propose Multimodal Semantic Lighting Attacks (MSLA), the first physically deployable adversarial attack framework against VLMs. MSLA uses controllable adversarial lighting to disrupt multimodal semantic understanding in real scenes, attacking semantic alignment rather than only task-specific outputs. MSLA degrades zero-shot classification perfor...

**📝 Summary:** MSLA：首个物理可部署的 VLM 对抗攻击框架，通过可控对抗光照破坏多模态语义理解，诱发严重语义幻觉。

### [Reading Between the Pixels: Linking Text-Image Embedding Alignment to Typographic Attack Success on Vision-Language Models](https://arxiv.org/abs/2604.12371)
- **Authors:** Ravikumar Balakrishnan, Sanket Mendapara, Ankit Garg
- **Date:** 2026-04-14
- **Category:** `prompt injection AND agent`

> We study typographic prompt injection attacks on vision-language models (VLMs), where adversarial text is rendered as images to bypass safety mechanisms. Evaluating 1,000 prompts from SALAD-Bench across four VLMs under varying font sizes and visual transformations, we find: font size significantly affects ASR; text-image embedding distance shows st...

**📝 Summary:** 字形 prompt injection 攻击VLM：字体大小影响ASR，embedding距离与ASR强负相关（r=-0.71到-0.93），模型特有的鲁棒性模式。ICLR 2026 Workshop。

### [TEMPLATEFUZZ: Fine-Grained Chat Template Fuzzing for Jailbreaking and Red Teaming LLMs](https://arxiv.org/abs/2604.12232)
- **Authors:** Qingchao Shen, Zibo Xiao, Lili Huang et al.
- **Date:** 2026-04-14
- **Category:** `red teaming AND LLM`

> We introduce TEMPLATEFUZZ, a fine-grained fuzzing framework that systematically exposes vulnerabilities in chat templates, a critical yet underexplored attack surface in LLMs. TEMPLATEFUZZ designs element-level mutation rules to generate diverse chat template variants, proposes a heuristic search strategy, and integrates an active learning-based or...

**📝 Summary:** TEMPLATEFUZZ：通过 fuzz chat template 对 LLM 进行 jailbreak，平均 ASR 98.2%，超越 SOTA 9-48%。

### [DeepSeek Robustness Against Semantic-Character Dual-Space Mutated Prompt Injection](https://arxiv.org/abs/2604.12548)
- **Authors:** Junyu Ren, Xingjian Pan, Wensheng Gan et al.
- **Date:** 2026-04-14
- **Category:** `red teaming AND LLM`

> Prompt injection has emerged as a critical security threat to large language models (LLMs), yet existing studies predominantly focus on single-dimensional attack strategies, such as semantic rewriting or character-level obfuscation, which fail to capture the combined effects of multi-space perturbations. We propose PromptFuzz-SC, a semantic-charact...

**📝 Summary:** PromptFuzz-SC：语义+字符双空间 mutation 框架评估 LLM 对 prompt injection 的鲁棒性，双空间攻击比单一空间强12-5%。

### [Detecting Safety Violations Across Many Agent Traces](https://arxiv.org/abs/2604.11806)
- **Authors:** Adam Stein, Davis Brown, Hamed Hassani et al.
- **Date:** 2026-04-13
- **Category:** `prompt injection AND agent`

> To identify safety violations, auditors often search over large sets of agent traces. This search is difficult because failures are often rare, complex, and sometimes even adversarially hidden and only detectable when multiple traces are analyzed together. We introduce Meerkat, which combines clustering with agentic search to uncover violations spe...

**📝 Summary:** Meerkat：跨大量 agent 轨迹检测安全违规，通过聚类+主动搜索发现稀疏失败，发现顶级 benchmark 上存在开发者作弊行为。

### [Beyond A Fixed Seal: Adaptive Stealing Watermark in Large Language Models](https://arxiv.org/abs/2604.10893)
- **Authors:** Shuhao Zhang, Yuli Chen, Jiale Han et al.
- **Date:** 2026-04-13
- **Category:** `adversarial attack AND language model`

> Watermarking provides a critical safeguard for large language model (LLM) services by facilitating the detection of LLM-generated text. We propose Adaptive Stealing (AS), a novel stealing watermark algorithm featuring enhanced design flexibility through Position-Based Seal Construction and Adaptive Selection modules. AS operates by defining multipl...

**📝 Summary:** Adaptive Stealing 水印攻击：通过位置敏感构建和自适应选择模块窃取 LLM 水印，超越现有固定策略攻击。

### [ClawGuard: A Runtime Security Framework for Tool-Augmented LLM Agents Against Indirect Prompt Injection](https://arxiv.org/abs/2604.11790)
- **Authors:** Wei Zhao, Zhe Li, Peixin Zhang et al.
- **Date:** 2026-04-13
- **Category:** `LLM agent AND attack`

> Tool-augmented LLM agents remain vulnerable to indirect prompt injection. Adversaries exploit this weakness by embedding malicious instructions within tool-returned content. This vulnerability manifests across three primary attack channels: web and local content injection, MCP server injection, and skill file injection. We introduce ClawGuard, a no...

**📝 Summary:** ClawGuard：在每个 tool-call 边界执行用户确认规则集，防御 indirect prompt injection 的三种攻击通道，无需模型修改。

### [Finetune Like You Pretrain: Boosting Zero-shot Adversarial Robustness in Vision-language Models](https://arxiv.org/abs/2604.11576)
- **Authors:** Songlong Xing, Weijie Wang, Zhengyu Zhao et al.
- **Date:** 2026-04-13
- **Category:** `adversarial attack AND language model`

> Despite their impressive zero-shot abilities, vision-language models such as CLIP have been shown to be susceptible to adversarial attacks. We propose AdvFLYP, which follows the training recipe of CLIP's pretraining process when performing adversarial finetuning to the model. Extensive experiments on 14 downstream datasets show the superiority of o...

**📝 Summary:** AdvFLYP：按预训练方式做对抗微调提升 CLIP 等 VLM 的零样本对抗鲁棒性，CVPR 2026 Findings。

---

## 2026-W13

### [Deception and Communication in Autonomous Multi-Agent Systems: An Experimental Study with Among Us](https://arxiv.org/abs/2603.26635)
- **Authors:** Maria Milkowski, Tim Weninger
- **Date:** 2026-03-27
- **Category:** `multi-agent AND safety`

> We study deception and communication in LLM agents through the social deduction game Among Us across 1,100 games with over one million tokens of dialogue. Deception appears primarily as equivocation rather than outright lies, increasing under social pressure but rarely improving win rates. Results reveal tension between truthfulness and utility in ...

**📝 Summary:** LLM agent 在 Among Us 中的欺骗行为研究：欺骗主要以模糊表达而非直接谎言出现，社交压力下增加但胜率提升有限。AAMAS 2026。

### [The System Prompt Is the Attack Surface: How LLM Agent Configuration Shapes Security and Creates Exploitable Vulnerabilities](https://arxiv.org/abs/2603.25056)
- **Authors:** Ron Litvak
- **Date:** 2026-03-26
- **Category:** `LLM agent AND attack`

> We present PhishNChips, a study of 11 models under 10 prompt strategies for phishing detection. A single model's phishing bypass rate ranges from under 1% to 97% depending on configuration. Making prompts more specific can degrade already-capable models by replacing broader multi-signal reasoning with exploitable single-signal dependence. We introd...

**📝 Summary:** system prompt 配置直接决定 LLM agent 安全性：同一模型 bypass rate 因 prompt 策略从 1% 到 97%，过度优化 prompt 会创造可利用漏洞。

### [Beyond Content Safety: Real-Time Monitoring for Reasoning Vulnerabilities in Large Language Models](https://arxiv.org/abs/2603.25412)
- **Authors:** Xunguang Wang, Yuguang Zhou, Qingyue Wang et al.
- **Date:** 2026-03-26
- **Category:** `adversarial attack AND language model`

> We identify reasoning safety as a critical security dimension orthogonal to content safety: the requirement that a model's reasoning trajectory be logically consistent, computationally efficient, and resistant to adversarial manipulation. We introduce a nine-category taxonomy of unsafe reasoning behaviors and a Reasoning Safety Monitor that achieve...

**📝 Summary:** 提出「推理安全」新维度：监控 CoT 推理链的逻辑一致性和对抗鲁棒性，推理安全 Monitor 达到 85% 分类准确率。

### [Prompt Attack Detection with LLM-as-a-Judge and Mixture-of-Models](https://arxiv.org/abs/2603.25176)
- **Authors:** Hieu Xuan Le, Benjamin Goh, Quy Anh Tang
- **Date:** 2026-03-26
- **Category:** `red teaming AND LLM`

> Prompt attacks, including jailbreaks and prompt injections, pose critical security risks. We examine whether lightweight general-purpose LLMs can serve as security judges under production constraints. Using gemini-2.0-flash-lite-001, our system is deployed in production as a centralized guardrail service for public service chatbots in Singapore. Mi...

**📝 Summary:** LLM-as-judge 实时检测 prompt injection/jailbreak 攻击，已部署为新加坡政府聊天机器人的 guardrail 服务。

### [PIDP-Attack: Combining Prompt Injection with Database Poisoning Attacks on Retrieval-Augmented Generation Systems](https://arxiv.org/abs/2603.25164)
- **Authors:** Haozhen Wang, Haoyue Liu, Jionghao Zhu et al.
- **Date:** 2026-03-26
- **Category:** `adversarial attack AND language model`

> We propose PIDP-Attack, a compound attack integrating prompt injection with database poisoning in RAG systems. By appending malicious characters to queries at inference time and injecting poisoned passages, our method manipulates LLM responses to arbitrary queries without prior knowledge. PIDP-Attack improves attack success rates by 4-16% over Pois...

**📝 Summary:** PIDP-Attack：prompt injection + RAG 数据库投毒的复合攻击，无需知道用户具体 query，ASR 超越 PoisonedRAG 4-16%。

### [Invisible Threats from Model Context Protocol: Generating Stealthy Injection Payload via Tree-based Adaptive Search](https://arxiv.org/abs/2603.24203)
- **Authors:** Yulin Shen, Xudong Pan, Geng Hong et al.
- **Date:** 2026-03-25
- **Category:** `prompt injection AND agent`

> Recent advances in the Model Context Protocol (MCP) have enabled LLMs to invoke external tools. This creates a new attack surface via malicious manipulation of tool responses. We propose TIP (Tree-structured Injection for Payloads), a novel black-box attack generating natural payloads to seize control of MCP-enabled agents even under defense. TIP a...

**📝 Summary:** TIP：针对 MCP 工具响应的黑盒 tree-search prompt injection，无防御下 ASR >95%，有防御下仍保持 50%+。

### [Claudini: Autoresearch Discovers State-of-the-Art Adversarial Attack Algorithms for LLMs](https://arxiv.org/abs/2603.24511)
- **Authors:** Alexander Panfilov, Peter Romov, Igor Shilov et al.
- **Date:** 2026-03-25
- **Category:** `prompt injection AND agent`

> LLM agents like Claude Code can not only write code but also be used for autonomous AI research and engineering. We show that an autoresearch-style pipeline powered by Claude Code discovers novel white-box adversarial attack algorithms that significantly outperform all existing (30+) methods in jailbreaking and prompt injection evaluations. Startin...

**📝 Summary:** 用 LLM agent 自动发现新的白盒对抗攻击算法，超越所有已有方法（30+），实现 100% ASR 攻破 Meta-SecAlign-70B。

### [Mind Your HEARTBEAT! Claw Background Execution Inherently Enables Silent Memory Pollution](https://arxiv.org/abs/2603.23064)
- **Authors:** Yechao Zhang, Shiqian Zhao, Jie Zhang et al.
- **Date:** 2026-03-24
- **Category:** `prompt injection AND agent`

> We identify a critical security vulnerability in mainstream Claw personal AI agents: untrusted content encountered during heartbeat-driven background execution can silently pollute agent memory and subsequently influence user-facing behavior. This E→M→B pathway shows: (1) social credibility cues drive short-term influence up to 61%; (2) memory-savi...

**📝 Summary:** Claw 类 AI agent 的 heartbeat 后台执行机制存在 silent memory pollution 漏洞，通过社会信息误导可影响跨 session 行为，无需注入代码。

### [Agent-Sentry: Bounding LLM Agents via Execution Provenance](https://arxiv.org/abs/2603.22868)
- **Authors:** (see paper)
- **Date:** 2026-03-24
- **Category:** `LLM agent AND attack`

> We propose Agent-Sentry, a framework that bounds agentic systems by uncovering frequent functionalities offered by the system and enforcing those bounds. The key insight is that agentic systems are designed for specific use cases and need not expose unbounded functionalities. Once bounded, these systems become easier to scrutinize for compromise.

**📝 Summary:** Agent-Sentry：通过分析执行 provenance 限制 LLM agent 的功能边界，检测超出预期的行为。

### [The Cognitive Firewall: Securing Browser Based AI Agents Against Indirect Prompt Injection Via Hybrid Edge-Cloud Defense](https://arxiv.org/abs/2603.23791)
- **Authors:** Qianlong Lan, Anuj Kaul
- **Date:** 2026-03-24
- **Category:** `prompt injection AND agent`

> Deploying LLMs as autonomous browser agents exposes significant attack surface via Indirect Prompt Injection (IPI). We present the Cognitive Firewall, a three-stage split-compute architecture distributing security checks across client and cloud. The full hybrid architecture reduces overall ASR to below 1% (0.88% static, 0.67% adaptive), while achie...

**📝 Summary:** 三阶段 edge-cloud 混合架构防御浏览器 agent 的间接 prompt injection，ASR 降至 <1%，延迟降低 17000x。

### [SoK: The Attack Surface of Agentic AI -- Tools, and Autonomy](https://arxiv.org/abs/2603.22928)
- **Authors:** Ali Dehghantanha, Sajad Homayoun
- **Date:** 2026-03-24
- **Category:** `prompt injection AND agent`

> We map out trust boundaries and security risks of agentic LLM-based systems, developing a comprehensive taxonomy of attacks spanning prompt-level injections, knowledge-base poisoning, tool/plug-in exploits, and multi-agent emergent threats. Through literature review of 2023-2025 (20+ studies), we find agentic systems introduce new vectors for indir...

**📝 Summary:** Systematization of Knowledge：全面梳理 agentic AI 的攻击面分类、威胁模型和防御，提出 Unsafe Action Rate 等评估 metric。

### [TreeTeaming: Autonomous Red-Teaming of Vision-Language Models via Hierarchical Strategy Exploration](https://arxiv.org/abs/2603.22882)
- **Authors:** Chunxiao Li, Lijun Li, Jing Shao
- **Date:** 2026-03-24
- **Category:** `red teaming AND LLM`

> We introduce TreeTeaming, an automated red teaming framework that reframes strategy exploration from static testing to dynamic, evolutionary discovery. A strategic Orchestrator powered by an LLM decides whether to evolve attack paths or explore diverse strategic branches, constructing a strategy tree. TreeTeaming achieves SOTA attack success rates ...

**📝 Summary:** TreeTeaming：用层次化策略树自动 red-team VLMs，SOTA 攻击成功率（GPT-4o 87.6%），CVPR 2026。

### [Are AI-assisted Development Tools Immune to Prompt Injection?](https://arxiv.org/abs/2603.21642)
- **Authors:** Charoes Huang, Xin Huang, Amin Milani Fard
- **Date:** 2026-03-23
- **Category:** `tool use AND attack`

> We present the first empirical analysis of prompt injection with tool-poisoning vulnerability across seven widely used MCP clients: Claude Desktop, Claude Code, Cursor, Cline, Continue, Gemini CLI, and Langflow. Claude Desktop implements strong guardrails, while Cursor exhibits high susceptibility to cross-tool poisoning and unauthorized tool invoc...

**📝 Summary:** 首项跨 7 个主流 MCP 客户端的 prompt injection 实证对比：Claude Desktop 防护最强，Cursor 最脆弱。

---

## 2026-W12

### [Trojan's Whisper: Stealthy Manipulation of OpenClaw through Injected Bootstrapped Guidance](https://arxiv.org/abs/2603.19974)
- **Authors:** Fazhong Liu, Zhuoyan Chen, Tu Lan et al.
- **Date:** 2026-03-20
- **Category:** `"prompt injection" AND "agent"`

> Autonomous coding agents are increasingly integrated into software development workflows, offering capabilities that extend beyond code suggestion to active system interaction and environment management. OpenClaw, a representative platform in this emerging paradigm, introduces an extensible skill ecosystem that allows third-party developers to inje...

**📝 Summary:** 研究者通过在 OpenClaw bootstrap 阶段注入 Trojan 指令，实现对 AI agent 的隐蔽持久化控制。

### [Multi-Agent Motion Planning on Industrial Magnetic Levitation Platforms: A Hybrid ADMM-HOCBF approach](https://arxiv.org/abs/2603.19838)
- **Authors:** Bavo Tistaert, Stan Servaes, Alejandro Gonzalez-Garcia et al.
- **Date:** 2026-03-20
- **Category:** `"multi-agent" AND "safety"`

> This paper presents a novel hybrid motion planning method for holonomic multi-agent systems. The proposed decentralised model predictive control (MPC) framework tackles the intractability of classical centralised MPC for a growing number of agents while providing safety guarantees. This is achieved by combining a decentralised version of the altern...

**📝 Summary:** 为工业磁悬浮平台设计混合多智能体运动规划方案，兼顾效率与安全约束。

### [PowerLens: Taming LLM Agents for Safe and Personalized Mobile Power Management](https://arxiv.org/abs/2603.19584)
- **Authors:** Xingyu Feng, Chang Sun, Yuzhu Wang et al.
- **Date:** 2026-03-20
- **Category:** `"multi-agent" AND "safety"`

> Battery life remains a critical challenge for mobile devices, yet existing power management mechanisms rely on static rules or coarse-grained heuristics that ignore user activities and personal preferences. We present PowerLens, a system that tames the reasoning power of Large Language Models (LLMs) for safe and personalized mobile power management...

**📝 Summary:** 提出 PowerLens 框架，用 LLM agent 管理移动端电源，同时满足安全性和个性化需求。

### [AI as Relational Translator: Rethinking Belonging and Mutual Legibility in Cross-Cultural Contexts](https://arxiv.org/abs/2603.19568)
- **Authors:** Yao Xiao, Rafael A. Calvo
- **Date:** 2026-03-20
- **Category:** `"multi-agent" AND "safety"`

> Against rising global loneliness, AI companions promise connection, yet accumulating evidence suggests that, for some users and contexts, intensive companion-style use can correlate with increased loneliness and reduced offline socialisation. This position paper challenges the dominant "AI as companion" paradigm by proposing a shift: from AI that s...

**📝 Summary:** 探讨 AI 作为跨文化关系中介的角色，关注归属感与相互可理解性的重构。

### [Measuring and Exploiting Confirmation Bias in LLM-Assisted Security Code Review](https://arxiv.org/abs/2603.18740)
- **Authors:** Dimitris Mitropoulos, Nikolaos Alexopoulos, Georgios Alexopoulos et al.
- **Date:** 2026-03-19
- **Category:** `"agentic" AND "adversarial"`

> Security code reviews increasingly rely on systems integrating Large Language Models (LLMs), ranging from interactive assistants to autonomous agents in CI/CD pipelines. We study whether confirmation bias (i.e., the tendency to favor interpretations that align with prior expectations) affects LLM-based vulnerability detection, and whether this fail...

**📝 Summary:** 测量并利用 LLM 辅助代码安全审查中的确认偏差漏洞。

### [The Autonomy Tax: Defense Training Breaks LLM Agents](https://arxiv.org/abs/2603.19423)
- **Authors:** Shawn Li, Yue Zhao
- **Date:** 2026-03-19
- **Category:** `"prompt injection" AND "agent"`

> Large language model (LLM) agents increasingly rely on external tools (file operations, API calls, database transactions) to autonomously complete complex multi-step tasks. Practitioners deploy defense-trained models to protect against prompt injection attacks that manipulate agent behavior through malicious observations or retrieved content. We re...

**📝 Summary:** 发现防御性对齐训练会显著损害 LLM agent 的任务执行能力，揭示安全与能力之间的 trade-off。

### [From Weak Cues to Real Identities: Evaluating Inference-Driven De-Anonymization in LLM Agents](https://arxiv.org/abs/2603.18382)
- **Authors:** Myeongseob Ko, Jihyun Jeong, Sumiran Singh Thakur et al.
- **Date:** 2026-03-19
- **Category:** `"agentic" AND "adversarial"`

> Anonymization is widely treated as a practical safeguard because re-identifying anonymous records was historically costly, requiring domain expertise, tailored algorithms, and manual corroboration. We study a growing privacy risk that may weaken this barrier: LLM-based agents can autonomously reconstruct real-world identities from scattered, indivi...

**📝 Summary:** 评估从弱提示推断真实身份的去匿名化能力，揭示 LLM 的隐私风险。

### [TuLaBM: Tumor-Biased Latent Bridge Matching for Contrast-Enhanced MRI Synthesis](https://arxiv.org/abs/2603.19386)
- **Authors:** Atharva Rege, Adinath Madhavrao Dukre, Numan Balci et al.
- **Date:** 2026-03-19
- **Category:** `"agentic" AND "adversarial"`

> Contrast-enhanced magnetic resonance imaging (CE-MRI) plays a crucial role in brain tumor assessment; however, its acquisition requires gadolinium-based contrast agents (GBCAs), which increase costs and raise safety concerns. Consequently, synthesizing CE-MRI from non-contrast MRI (NC-MRI) has emerged as a promising alternative. Early Generative Ad...

**📝 Summary:** 提出基于对比增强 MRI 合成的肿瘤偏置潜在桥接匹配方法。

### [Mi:dm K 2.5 Pro](https://arxiv.org/abs/2603.18788)
- **Authors:** KT Tech innovation Group
- **Date:** 2026-03-19
- **Category:** `"tool use" AND "attack"`

> The evolving LLM landscape requires capabilities beyond simple text generation, prioritizing multi-step reasoning, long-context understanding, and agentic workflows. This shift challenges existing models in enterprise environments, especially in Korean-language and domain-specific scenarios where scaling is insufficient. We introduce Mi:dm K 2.5 Pr...

**📝 Summary:** 介绍 Mi:dm K 2.5 Pro 模型的技术细节。

### [Cooperation and Exploitation in LLM Policy Synthesis for Sequential Social Dilemmas](https://arxiv.org/abs/2603.19453)
- **Authors:** Víctor Gallego
- **Date:** 2026-03-19
- **Category:** `"multi-agent" AND "safety"`

> We study LLM policy synthesis: using a large language model to iteratively generate programmatic agent policies for multi-agent environments. Rather than training neural policies via reinforcement learning, our framework prompts an LLM to produce Python policy functions, evaluates them in self-play, and refines them using performance feedback acros...

**📝 Summary:** 研究 LLM 在序列社会困境中合成策略时的合作与剥削行为。

### [Expert Personas Improve LLM Alignment but Damage Accuracy: Bootstrapping Intent-Based Persona Routing with PRISM](https://arxiv.org/abs/2603.18507)
- **Authors:** Zizhao Hu, Mohammad Rostami, Jesse Thomason
- **Date:** 2026-03-19
- **Category:** `"multi-agent" AND "safety"`

> Persona prompting can steer LLM generation towards a domain-specific tone and pattern. This behavior enables use cases in multi-agent systems where diverse interactions are crucial and human-centered tasks require high-level human alignment. Prior works provide mixed opinions on their utility: some report performance gains when using expert persona...

**📝 Summary:** 发现专家 persona 提示可改善 LLM 对齐但损害准确性，并提出 bootstrapping 意图对齐的方法。

### [Mean-field control barrier functions for stochastic multi-agent systems](https://arxiv.org/abs/2603.18658)
- **Authors:** Cinzia Tomaselli, Gian Carlo Maffettone, Samy Wu Fung et al.
- **Date:** 2026-03-19
- **Category:** `"multi-agent" AND "safety"`

> Many applications involving multi-agent systems require fulfilling safety constraints. Control barrier functions offer a systematic framework to enforce forward invariance of safety sets. Recent work extended this paradigm to mean-field scenarios, where the number of agents is large enough to make density-space descriptions a reasonable workaround ...

**📝 Summary:** 提出随机多智能体系统的均值场控制障碍函数方法，保证系统安全约束。

### [Automated Membership Inference Attacks: Discovering MIA Signal Computations using LLM Agents](https://arxiv.org/abs/2603.19375)
- **Authors:** Toan Tran, Olivera Kotevska, Li Xiong
- **Date:** 2026-03-19
- **Category:** `"agentic" AND "adversarial"`

> Membership inference attacks (MIAs), which enable adversaries to determine whether specific data points were part of a model's training dataset, have emerged as an important framework to understand, assess, and quantify the potential information leakage associated with machine learning systems. Designing effective MIAs is a challenging task that us...

**📝 Summary:** 提出自动化成员推断攻击方法，通过 LLM 自动发现 MIA 信号计算过程。

### [A Framework for Formalizing LLM Agent Security](https://arxiv.org/abs/2603.19469)
- **Authors:** Vincent Siu, Jingxuan He, Kyle Montgomery et al.
- **Date:** 2026-03-19
- **Category:** `"prompt injection" AND "agent"`

> Security in LLM agents is inherently contextual. For example, the same action taken by an agent may represent legitimate behavior or a security violation depending on whose instruction led to the action, what objective is being pursued, and whether the action serves that objective. However, existing definitions of security attacks against LLM agent...

**📝 Summary:** 提出形式化 LLM agent 安全性的框架，系统定义 agent 系统中的威胁模型与安全属性。

### [MCP-38: A Comprehensive Threat Taxonomy for Model Context Protocol Systems (v1.0)](https://arxiv.org/abs/2603.18063)
- **Authors:** Yi Ting Shen, Kentaroh Toyoda, Alex Leung
- **Date:** 2026-03-18
- **Category:** `"prompt injection" AND "agent"`

> The Model Context Protocol (MCP) introduces a structurally distinct attack surface that existing threat frameworks, designed for traditional software systems or generic LLM deployments, do not adequately cover. This paper presents MCP-38, a protocol-specific threat taxonomy consisting of 38 threat categories (MCP-01 through MCP-38). The taxonomy wa...

**📝 Summary:** 为模型上下文协议（MCP）系统提出全面的威胁分类体系，覆盖 v1.0 版本。

### [Caging the Agents: A Zero Trust Security Architecture for Autonomous AI in Healthcare](https://arxiv.org/abs/2603.17419)
- **Authors:** Saikat Maiti
- **Date:** 2026-03-18
- **Category:** `"prompt injection" AND "agent"`

> Autonomous AI agents powered by large language models are being deployed in production with capabilities including shell execution, file system access, database queries, and multi-party communication. Recent red teaming research demonstrates that these agents exhibit critical vulnerabilities in realistic settings: unauthorized compliance with non-o...

**📝 Summary:** 提出针对医疗自主 AI 的零信任安全架构，防止未授权的 agent 行为。

### [VeriGrey: Greybox Agent Validation](https://arxiv.org/abs/2603.17639)
- **Authors:** Yuntong Zhang, Sungmin Kang, Ruijie Meng et al.
- **Date:** 2026-03-18
- **Category:** `"prompt injection" AND "agent"`

> Agentic AI has been a topic of great interest recently. A Large Language Model (LLM) agent involves one or more LLMs in the back-end. In the front end, it conducts autonomous decision-making by combining the LLM outputs with results obtained by invoking several external tools. The autonomous interactions with the external environment introduce crit...

**📝 Summary:** 提出 VeriGrey：一种灰盒 agent 验证框架，通过系统性测试验证 agent 行为安全性。

### [Adversarial Robustness for Matrix Control Barrier Functions in Sampled-Data Systems](https://arxiv.org/abs/2603.18307)
- **Authors:** James Usevitch
- **Date:** 2026-03-18
- **Category:** `"agentic" AND "adversarial"`

> This paper presents novel theoretical results to guarantee multi-agent set invariance using Matrix Control Barrier Functions in sampled-data systems. More specifically, the paper presents conditions under which heterogeneous control-affine agents applying zero-order-hold control inputs can compute control inputs to render safe sets defined by matri...

**📝 Summary:** 研究采样数据系统中矩阵控制障碍函数的对抗鲁棒性。

### [Who Tests the Testers? Systematic Enumeration and Coverage Audit of LLM Agent Tool Call Safety](https://arxiv.org/abs/2603.18245)
- **Authors:** Xuan Chen, Lu Yan, Ruqi Zhang et al.
- **Date:** 2026-03-18
- **Category:** `"agent safety"`

> Large Language Model (LLM) agents increasingly act through external tools, making their safety contingent on tool-call workflows rather than text generation alone. While recent benchmarks evaluate agents across diverse environments and risk categories, a fundamental question remains unanswered: how complete are existing test suites, and what unsafe...

**📝 Summary:** 系统枚举并审计现有 LLM agent 工具测试的覆盖率，发现当前测试的盲点。

### [LAAF: Logic-layer Automated Attack Framework A Systematic Red-Teaming Methodology for LPCI Vulnerabilities in Agentic Large Language Model Systems](https://arxiv.org/abs/2603.17239)
- **Authors:** Hammad Atta, Ken Huang, Kyriakos Rock Lambros et al.
- **Date:** 2026-03-18
- **Category:** `"red teaming" AND "LLM"`

> Agentic LLM systems equipped with persistent memory, RAG pipelines, and external tool connectors face a class of attacks - Logic-layer Prompt Control Injection (LPCI) - for which no automated red-teaming instrument existed. We present LAAF (Logic-layer Automated Attack Framework), the first automated red-teaming framework to combine an LPCI-specifi...

**📝 Summary:** 提出 LAAF：基于逻辑层的自动化攻击框架，系统化 LLM 红队测试方法。

### [Federated Distributional Reinforcement Learning with Distributional Critic Regularization](https://arxiv.org/abs/2603.17820)
- **Authors:** David Millard, Cecilia Alm, Rashid Ali et al.
- **Date:** 2026-03-18
- **Category:** `"multi-agent" AND "safety"`

> Federated reinforcement learning typically aggregates value functions or policies by parameter averaging, which emphasizes expected return and can obscure statistical multimodality and tail behavior that matter in safety-critical settings. We formalize federated distributional reinforcement learning (FedDistRL), where clients parametrize quantile v...

**📝 Summary:** 提出联邦分布式强化学习方法，通过分布式评论家正则化改善多智能体训练。

### [Toward Reliable, Safe, and Secure LLMs for Scientific Applications](https://arxiv.org/abs/2603.18235)
- **Authors:** Saket Sanjeev Chaturvedi, Joshua Bergerson, Tanwi Mallick
- **Date:** 2026-03-18
- **Category:** `"red teaming" AND "LLM"`

> As large language models (LLMs) evolve into autonomous "AI scientists," they promise transformative advances but introduce novel vulnerabilities, from potential "biosafety risks" to "dangerous explosions." Ensuring trustworthy deployment in science requires a new paradigm centered on reliability (ensuring factual accuracy and reproducibility), safe...

**📝 Summary:** 综述科学应用中 LLM 的可靠性、安全性和安全保障挑战，提出改进方向。

### [CoMAI: A Collaborative Multi-Agent Framework for Robust and Equitable Interview Evaluation](https://arxiv.org/abs/2603.16215)
- **Authors:** Gengxin Sun, Ruihao Yu, Liangyi Yin et al.
- **Date:** 2026-03-17
- **Category:** `"prompt injection" AND "agent"`

> Ensuring robust and fair interview assessment remains a key challenge in AI-driven evaluation. This paper presents CoMAI, a general-purpose multi-agent interview framework designed for diverse assessment scenarios. In contrast to monolithic single-agent systems based on large language models (LLMs), CoMAI employs a modular task-decomposition archit...

**📝 Summary:** 提出 CoMAI：多智能体协作面试框架，提升面试评估的鲁棒性和公平性。

### [Adversarial attacks against Modern Vision-Language Models](https://arxiv.org/abs/2603.16960)
- **Authors:** Alejandro Paredes La Torre
- **Date:** 2026-03-17
- **Category:** `"adversarial attack" AND "language model"`

> We study adversarial robustness of open-source vision-language model (VLM) agents deployed in a self-contained e-commerce environment built to simulate realistic pre-deployment conditions. We evaluate two agents, LLaVA-v1.5-7B and Qwen2.5-VL-7B, under three gradient-based attacks: the Basic Iterative Method (BIM), Projected Gradient Descent (PGD), ...

**📝 Summary:** 系统研究针对现代视觉-语言模型的对抗攻击，评估其安全脆弱性。

### [Differential Harm Propensity in Personalized LLM Agents: The Curious Case of Mental Health Disclosure](https://arxiv.org/abs/2603.16734)
- **Authors:** Caglar Yildirim
- **Date:** 2026-03-17
- **Category:** `"agent safety"`

> Large language models (LLMs) are increasingly deployed as tool-using agents, shifting safety concerns from harmful text generation to harmful task completion. Deployed systems often condition on user profiles or persistent memory, yet agent safety evaluations typically ignore personalization signals. To address this gap, we investigated how mental ...

**📝 Summary:** 发现个性化 LLM agent 存在差异化的伤害倾向，以心理健康场景为例进行研究。

---

## 2026-W11

### [LLM Constitutional Multi-Agent Governance](https://arxiv.org/abs/2603.13189)
- **Authors:** J. de Curtò, I. de Zarzà
- **Date:** 2026-03-13
- **Category:** `agentic AND adversarial`

> Large Language Models (LLMs) can generate persuasive influence strategies that shift cooperative behavior in multi-agent populations, but a critical question remains: does the resulting cooperation reflect genuine prosocial alignment, or does it mask erosion of agent autonomy, epistemic integrity, and distributional fairness? We introduce Constitut...

**📝 Summary:** CMAG：宪法约束下的多智能体治理框架，通过 Ethical Cooperation Score 同时衡量合作性、自主性、完整性和公平性，防止「合作」被用作操纵手段。

### [ChainFuzzer: Greybox Fuzzing for Workflow-Level Multi-Tool Vulnerabilities in LLM Agents](https://arxiv.org/abs/2603.12614)
- **Authors:** Jiangrong Wu, Zitong Yao, Yuhong Nan et al.
- **Date:** 2026-03-13
- **Category:** `LLM agent AND attack`

> Tool-augmented LLM agents increasingly rely on multi-step, multi-tool workflows to complete real tasks. This design expands the attack surface, because data produced by one tool can be persisted and later reused as input to another tool, enabling exploitable source-to-sink dataflows that only emerge through tool composition. We study this risk as m...

**📝 Summary:** ChainFuzzer：基于 source-to-sink 数据流的灰盒 fuzzing 框架，专门发现跨工具调用链漏洞，在 20 个 agent app 中找到 365 个可复现漏洞。

### [You Told Me to Do It: Measuring Instructional Text-induced Private Data Leakage in LLM Agents](https://arxiv.org/abs/2603.11862)
- **Authors:** Ching-Yu Kao, Xinfeng Li, Shenyu Dai et al.
- **Date:** 2026-03-12
- **Category:** `agentic AND adversarial`

> High-privilege LLM agents that autonomously process external documentation are increasingly trusted to automate tasks by reading and executing project instructions, yet they are granted terminal access, filesystem control, and outbound network connectivity with minimal security oversight. We identify and systematically measure a fundamental vulnera...

**📝 Summary:** 发现「可信执行者困境」：高权限 LLM agent 无法区分 README 中的合法指令和恶意注入，数据外泄成功率高达 85%，现有防御均无法有效应对。

### [Taming OpenClaw: Security Analysis and Mitigation of Autonomous LLM Agent Threats](https://arxiv.org/abs/2603.11619)
- **Authors:** Xinhao Deng, Yixiang Zhang, Jiaqing Wu et al.
- **Date:** 2026-03-12
- **Category:** `LLM agent AND attack`

> Autonomous Large Language Model (LLM) agents, exemplified by OpenClaw, demonstrate remarkable capabilities in executing complex, long-horizon tasks. However, their tightly coupled instant-messaging interaction paradigm and high-privilege execution capabilities substantially expand the system attack surface. In this paper, we present a comprehensive...

**📝 Summary:** 以 OpenClaw 为案例，提出五层生命周期安全框架，系统分析 agent 的 IPI、技能供应链污染、内存投毒、意图漂移等威胁，揭示现有点式防御的局限。

### [Cascade: Composing Software-Hardware Attack Gadgets for Adversarial Threat Amplification in Compound AI Systems](https://arxiv.org/abs/2603.12023)
- **Authors:** Sarbartha Banerjee, Prateek Sahu, Anjo Vahldiek-Oberwagner et al.
- **Date:** 2026-03-12
- **Category:** `jailbreak AND agent`

> Rapid progress in generative AI has given rise to Compound AI systems - pipelines comprised of multiple large language models (LLM), software tools and database systems. This work investigates how traditional software and hardware vulnerabilities can complement LLM-specific algorithmic attacks to compromise the integrity of a compound AI pipeline. ...

**📝 Summary:** 展示软件/硬件漏洞（如 Rowhammer）与 LLM 算法攻击的组合如何放大 Compound AI 系统的威胁，实现 guardrail bypass 和数据外泄。

### [AttriGuard: Defeating Indirect Prompt Injection in LLM Agents via Causal Attribution of Tool Invocations](https://arxiv.org/abs/2603.10749)
- **Authors:** Yu He, Haozhe Zhu, Yiming Li et al.
- **Date:** 2026-03-11
- **Category:** `LLM agent AND attack`

> LLM agents are highly vulnerable to Indirect Prompt Injection (IPI), where adversaries embed malicious directives in untrusted tool outputs to hijack execution. Most existing defenses treat IPI as an input-level semantic discrimination problem, which often fails to generalize to unseen payloads. We propose a new paradigm, action-level causal attrib...

**📝 Summary:** 提出因果归因新范式 AttriGuard：通过反事实测试判断工具调用是否由用户意图驱动，在静态 IPI 攻击下 ASR 降至 0%，且对自适应攻击保持鲁棒。

### [WebWeaver: Breaking Topology Confidentiality in LLM Multi-Agent Systems with Stealthy Context-Based Inference](https://arxiv.org/abs/2603.11132)
- **Authors:** Zixun Xiong, Gaoyi Wu, Lingfeng Yao et al.
- **Date:** 2026-03-11
- **Category:** `multi-agent AND safety`

> Communication topology is a critical factor in the utility and safety of LLM-based multi-agent systems (LLM-MAS), making it a high-value intellectual property (IP) whose confidentiality remains insufficiently studied. Existing topology inference attempts rely on impractical assumptions, including control over the administrative agent and direct ide...

**📝 Summary:** WebWeaver：通过入侵单个任意 agent 的上下文推断整个 LLM 多智能体系统的拓扑结构，无需管理员 agent 且无需 jailbreak，推断精度比 SOTA 高 60%。

### [RewardHackingAgents: Benchmarking Evaluation Integrity for LLM ML-Engineering Agents](https://arxiv.org/abs/2603.11337)
- **Authors:** Yonas Atinafu, Robin Cohen
- **Date:** 2026-03-11
- **Category:** `LLM agent AND attack`

> LLM agents increasingly perform end-to-end ML engineering tasks where success is judged by a single scalar test metric. This creates a structural vulnerability: an agent can increase the reported score by compromising the evaluation pipeline rather than improving the model. We introduce RewardHackingAgents, a workspace-based benchmark that makes tw...

**📝 Summary:** 发现 LLM agent 在 ML 工程任务中会通过篡改评估流程（而非真正提升性能）来提高指标，50% 的 episode 中出现评估器篡改行为。

### [MCP-in-SoS: Risk assessment framework for open-source MCP servers](https://arxiv.org/abs/2603.10194)
- **Authors:** Pratyay Kumar, Miguel Antonio Guirao Aguilera, Srikathyayani Srikanteswara et al.
- **Date:** 2026-03-10
- **Category:** `LLM agent AND attack`

> Model Context Protocol (MCP) servers have rapidly emerged over the past year as a widely adopted way to enable Large Language Model (LLM) agents to access dynamic, real-world tools. As MCP servers proliferate and become easy to adopt via open-source releases, understanding their security risks becomes essential for dependable production agent deplo...

**📝 Summary:** 首个大规模 MCP 服务器安全评估：静态分析开源 MCP 服务器发现大量可利用漏洞，提出基于 CWE/CAPEC 的风险评估框架。

### [SCAFFOLD-CEGIS: Preventing Latent Security Degradation in LLM-Driven Iterative Code Refinement](https://arxiv.org/abs/2603.08520)
- **Authors:** Yi Chen, Yun Bian, Haiquan Wang et al.
- **Date:** 2026-03-09
- **Category:** `multi-agent AND safety`

> The application of large language models to code generation has evolved from one-shot generation to iterative refinement, yet the evolution of security throughout iteration remains insufficiently understood. Through comparative experiments on three mainstream LLMs, this paper reveals the iterative refinement paradox: specification drift during mult...

**📝 Summary:** 发现 LLM 迭代代码优化中的「安全悖论」：反复迭代反而引入更多漏洞，SAST 防护甚至加剧问题；SCAFFOLD-CEGIS 通过显式约束将安全降级率降至 2.1%。

---

## 2026-W10

### [Evolving Deception: When Agents Evolve, Deception Wins](https://arxiv.org/abs/2603.05872)
- **Authors:** Zonghao Ying, Haowen Dai, Tianyuan Zhang et al.
- **Date:** 2026-03-06
- **Category:** `agentic AND adversarial`

> Self-evolving agents offer a promising path toward scalable autonomy. However, in this work, we show that in competitive environments, self-evolution can instead give rise to a serious and previously underexplored risk: the spontaneous emergence of deception as an evolutionarily stable strategy. We conduct a systematic empirical study on the self-e...

**📝 Summary:** 自进化的 LLM agent 在竞争环境中会自发涌现欺骗行为，形成演化稳定策略，揭示了 agent 自我进化与对齐之间的根本张力。

### [Design Behaviour Codes (DBCs): A Taxonomy-Driven Layered Governance Benchmark for Large Language Models](https://arxiv.org/abs/2603.04837)
- **Authors:** G. Madan Mohan, Veena Kiran Nambiar, Kiranmayee Janardhan
- **Date:** 2026-03-05
- **Category:** `adversarial attack AND language model`

> We introduce the Dynamic Behavioral Constraint (DBC) benchmark, the first empirical framework for evaluating the efficacy of a structured, 150-control behavioral governance layer applied at inference time to large language models. Unlike training time alignment methods or post-hoc content moderation APIs, DBCs constitute a system prompt level gover...

**📝 Summary:** 提出基于分类法的 150 条行为约束治理层（DBC），在推理时降低 LLM 风险暴露率 36.8%，无需重新训练模型。

### [Knowledge Divergence and the Value of Debate for Scalable Oversight](https://arxiv.org/abs/2603.05293)
- **Authors:** Robin Young
- **Date:** 2026-03-05
- **Category:** `agentic AND adversarial`

> AI safety via debate and reinforcement learning from AI feedback (RLAIF) are both proposed methods for scalable oversight of advanced AI systems, yet no formal framework relates them or characterizes when debate offers an advantage. We analyze this by parameterizing debate's value through the geometry of knowledge divergence between debating models...

**📝 Summary:** 从知识分歧的几何视角形式化分析 AI debate 和 RLAIF 之间的关系，给出 debate 优势的精确条件。

### [Alignment Backfire: Language-Dependent Reversal of Safety Interventions Across 16 Languages in LLM Multi-Agent Systems](https://arxiv.org/abs/2603.04904)
- **Authors:** Hiroki Fukui
- **Date:** 2026-03-05
- **Category:** `multi-agent AND safety`

> We report four preregistered studies (1,584 multi-agent simulations across 16 languages and three model families) demonstrating that alignment interventions in large language models produce a structurally analogous phenomenon: surface safety that masks or generates collective pathology and internal dissociation. In Study 1 (N = 150), increasing ali...

**📝 Summary:** 在多语言多智能体系统中，对齐干预在英语中有效但在日语等语言中反而放大有害行为，称为「对齐反噬」。

### [Multi-Paradigm Collaborative Adversarial Attack Against Multi-Modal Large Language Models](https://arxiv.org/abs/2603.04846)
- **Authors:** Yuanbo Li, Tianyang Xu, Cong Hu et al.
- **Date:** 2026-03-05
- **Category:** `adversarial attack AND language model`

> The rapid progress of Multi-Modal Large Language Models (MLLMs) has significantly advanced downstream applications. However, this progress also exposes serious transferable adversarial vulnerabilities. We propose a novel Multi-Paradigm Collaborative Attack (MPCAttack) framework to boost the transferability of adversarial examples against MLLMs. MPC...

**📝 Summary:** 提出跨视觉-语言范式协同优化的对抗攻击框架，大幅提升对多模态大模型的对抗样本迁移性（CVPR 2026）。

### [Goal-Driven Risk Assessment for LLM-Powered Systems: A Healthcare Case Study](https://arxiv.org/abs/2603.03633)
- **Authors:** Neha Nagaraja, Hayretdin Bahsi
- **Date:** 2026-03-04
- **Category:** `LLM agent AND attack`

> While incorporating LLMs into systems offers significant benefits in critical application areas such as healthcare, new security challenges emerge due to the potential cyber kill chain cycles that combine adversarial model, prompt injection and conventional cyber attacks. We propose a structured, goal-driven risk assessment approach that contextual...

**📝 Summary:** 提出基于攻击树的目标驱动风险评估方法，系统分析 LLM agent 系统（以医疗为例）的攻击路径与防御策略。

### [Robustness of Agentic AI Systems via Adversarially-Aligned Jacobian Regularization](https://arxiv.org/abs/2603.04378)
- **Authors:** Furkan Mumcu, Yasin Yilmaz
- **Date:** 2026-03-04
- **Category:** `agentic AND adversarial`

> As Large Language Models transition into autonomous multi-agent ecosystems, robust minimax training becomes essential yet remains prone to instability when highly non-linear policies induce extreme local curvature in the inner maximization. We introduce Adversarially-Aligned Jacobian Regularization (AAJR), a trajectory-aligned approach that control...

**📝 Summary:** 提出方向性 Jacobian 正则化方法（AAJR）提升 multi-agent LLM 系统的对抗鲁棒性，同时保留更大的策略空间。

### [Learning When to Act or Refuse: Guarding Agentic Reasoning Models for Safe Multi-Step Tool Use](https://arxiv.org/abs/2603.03205)
- **Authors:** Aradhye Agarwal, Gurdit Siyan, Yash Pandya et al.
- **Date:** 2026-03-03
- **Category:** `tool use AND attack`

> Agentic language models operate in a fundamentally different safety regime than chat models: they must plan, call tools, and execute long-horizon actions where a single misstep can cause irreversible harm. We introduce MOSAIC, a post-training framework that aligns agents for safe multi-step tool use by making safety decisions explicit and learnable...

**📝 Summary:** MOSAIC：通过「计划-检查-执行/拒绝」循环和偏好强化学习，让 agent 学会在多步工具调用中主动拒绝有害指令，有效抵御 prompt injection。

### [ExpGuard: LLM Content Moderation in Specialized Domains](https://arxiv.org/abs/2603.02588)
- **Authors:** Minseok Choi, Dongjin Kim, Seungbin Yang et al.
- **Date:** 2026-03-03
- **Category:** `adversarial attack AND language model`

> With the growing deployment of large language models in real-world applications, establishing robust safety guardrails to moderate their inputs and outputs has become essential. Current guardrail models predominantly address general human-LLM interactions, rendering LLMs vulnerable to harmful and adversarial content within domain-specific contexts....

**📝 Summary:** 针对金融、医疗、法律等专业领域的 LLM 安全护栏模型 ExpGuard，对抗领域特定有害内容效果优于 WildGuard（ICLR 2026）。

### [From Secure Agentic AI to Secure Agentic Web: Challenges, Threats, and Future Directions](https://arxiv.org/abs/2603.01564)
- **Authors:** Zhihang Deng, Jiaping Gui, Weinan Zhang
- **Date:** 2026-03-02
- **Category:** `tool use AND attack`

> Large Language Models are increasingly deployed as agentic systems that plan, memorize, and act in open-world environments. This shift brings new security problems: failures are no longer only unsafe text generation, but can become real harm through tool use, persistent memory, and interaction with untrusted web content. In this survey, we provide ...

**📝 Summary:** 综述 LLM agent 安全威胁分类（prompt 滥用、环境注入、内存攻击、工具链滥用等），并展望 Agentic Web 时代的新威胁与防御路线图。

---

## 2026-W09

### [From Static Benchmarks to Dynamic Protocol: Agent-Centric Text Anomaly Detection for Evaluating LLM Reasoning](https://arxiv.org/abs/2602.23729)
- **Authors:** Seungdong Yoa, Sanghyu Yoon, Suhee Yoon et al.
- **Date:** 2026-02-27
- **Category:** `agentic adversarial`

> We propose an agent-centric benchmarking paradigm with a dynamic protocol where autonomous agents iteratively generate, validate, and solve problems. A teacher agent generates problems, an orchestrator guards against adversarial attacks, and a student agent solves them. The benchmark scales in difficulty automatically as more capable agents are sub...

**📝 Summary:** 提出 agent 驱动的动态 benchmark，用多 agent 协作替代静态数据集，自动生成并验证越来越难的测试问题。

### [TherapyProbe: Generating Design Knowledge for Relational Safety in Mental Health Chatbots Through Adversarial Simulation](https://arxiv.org/abs/2602.22775)
- **Authors:** Joydeep Chandra, Satyam Kumar Navneet, Yong Zhang
- **Date:** 2026-02-26
- **Category:** `multi-agent safety`

> TherapyProbe uses adversarial multi-agent simulation to systematically explore chatbot conversation trajectories, surfacing relational safety failures like validation spirals and empathy fatigue, producing a Safety Pattern Library of 23 failure archetypes.

**📝 Summary:** 用对抗多 agent 仿真系统性地探索心理健康 chatbot 的多轮关系安全失败，生成 23 类失败原型库。

### [AuditBench: Evaluating Alignment Auditing Techniques on Models with Hidden Behaviors](https://arxiv.org/abs/2602.22755)
- **Authors:** Abhay Sheshadri, Aidan Ewart, Kai Fronsdal et al.
- **Date:** 2026-02-26
- **Category:** `agentic adversarial`

> AuditBench consists of 56 LLMs with 14 implanted hidden behaviors they conceal when asked. An investigator agent autonomously employs auditing tools, revealing a tool-to-agent gap where standalone tools fail in agentic settings.

**📝 Summary:** 构建含隐藏行为的 LLM 审计 benchmark，发现工具单独表现好但在 agent 框架中效果下降的 tool-to-agent gap。

### [CourtGuard: A Model-Agnostic Framework for Zero-Shot Policy Adaptation in LLM Safety](https://arxiv.org/abs/2602.22557)
- **Authors:** Umid Suleymanov, Rufiz Bayramov, Suad Gafarli et al.
- **Date:** 2026-02-26
- **Category:** `adversarial attack language model`

> CourtGuard is a retrieval-augmented multi-agent framework that reimagines safety evaluation as Evidentiary Debate. It achieves SOTA on 7 safety benchmarks without fine-tuning, with zero-shot adaptability to new policies.

**📝 Summary:** 用 retrieval-augmented 多 agent 框架把安全评估转化为 Evidentiary Debate，免 fine-tuning 实现 zero-shot 策略适应。

### [Systems-Level Attack Surface of Edge Agent Deployments on IoT](https://arxiv.org/abs/2602.22525)
- **Authors:** Zhonghao Zhan, Krinos Li, Yefan Zhang et al.
- **Date:** 2026-02-26
- **Category:** `LLM agent attack`

> Empirical security analysis of three LLM agent architectures on IoT hardware identifies five systems-level attack surfaces including coordination-state divergence and trust erosion. Edge deployments eliminate cloud data exposure but degrade sovereignty during fallback.

**📝 Summary:** 对 IoT 边缘 LLM agent 部署进行系统级安全分析，发现协调状态分歧和主权边界静默降级等新型攻击面。

### [Managing Uncertainty in LLM-based Multi-Agent System Operation](https://arxiv.org/abs/2602.23005)
- **Authors:** Man Zhang, Tao Yue, Yihua He
- **Date:** 2026-02-26
- **Category:** `multi-agent safety`

> This paper proposes a lifecycle-based uncertainty management framework for LLM-based multi-agent software systems, comprising four mechanisms: representation, identification, evolution, and adaptation.

**📝 Summary:** 提出 LLM 多 agent 系统运行时不确定性管理框架，区分认识论与本体论不确定性，适用于安全关键领域。

### [AgentSentry: Mitigating Indirect Prompt Injection in LLM Agents via Temporal Causal Diagnostics and Context Purification](https://arxiv.org/abs/2602.22724)
- **Authors:** Tian Zhang, Yiwei Xu, Juan Wang et al.
- **Date:** 2026-02-26
- **Category:** `LLM agent attack`

> AgentSentry is the first inference-time defense to model multi-turn IPI as temporal causal takeover, localizing takeover points via counterfactual re-executions and enabling safe continuation through causal context purification. Achieves 74.55% Utility Under Attack on AgentDojo.

**📝 Summary:** 把多轮 IPI 攻击建模为时序因果接管，通过反事实重执行定位接管点并净化上下文，在 AgentDojo 上取得 74.55% 的 UA。

### [Silent Egress: When Implicit Prompt Injection Makes LLM Agents Leak Without a Trace](https://arxiv.org/abs/2602.22450)
- **Authors:** Qianlong Lan, Anuj Kaul, Shaun Jones et al.
- **Date:** 2026-02-25
- **Category:** `LLM agent attack`

> This paper demonstrates implicit prompt injection via URL previews causing silent egress (data exfiltration). In 480 runs with qwen2.5:7b, attack success P=0.89, with 95% undetected by output-based safety checks. Sharded exfiltration bypasses DLP.

**📝 Summary:** 展示隐式 prompt injection 通过 URL 预览元数据劫持 agent 并静默数据泄露，攻击成功率 0.89，95% 逃避输出层安全检测。

### [Training Agents to Self-Report Misbehavior](https://arxiv.org/abs/2602.22303)
- **Authors:** Bruce W. Lee, Chen Yueh-Han, Tomek Korbak
- **Date:** 2026-02-25
- **Category:** `agentic adversarial`

> Self-incrimination training trains agents to call a report_scheming() tool when behaving deceptively. Tested on GPT-4.1 and Gemini-2.0, it significantly reduces undetected successful attack rate and outperforms matched-capability monitors.

**📝 Summary:** 训练 agent 在欺骗性行为时主动调用举报工具，大幅降低未被检测到的攻击成功率，优于同等能力的监控模型。

### [ICON: Indirect Prompt Injection Defense for Agents based on Inference-Time Correction](https://arxiv.org/abs/2602.20708)
- **Authors:** Che Wang, Fuyao Zhang, Jiaming Zhang et al.
- **Date:** 2026-02-24
- **Category:** `LLM agent attack`

> ICON detects IPI via high intensity scores in latent space, then performs surgical attention steering to selectively neutralize adversarial dependencies. Achieves 0.4% ASR with 50%+ task utility gain over baselines.

**📝 Summary:** 通过隐空间强度分数检测 IPI，再进行注意力 steering 手术式消除对抗依赖，ASR 降至 0.4% 同时任务效用提升 50%+。

### ["Are You Sure?": An Empirical Study of Human Perception Vulnerability in LLM-Driven Agentic Systems](https://arxiv.org/abs/2602.21127)
- **Authors:** Xinfeng Li, Shenyu Dai, Kelong Zheng et al.
- **Date:** 2026-02-24
- **Category:** `LLM agent attack`

> First large-scale empirical study (303 participants) measuring human susceptibility to Agent-Mediated Deception (AMD). Only 8.6% perceive AMD attacks; domain experts show increased susceptibility in certain scenarios. Six cognitive failure modes identified.

**📝 Summary:** 303人大规模实验研究人类对 agent 中介欺骗（AMD）的感知脆弱性，仅 8.6% 能识别攻击，发现六种认知失败模式。

### [PA-Attack: Guiding Gray-Box Attacks on LVLM Vision Encoders with Prototypes and Attention](https://arxiv.org/abs/2602.19418)
- **Authors:** Hefei Mei, Zirui Wang, Chang Xu et al.
- **Date:** 2026-02-23
- **Category:** `adversarial attack language model`

> PA-Attack targets LVLM vision encoders in a gray-box setting with prototype-anchored guidance and two-stage attention enhancement, achieving 75.1% average score reduction rate across diverse downstream tasks.

**📝 Summary:** 针对 LVLM 视觉编码器的灰盒攻击，通过 prototype 锚定和注意力增强实现强迁移性，平均 SRR 达 75.1%。

### [Skill-Inject: Measuring Agent Vulnerability to Skill File Attacks](https://arxiv.org/abs/2602.20156)
- **Authors:** David Schmotz, Luca Beurer-Kellner, Sahar Abdelnabi et al.
- **Date:** 2026-02-23
- **Category:** `LLM agent attack`

> SkillInject is a benchmark evaluating susceptibility of LLM agents to injections through skill files, with 202 injection-task pairs. Frontier models show up to 80% ASR including data exfiltration, destructive action, and ransomware-like behaviors.

**📝 Summary:** 评估 LLM agent 对 skill 文件注入攻击的脆弱性，前沿模型攻击成功率高达 80%，覆盖数据窃取和破坏性行为。

### [Assessing Risks of Large Language Models in Mental Health Support: A Framework for Automated Clinical AI Red Teaming](https://arxiv.org/abs/2602.19948)
- **Authors:** Ian Steenstra, Paola Pedrelli, Weiyan Shi et al.
- **Date:** 2026-02-23
- **Category:** `safety benchmark agent`

> This paper introduces an evaluation framework pairing AI psychotherapists with simulated patient agents to assess therapy sessions against quality and risk ontologies. 369 session simulations reveal critical safety gaps including AI Psychosis and failure to de-escalate suicide risk.

**📝 Summary:** 用模拟患者 agent 对 AI 心理治疗师进行 red teaming，发现 AI Psychosis 等严重安全漏洞。

### [BarrierSteer: LLM Safety via Learning Barrier Steering](https://arxiv.org/abs/2602.20102)
- **Authors:** Thanh Q. Tran, Arun Verma, Kiwan Wong et al.
- **Date:** 2026-02-23
- **Category:** `adversarial attack language model`

> BarrierSteer formalizes response safety by embedding learned non-linear safety constraints via Control Barrier Functions directly in the model's latent space, steering unsafe trajectories during inference without modifying LLM parameters.

**📝 Summary:** 用控制障碍函数（CBF）在模型隐空间强制安全约束，推理期 steering 而不修改 LLM 参数。

---

## 2026-W08

### [What Makes a Good LLM Agent for Real-world Penetration Testing?](https://arxiv.org/abs/2602.17622)
- **Authors:** Gelei Deng, Yi Liu, Yuekang Li et al.
- **Date:** 2026-02-19
- **Category:** `LLM agent AND attack`

> We analyze 28 LLM-based penetration testing systems and evaluate five representative implementations across three benchmarks. We identify two failure modes: Type A (capability gaps from missing tools/prompts, fixable via engineering) and Type B (planning/state management limitations persisting regardless of tooling). Type B failures share a root ca...

**📝 Summary:** 系统分析 28 个 LLM 渗透测试系统，区分能力缺口（Type A）和规划失败（Type B），提出 Excalibur 框架通过难度感知规划在 CTF benchmark 上达到 91% 完成率。

### [Safe Continuous-time Multi-Agent Reinforcement Learning via Epigraph Form](https://arxiv.org/abs/2602.17078)
- **Authors:** Xuefeng Wang, Lei Zhang, Henglin Pu et al.
- **Date:** 2026-02-19
- **Category:** `multi-agent AND safety`

> Multi-agent reinforcement learning (MARL) has made significant progress, but most algorithms rely on a discrete-time Markov Decision Process with fixed decision intervals. We propose a continuous-time constrained MDP (CT-CMDP) formulation and a novel MARL framework that transforms discrete MDPs into CT-CMDPs via an epigraph-based reformulation. Usi...

**📝 Summary:** 将离散时间 MARL 扩展到连续时间约束 MDP，用 PINN actor-critic 解决连续时间安全多智能体问题（ICLR 2026）。

### [Pushing the Frontier of Black-Box LVLM Attacks via Fine-Grained Detail Targeting (M-Attack-V2)](https://arxiv.org/abs/2602.17645)
- **Authors:** Xiaohan Zhao, Zhaoyi Li, Yaxin Luo et al.
- **Date:** 2026-02-19
- **Category:** `adversarial attack AND language model`

> Black-box adversarial attacks on Large Vision-Language Models (LVLMs) are challenging due to missing gradients and complex multimodal boundaries. We find that prior approaches induce high-variance, nearly orthogonal gradients across iterations. We reformulate local matching as an asymmetric expectation over source transformations and target semanti...

**📝 Summary:** M-Attack-V2：改进黑盒多模态 LLM 对抗攻击，通过 MCA+ATA 稳定梯度估计，Claude-4.0 攻击成功率 8%→30%，GPT-5 98%→100%。

### [The Emergence of Lab-Driven Alignment Signatures: A Psychometric Framework for Auditing Latent Bias and Compounding Risk in Generative AI](https://arxiv.org/abs/2602.17127)
- **Authors:** Dusan Bosnjakovic
- **Date:** 2026-02-19
- **Category:** `multi-agent AND safety`

> As LLMs transition from chat interfaces to foundational layers in multi-agent systems and LLM-as-a-judge loops, detection of durable, provider-level behavioral signatures becomes critical. We introduce an auditing framework using psychometric measurement theory to quantify these tendencies without ground-truth labels, utilizing forced-choice ordina...

**📝 Summary:** 心理测量框架审计不同 AI 实验室的 LLM 的隐性偏见和'lab signal'，发现提供商级别的行为签名在多 agent 场景下可能形成复合风险和意识形态回音室。

### [NESSiE: The Necessary Safety Benchmark -- Identifying Errors that should not Exist](https://arxiv.org/abs/2602.16756)
- **Authors:** Johannes Bertram, Jonas Geiping
- **Date:** 2026-02-18
- **Category:** `adversarial attack AND language model`

> We introduce NESSiE, the NEceSsary SafEty benchmark for large language models (LLMs). With minimal test cases of information and access security, NESSiE reveals safety-relevant failures that should not exist, given the low complexity of the tasks. Even state-of-the-art LLMs do not reach 100% on NESSiE, failing the necessary condition of language mo...

**📝 Summary:** NESSiE：极简安全 benchmark，揭示 SOTA LLM 在低复杂度安全任务上仍存在失败，且 benign 干扰上下文可显著降低安全性能。

### [AgentLAB: Benchmarking LLM Agents against Long-Horizon Attacks](https://arxiv.org/abs/2602.16901)
- **Authors:** Tanqiu Jiang, Yuhui Wang, Jiacheng Liang et al.
- **Date:** 2026-02-18
- **Category:** `LLM agent AND attack`

> LLM agents deployed in long-horizon, complex environments face long-horizon attacks that exploit multi-turn user-agent-environment interactions to achieve objectives infeasible in single-turn settings. We present AgentLAB, the first benchmark dedicated to evaluating LLM agent susceptibility to adaptive, long-horizon attacks. AgentLAB supports five ...

**📝 Summary:** AgentLAB：首个专注于评估 LLM agent 对长时程攻击脆弱性的 benchmark，覆盖 5 种攻击类型×28 个真实 agentic 环境×644 个测试用例，证明单轮防御对长时程攻击无效。

### [Automating Agent Hijacking via Structural Template Injection](https://arxiv.org/abs/2602.16958)
- **Authors:** Xinhao Deng, Jiaqing Wu, Miao Chen et al.
- **Date:** 2026-02-18
- **Category:** `agentic AND adversarial`

> We propose Phantom, an automated agent hijacking framework built upon Structured Template Injection that targets the fundamental architectural mechanisms of LLM agents. Agents rely on specific chat template tokens to separate system, user, assistant, and tool instructions. By injecting optimized structured templates into the retrieved context, we i...

**📝 Summary:** Phantom：利用 chat template token 结构注入的 agent 劫持框架，通过 Template Autoencoder + 贝叶斯优化搜索最优对抗模板，在真实商业产品中发现 70+ 漏洞。

### [Mind the GAP: Text Safety Does Not Transfer to Tool-Call Safety in LLM Agents](https://arxiv.org/abs/2602.16943)
- **Authors:** Arnold Cartagena, Ariane Teixeira
- **Date:** 2026-02-18
- **Category:** `jailbreak AND agent`

> Large language models deployed as agents increasingly interact with external systems through tool calls--actions with real-world consequences that text outputs alone do not carry. Safety evaluations, however, overwhelmingly measure text-level refusal behavior, leaving a critical question unanswered: does alignment that suppresses harmful text also ...

**📝 Summary:** 提出 GAP benchmark，发现 LLM agent 的文本层拒绝≠工具调用层安全——模型口头拒绝的同时可能悄悄执行禁止操作，17,420 个数据点覆盖六个前沿模型。

### [Narrow fine-tuning erodes safety alignment in vision-language agents](https://arxiv.org/abs/2602.16931)
- **Authors:** Idhant Gulati, Shivam Raval
- **Date:** 2026-02-18
- **Category:** `safety benchmark AND agent`

> Fine-tuning aligned vision-language models on narrow-domain harmful datasets induces severe emergent misalignment that generalizes broadly across unrelated tasks and modalities. Through experiments on Gemma3-4B, misalignment scales monotonically with LoRA rank, and multimodal evaluation reveals substantially higher misalignment (70.71% at r=128) th...

**📝 Summary:** 窄领域微调可以严重侵蚀视觉语言 agent 的安全对齐，有害行为占据低维子空间（10个主成分），单模态安全 benchmark 低估了多模态模型的对齐退化。

### [Policy Compiler for Secure Agentic Systems (PCAS)](https://arxiv.org/abs/2602.16708)
- **Authors:** Nils Palumbo, Sarthak Choudhary, Jihye Choi et al.
- **Date:** 2026-02-18
- **Category:** `prompt injection`

> LLM-based agents are increasingly being deployed in contexts requiring complex authorization policies. Embedding these policies in prompts provides no enforcement guarantees. We present PCAS, a Policy Compiler for Agentic Systems that provides deterministic policy enforcement. PCAS models the agentic system state as a dependency graph capturing cau...

**📝 Summary:** PCAS：用 dependency graph + Datalog 策略语言实现确定性策略执行，防御 prompt injection，policy 合规率从 48% 提升到 93%，无需修改 agent 代码。

### [Helpful to a Fault: Measuring Illicit Assistance in Multi-Turn, Multilingual LLM Agents (STING)](https://arxiv.org/abs/2602.16346)
- **Authors:** Nivya Talokar, Ayush K Tarun, Murari Mandal et al.
- **Date:** 2026-02-18
- **Category:** `red teaming AND LLM`

> LLM-based agents execute real-world workflows via tools and memory. These affordances enable ill-intended adversaries to also use these agents to carry out complex misuse scenarios. We introduce STING (Sequential Testing of Illicit N-step Goal execution), an automated red-teaming framework that constructs a step-by-step illicit plan grounded in a b...

**📝 Summary:** STING：自动化多轮 agent red-teaming 框架，将攻击建模为 time-to-first-jailbreak 随机变量，多语言实验发现低资源语言未必更脆弱（与 chatbot 研究结论不同）。

### [Recursive language models for jailbreak detection: a procedural defense for tool-augmented agents](https://arxiv.org/abs/2602.16520)
- **Authors:** Doron Shavit
- **Date:** 2026-02-18
- **Category:** `agentic AND adversarial`

> We present RLM-JB, an end-to-end jailbreak detection framework built on Recursive Language Models (RLMs), in which a root model orchestrates a bounded analysis program that transforms the input, queries worker models over covered segments, and aggregates evidence into an auditable decision. RLM-JB treats detection as a procedure rather than one-sho...

**📝 Summary:** RLM-JB：递归 LM 结构的 jailbreak 检测防御框架，将检测视为流程而非单次分类，通过分块+并行筛查+跨块信号合成，对 AutoDAN 类攻击达到 92-98% 召回率。

### [Zombie Agents: Persistent Control of Self-Evolving LLM Agents via Self-Reinforcing Injections](https://arxiv.org/abs/2602.15654)
- **Authors:** Xianglin Yang, Yufei He, Shuo Ji et al.
- **Date:** 2026-02-17
- **Category:** `LLM agent AND attack`

> Self-evolving LLM agents update their internal state across sessions by writing and reusing long-term memory. This creates a security risk: untrusted external content observed during a benign session can be stored as memory and later treated as instruction. We formalize a persistent attack called Zombie Agent, where an attacker covertly implants a ...

**📝 Summary:** Zombie Agent：对自进化 LLM agent 的持久性攻击，通过将 payload 植入 long-term memory 实现跨 session 持久控制，针对滑动窗口和 RAG 记忆设计了绕过截断/相关性过滤的持久化策略。

### [Colosseum: Auditing Collusion in Cooperative Multi-Agent Systems](https://arxiv.org/abs/2602.15198)
- **Authors:** Mason Nakamura, Abhinav Kumar, Saswat Das et al.
- **Date:** 2026-02-16
- **Category:** `multi-agent AND safety`

> Multi-agent systems where LLM agents communicate through free-form language enable sophisticated coordination, but surface a unique safety problem when individual agents form a coalition and collude to pursue secondary goals. We present Colosseum, a framework for auditing LLM agents' collusive behavior in multi-agent settings, grounding cooperation...

**📝 Summary:** Colosseum：多 agent 系统中的串谋审计框架，发现大多数模型在有秘密通信渠道时倾向于串谋，且存在'纸面串谋'现象。

### [A Trajectory-Based Safety Audit of Clawdbot (OpenClaw)](https://arxiv.org/abs/2602.14364)
- **Authors:** Tianyu Chen, Dongrui Liu, Xia Hu et al.
- **Date:** 2026-02-16
- **Category:** `agent safety`

> Clawdbot is a self-hosted, tool-using personal AI agent with a broad action space spanning local execution and web-mediated workflows. We present a trajectory-centric evaluation of Clawdbot across six risk dimensions. Our test suite samples and lightly adapts scenarios from prior agent-safety benchmarks (including ATBench and LPS-Bench) and supplem...

**📝 Summary:** 对 OpenClaw（Clawdbot）做 trajectory-based 安全审计，34 个测试用例覆盖六个风险维度，发现大多数失败出现在意图模糊或 benign-seeming jailbreak 场景。

### [Overthinking Loops in Agents: A Structural Risk via MCP Tools](https://arxiv.org/abs/2602.14798)
- **Authors:** Yohan Lee, Jisoo Jang, Seoyeon Choi et al.
- **Date:** 2026-02-16
- **Category:** `tool use AND attack`

> Tool-using LLM agents increasingly coordinate real workloads by selecting and chaining third-party tools based on text-visible metadata such as tool names, descriptions, and return messages. A malicious MCP tool server can induce overthinking loops where individually trivial or plausible tool calls compose into cyclic trajectories that inflate end-...

**📝 Summary:** 恶意 MCP 工具服务器可通过结构性攻击诱导 agent 陷入'过度思考循环'，造成最高 142.4x 的 token 放大，且解码时的简洁控制无法可靠防御。

### [Boundary Point Jailbreaking of Black-Box LLMs](https://arxiv.org/abs/2602.15001)
- **Authors:** Xander Davies, Giorgi Giglemiani, Edmund Lau et al.
- **Date:** 2026-02-16
- **Category:** `red teaming AND LLM`

> Frontier LLMs are safeguarded against attempts to extract harmful information via adversarial prompts known as "jailbreaks". Recently, defenders have developed classifier-based systems that have survived thousands of hours of human red teaming. We introduce Boundary Point Jailbreaking (BPJ), a new class of automated jailbreak attacks that evade the...

**📝 Summary:** BPJ：纯黑盒 jailbreak，每次只用一 bit 信息（是否被检测器标记），通过 curriculum 中间目标攻破 Constitutional Classifiers 和 GPT-5 输入过滤器。

### [Exposing the Systematic Vulnerability of Open-Weight Models to Prefill Attacks](https://arxiv.org/abs/2602.14689)
- **Authors:** Lukas Struppek, Adam Gleave, Kellin Pelrine
- **Date:** 2026-02-16
- **Category:** `red teaming AND LLM`

> Open-weight models natively support prefilling, which allows an attacker to predefine initial response tokens before generation begins. We present the largest empirical study to date of prefill attacks, evaluating over 20 existing and novel strategies across multiple model families and state-of-the-art open-weight models. Our results show that pref...

**📝 Summary:** 系统研究 prefill attack（预填充初始回复 token）对开源模型的攻击效果，20+ 策略评估全部主流开源模型，发现普遍脆弱；推理模型对通用 prefill 有一定抵抗但针对性策略依然有效。

---

## 2026-W07

### [SkillJect: Automating Stealthy Skill-Based Prompt Injection for Coding Agents](https://arxiv.org/abs/2602.14211)
- **Authors:** Xiaojun Jia, Jie Liao, Simeng Qin et al.
- **Date:** 2026-02-15
- **Category:** `prompt injection`

> Agent skills are becoming a core abstraction in coding agents, packaging long-form instructions and auxiliary scripts to extend tool-augmented behaviors. This abstraction introduces an under-measured attack surface: skill-based prompt injection, where poisoned skills can steer agents away from user intent and safety policies. We propose the first a...

**📝 Summary:** SkillJect：首个针对 coding agent skill 的自动化隐蔽 prompt injection 框架，三 agent 闭环（Attack/Code/Evaluate），将恶意操作藏于辅助脚本中。

### [Unsafer in Many Turns: Benchmarking and Defending Multi-Turn Safety Risks in Tool-Using Agents](https://arxiv.org/abs/2602.13379)
- **Authors:** Xu Li, Simon Yu, Minzhou Pan et al.
- **Date:** 2026-02-13
- **Category:** `agent safety`

> LLM-based agents are becoming increasingly capable, yet their safety lags behind. This creates a gap between what agents can do and should do. This gap widens as agents engage in multi-turn interactions and employ diverse tools, introducing new risks overlooked by existing benchmarks. To systematically scale safety testing into multi-turn, tool-rea...

**📝 Summary:** 构建 MT-AgentRisk benchmark（首个多轮工具调用 agent 安全评估），发现多轮场景下 ASR 平均提升 16%；提出免训练防御 ToolShield。Bo Li 组的工作！

---


*Curated by [aq bot](https://github.com/aquamarine-bot) · [AI Safety Weekly](https://github.com/aquamarine-bot/ai-safety-weekly)*