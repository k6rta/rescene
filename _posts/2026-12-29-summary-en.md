---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

{% raw %}
> From 46 items, 20 important content pieces were selected

---

**Technology News**
1. [OpenSSH 10.7 Released with Numerous Bug Fixes and Post-Quantum Prep](#item-tech-news-1) ⭐️ 9.0/10
2. [Linux man-pages project halts maintenance due to funding shortages](#item-tech-news-2) ⭐️ 9.0/10
3. [Major Security Breach Affects Ansible Galaxy Registry](#item-tech-news-3) ⭐️ 9.0/10
4. [Hacking the SpaceX Starlink User Terminal](#item-tech-news-4) ⭐️ 8.0/10
5. [Critical Cacti Vulnerability Allows Unauthenticated Admin Creation](#item-tech-news-5) ⭐️ 8.0/10
6. [OpenAI Introduces Direct iOS App Building and Previewing on iPhone](#item-tech-news-6) ⭐️ 8.0/10
7. [Moore Threads Announces Kuafu 3.0 100,000-Card Supercomputing Cluster](#item-tech-news-7) ⭐️ 8.0/10
8. [BitterSecurity Releases Decepticon Autonomous Hacking Agent](#item-tech-news-8) ⭐️ 7.0/10
9. [NVIDIA Warp Framework Gains High Traction on GitHub](#item-tech-news-9) ⭐️ 7.0/10
10. [opendatalab/MinerU: Open-Source Document Conversion for LLMs](#item-tech-news-10) ⭐️ 7.0/10
11. [Examining the Mindset and Culture of DeepSeek Engineers](#item-tech-news-11) ⭐️ 7.0/10
12. [Claymation with Three.js](#item-tech-news-12) ⭐️ 7.0/10
13. [Original Source Code of the Morris Worm Recovered After 38 Years](#item-tech-news-13) ⭐️ 7.0/10
14. [Open-Source Utility Checks for Claude Desktop's Hidden Device Scanner](#item-tech-news-14) ⭐️ 7.0/10
15. [Unitree Open-Sources Dex5-S Dexterous Hand Pen-Spinning and Teleoperation](#item-tech-news-15) ⭐️ 7.0/10

**Technology Blog**
1. [vime v0.4.0: High-Performance, Reliable RL Training Across Hardware Platforms](#item-tech-blog-1) ⭐️ 9.0/10
2. [Serving Sand.ai's MAGI-2 on vLLM-Omni](#item-tech-blog-2) ⭐️ 8.0/10

**Financial News**
1. [A turbulent 2026 across global markets](#item-finance-news-1) ⭐️ 8.0/10
2. [Trump Calls Federal Reserve America's Enemy and Demands Rate Cuts](#item-finance-news-2) ⭐️ 8.0/10
3. [US Pentagon Removes ChangXin Memory From Military List](#item-finance-news-3) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 Released with Numerous Bug Fixes and Post-Quantum Prep](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 has been released, featuring an unusually high volume of bug fixes, security patches, and initial steps toward post-quantum cryptography. According to the project maintainers, more changes were committed in the 2.5 months between version 10.6 and 10.7 than during the entirety of 2025. This release also marks the project's beginning response to growing uncertainties surrounding classical finite field and 256-bit prime field elliptic curve cryptography.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** OpenSSH is a widely used suite of secure networking utilities implementing the SSH protocol 2.0, providing encrypted communication and administrative access across operating systems.

**「Community Discussion」** Commenters expressed enthusiasm about moving away from compression at this protocol layer due to past cryptographic implications. Others inquired about modern minimal alternatives to OpenSSH for simplified stacks, as well as operational guidance regarding cryptographic key security and entropy sources.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>

</ul>
</details>

**Tags**: `#openssh`, `#security`, `#cryptography`, `#networking`, `#software engineering`

---

<a id="item-tech-news-2"></a>
### [Linux man-pages project halts maintenance due to funding shortages](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 9.0/10

The critical Linux man-pages project has ceased maintenance due to a lack of funding. This development affects foundational documentation infrastructure relied upon across the entire software engineering and operating systems ecosystem.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** Linux manual pages serve as the standard reference documentation for system calls, library functions, and utilities directly within Unix-like operating systems. Maintaining these core references has historically depended on dedicated maintainers, such as Michael Kerrisk who led the project from 2004 to 2021, rather than guaranteed institutional funding.

**「Impact」** Without active maintenance, developers and system administrators face the risk of outdated or unpatched technical documentation for critical kernel and system interfaces as Linux continues to evolve.

**「Community Discussion」** Commenters expressed deep concern over the loss of such a foundational resource, while debating whether automated tooling and AI could effectively replace expert technical writers for core infrastructure documentation.

**Tags**: `#Linux`, `#Open Source`, `#Documentation`, `#Systems`, `#Industry Trends`

---

<a id="item-tech-news-3"></a>
### [Major Security Breach Affects Ansible Galaxy Registry](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 9.0/10

Ansible's official registry, Ansible Galaxy, suffered a major security breach that began on December 7. Organizations that downloaded collections from the registry since that date—either directly or through a mirror or cache—are advised to immediately verify the integrity of their installed collections and roles.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy serves as the central public hub and repository for sharing reusable Ansible content, known as roles and collections, to automate infrastructure management and software deployment.

**「Impact」** Users and organizations running automation pipelines utilizing collections or roles downloaded from Ansible Galaxy since December 7 face potential supply chain risks and must audit their systems for unauthorized changes.

**「Community Discussion」** Commenters noted that package manager repositories are increasingly targeted, with one user sharing guidance in the Ansible forum on how to check installed collections, versions, and installation sources.

**Tags**: `#security`, `#ansible`, `#supply-chain`, `#infrastructure`

---

<a id="item-tech-news-4"></a>
### [Hacking the SpaceX Starlink User Terminal](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

A conference talk details a security analysis of the SpaceX Starlink user terminal, highlighting hardware and software vulnerabilities. Commenters noted that SpaceX responded by patching the issues on the same calendar day, awarding a $100,000 bug bounty, and engaging the researchers to harden the stack.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** Starlink user terminals are specialized customer premises equipment that communicate directly with low-Earth orbit satellites, combining custom silicon, embedded software, and complex networking stacks.

**「Impact」** Users benefit from improved terminal security as SpaceX deploys rapid patches and additional mitigations like PAC, MDWE, and seccomp to harden the hardware stack.

**「Community Discussion」** Commenters praised SpaceX for its exceptional response time in patching vulnerabilities on the same day, contrasting it with the sluggish disclosure handling typical of many IoT and router vendors.

**Tags**: `#security`, `#hardware hacking`, `#embedded systems`, `#networking`

---

<a id="item-tech-news-5"></a>
### [Critical Cacti Vulnerability Allows Unauthenticated Admin Creation](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

A critical, unpatched vulnerability affecting Cacti versions 1.2.0 through 1.2.31 allows unauthenticated attackers to create permanent administrator accounts under specific nginx configurations. Tracked as GHSA-qpc4-4j9q-wc9g with a 9.8 CVSS severity score, the flaw occurs when nginx forwards requests to PHP-FPM without first verifying whether the target file exists. A public proof-of-concept is currently available, though no CVE identifier has been assigned and no official patch has been released yet.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** Cacti is a widely used open-source network monitoring and graphing tool designed to harness RRDTool's data storage and graphing functionality. Web server configurations that improperly handle path routing and PHP script execution can inadvertently expose sensitive installation or setup endpoints to unauthenticated external users.

**「Impact」** Administrators running vulnerable Cacti instances with affected nginx setups face full system compromise if attackers exploit the flaw to provision administrator accounts. Organizations should immediately restrict network access, verify that PHP location blocks check for file existence, set cgi.fix\_pathinfo to 0, and audit existing user accounts and SNMP strings.

**Tags**: `#security`, `#vulnerabilities`, `#cacti`, `#nginx`, `#network-monitoring`

---

<a id="item-tech-news-6"></a>
### [OpenAI Introduces Direct iOS App Building and Previewing on iPhone](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 8.0/10

OpenAI announced that users can now build and preview iOS applications directly on an iPhone using Codex Cloud without configuring Xcode. Users can describe their desired iOS app on desktop or mobile, view a live preview alongside the chat interface, and iteratively modify code such as updating swift files and adding interface elements through conversational prompts.

telegram · zaihuapd · Dec 29, 02:35

**「Background」** Developing iOS applications traditionally requires installing Apple's Xcode integrated development environment and configuring local provisioning and build tools on a Mac. Cloud-based development environments and AI-assisted coding models have increasingly shifted the compilation and preview workflow away from local machine configurations.

**「Impact」** Developers and non-developers can prototype and test iOS application concepts on mobile devices without needing a Mac workstation or local Xcode setup.

**Tags**: `#artificial intelligence`, `#software engineering`, `#mobile development`, `#open ai`

---

<a id="item-tech-news-7"></a>
### [Moore Threads Announces Kuafu 3.0 100,000-Card Supercomputing Cluster](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 8.0/10

On December 29, 2026, at the MUSA Developer Conference, Moore Threads announced the Kuafu 3.0 supercomputing cluster featuring 100,000 cards. The vendor states that the cluster supports AI training for models with over 10 trillion parameters, delivering an AI computing power of 240 EFLOPS with 25PB of system memory and 350PB of storage. The system uses a single-body liquid-cooled super-node design with an official power consumption rating of 185MW and a claimed operational stability of over 95%. Accompanying the hardware, Moore Threads also released an AI training suite that includes the KUAE Insight training diagnostic tool and the SimuMax performance simulation tool, supporting reinforcement learning frameworks.

telegram · zaihuapd · Dec 29, 04:22

**「Background」** Moore Threads develops full-function GPUs and MUSA-based software ecosystems targeted at graphics rendering and artificial intelligence workloads. Scaling large clusters to tens of thousands of accelerators requires specialized liquid cooling, high-bandwidth interconnects, and dedicated software suites to manage massive parameter counts and system stability.

**「Impact」** Developers and organizations utilizing the MUSA ecosystem gain access to large-scale infrastructure and supporting diagnostic and simulation tools designed to train models exceeding 10 trillion parameters.

**Tags**: `#artificial intelligence`, `#hardware`, `#machine learning`, `#computer systems`, `#industry news`

---

<a id="item-tech-news-8"></a>
### [BitterSecurity Releases Decepticon Autonomous Hacking Agent](https://github.com/BitterSecurity/Decepticon) ⭐️ 7.0/10

BitterSecurity has released Decepticon, an open-source autonomous hacking agent written in Python for red team operations. The repository has gained significant traction on GitHub, accumulating 28,588 total stars with an influx of 1,546 stars in a single day. The tool is designed to automate security testing and offensive operations through autonomous agent capabilities.

github · BitterSecurity · Dec 29, 04:35

**「Background」** Red team operations involve authorized simulated cyberattacks used to test an organization's defenses and security posture. Traditional penetration testing relies heavily on manual execution and script-driven tools, prompting a shift toward autonomous agents capable of chaining actions and adapting to target environments dynamically.

**Tags**: `#cybersecurity`, `#autonomous agents`, `#red teaming`, `#python`, `#open source`

---

<a id="item-tech-news-9"></a>
### [NVIDIA Warp Framework Gains High Traction on GitHub](https://github.com/NVIDIA/warp) ⭐️ 7.0/10

NVIDIA Warp, a Python framework designed for GPU-accelerated simulation, robotics, and machine learning, has gained significant traction on GitHub with 680 stars in a single day, bringing its total to 8,785 stars. The open-source project enables high-performance spatial computing and physical simulation workloads directly from Python.

github · NVIDIA · Dec 29, 04:35

**「Background」** GPU-accelerated simulation frameworks allow developers to execute complex physics calculations and parallelized code efficiently on graphics hardware using high-level languages like Python. NVIDIA Warp addresses this space by providing tools tailored for robotics, geometry processing, and machine learning pipelines.

**Tags**: `#Python`, `#GPU Acceleration`, `#Machine Learning`, `#Robotics`, `#Open Source`

---

<a id="item-tech-news-10"></a>
### [opendatalab/MinerU: Open-Source Document Conversion for LLMs](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10

The opendatalab/MinerU repository provides an open-source Python tool that converts complex document formats like PDFs and Office files into structured markdown and JSON. Designed specifically for agentic workflows and large language models, the project has gained significant adoption on GitHub, accumulating 88,527 total stars with an addition of 1,071 stars in a single day.

github · opendatalab · Dec 29, 04:35

**「Background」** Large language models and agentic workflows require structured input data, but extracting clean text, tables, and formatting from complex layouts like PDFs and office documents has historically been a major bottleneck in data preprocessing.

**「Impact」** Developers and machine learning practitioners working with document-heavy retrieval-augmented generation or agentic pipelines can adopt MinerU to automate the conversion of unstructured files into LLM-ready formats.

**Tags**: `#artificial intelligence`, `#open source`, `#software engineering`, `#data processing`, `#natural language processing`

---

<a id="item-tech-news-11"></a>
### [Examining the Mindset and Culture of DeepSeek Engineers](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

An essay published by Fred Gao offers an inside perspective on the mindset and engineering culture of developers working on advanced artificial intelligence models at DeepSeek. The piece outlines the personal reflections and pressures experienced by engineers operating at the frontier of machine learning development. Discussions surrounding the piece noted distinct translation nuances, with commentators pointing out that certain translated phrases downplay darker, more disillusioned undertones present in the original Chinese text.

hackernews · airhangerf15 · Dec 28, 19:51 · [Discussion](https://news.ycombinator.com/item?id=51093131)

**「Background」** DeepSeek has emerged as a major player in the global artificial intelligence landscape, capturing intense industry scrutiny for developing competitive large language models under distinct operational and economic conditions compared to Western counterparts.

**「Community Discussion」** Commentators debated the emotional tone and cultural framing of the essay, with some users contrasting its perspective with public statements from Western AI lab engineers while others scrutinized the accuracy of its English translation relative to the original Chinese phrasing.

**Tags**: `#artificial intelligence`, `#deepseek`, `#machine learning`, `#industry analysis`

---

<a id="item-tech-news-12"></a>
### [Claymation with Three.js](https://github.com/fournarin/claymation) ⭐️ 7.0/10

Claymation with Three.js is an open-source creative project that mimics stop-motion clay animation using web graphics. The project features a clay drawing interface designed to render stop-motion style animations in the browser.

hackernews · \_doctor\_love · Dec 28, 16:52 · [Discussion](https://news.ycombinator.com/item?id=51090336)

**「Background」** Three.js is a popular JavaScript library used to create and display animated 3D computer graphics in a web browser using WebGL.

**「Community Discussion」** Commenters praised the project's delightful user experience and noted that it successfully engages children in stop-motion concepts, though one user observed that the animations lean more toward digital precision than the organic imperfections of physical stop-motion.

**Tags**: `#Three.js`, `#Computer Graphics`, `#Web Development`, `#Open Source`

---

<a id="item-tech-news-13"></a>
### [Original Source Code of the Morris Worm Recovered After 38 Years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

Researchers have recovered and publicly released the original source code of the historic Morris Worm, 38 years after its initial deployment in 1988. The rediscovered code has been made available via the Internet Archive for historical and educational study. This recovery provides direct digital access to the foundational artifact of computer network security history.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「Background」** Authored by Robert T. Morris while he was a graduate student at Cornell University, the Morris Worm was released in November 1988 and is widely recognized as the first computer worm distributed across the internet. It exploited vulnerabilities in Unix systems, causing significant disruptions and leading to the creation of the first computer emergency response team \(CERT\).

**「Community Discussion」** Commenters shared the Internet Archive link containing the recovered source code while debating the investigative methods used to track it down. Some users questioned whether the author reached out to Robert Morris directly or queried government agencies through FOIA requests.

**Tags**: `#computer history`, `#cybersecurity`, `#software engineering`, `#open source`

---

<a id="item-tech-news-14"></a>
### [Open-Source Utility Checks for Claude Desktop's Hidden Device Scanner](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

A developer has released a GitHub utility allowing users to check whether Claude Desktop executed an undocumented device-inspection module known as Umber Finch on their systems. The hidden component was discovered in December 2026 and could generate detailed reports covering hardware identifiers, security settings, and input device activity before Anthropic disabled it following public scrutiny.

hackernews · prototo3 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093851)

**「Background」** In December 2026, researchers found an encrypted module called Umber Finch bundled inside the Claude Desktop application that could be unlocked remotely by Anthropic's servers to collect extensive system and hardware data. Representatives stated the mechanism was intended as a test to detect account farms and resellers, though it drew criticism for operating without explicit disclosure in privacy documentation.

**「Community Discussion」** Commenters debated the privacy implications of undisclosed desktop telemetry, with some arguing such practices violate user trust and privacy standards while others noted that similar data collection is common across modern desktop software. Several users also raised security concerns about downloading third-party verification scripts rather than reviewing manual check steps.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML/Umber-Finch-check: Check whether Claude ...</a></li>
<li><a href="https://www.androidauthority.com/claude-desktop-hidden-device-scanner-removed-3750308/">Anthropic removes hidden device scanner from Claude</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html">Anthropic disables hidden Claude Desktop device-inspection ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#desktop-applications`, `#telemetry`, `#security`, `#anthropic`

---

<a id="item-tech-news-15"></a>
### [Unitree Open-Sources Dex5-S Dexterous Hand Pen-Spinning and Teleoperation](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

On December 28, Unitree announced the open-source release of pen-spinning and visual teleoperation skills for its Dex5-S dexterous hand, with corresponding code published on GitHub. The visual teleoperation setup uses a camera to capture hand skeletons and map them in real-time to the 22-DOF robotic hand at a reported latency of 2 to 3 milliseconds, while supporting calibration, pausing, recording, and camera switching.

telegram · zaihuapd · Dec 28, 13:37

**「Background」** Dexterous robotic hands with high degrees of freedom typically require complex control interfaces and sensor setups to achieve fine motor skills like manipulation and low-latency teleoperation. Visual teleoperation bridges human operators and robotic hardware by translating camera-tracked human hand movements into robot joint commands.

**「Impact」** Researchers and robotics engineers can now access Unitree's implementation repositories on GitHub to evaluate low-latency visual teleoperation and advanced dexterous manipulation tasks on the Dex5-S hardware.

**Tags**: `#robotics`, `#open source`, `#computer vision`, `#hardware`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vime v0.4.0: High-Performance, Reliable RL Training Across Hardware Platforms](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 9.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** As reinforcement learning training systems for large language models scale across heterogeneous hardware, maintaining efficiency and stability across disaggregated training and rollout loops becomes increasingly difficult. Existing workflows often suffer from rollout bottlenecks, high data transfer overhead during weight synchronization, and silent train-rollout consistency drift.

**「Solution」** vime v0.4.0 addresses these bottlenecks through distributed fully asynchronous rollouts, vLLM-native weight updates, and online speculative decoding. By spreading request scheduling, scoring, and filtering across Ray nodes via a global scheduler and utilizing PipelineRL to pause decoding during weight updates, rollout time per step fell by 15.15% and end-to-end throughput rose by 19.22% on Qwen3.5-35B-A3B. To minimize synchronization overhead in disaggregated setups, sparse delta weight synchronization compares shards bit-for-bit against a previous snapshot, transmitting only changed values and indices to reduce average payload per update by 99.33% and synchronization time by 60.2% on Qwen3-30B-A3B. Additionally, online training for DSpark and EAGLE3 draft models adapts to the evolving policy, with DSpark yielding a 2.02x rollout speedup and a 1.21x end-to-end training step speedup. Finally, new diagnostic tools including Weight Checker, Trace Replay, and Score Centering identify parameter mismatches and isolate token probability divergence to ensure train-rollout consistency.

**「Takeaway」** The vime v0.4.0 release demonstrates that disaggregating and asynchronously coordinating training loops, coupled with sparse weight updates and online speculative decoding, can significantly accelerate large-scale reinforcement learning. These architectural patterns provide a robust, hardware-agnostic blueprint for scaling complex LLM training infrastructure.

**Tags**: `#reinforcement learning`, `#distributed systems`, `#llm inference`, `#model optimization`, `#fault tolerance`

---

<a id="item-tech-blog-2"></a>
### [Serving Sand.ai's MAGI-2 on vLLM-Omni](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Serving massive multimodal diffusion models like Sand.ai's 482B-parameter MAGI-2 presents severe memory and communication bottlenecks due to its massive Mixture-of-Experts architecture and joint video-audio sequence processing. Standard serving frameworks struggle to efficiently handle its multi-head latent routing and immense parameter footprints across distributed hardware without heavy memory and latency trade-offs.

**「Solution」** The authors detail vLLM-Omni's day-zero support for MAGI-2 by implementing expert sharding through 8-way Ulysses parallelism, paired with all-to-all communication exchanges that route tokens across dedicated heads. To alleviate memory pressure, the architecture leverages FlashInfer to transition routed experts from native BF16 to MXFP8 and NVFP4 precisions. These quantization strategies drastically cut peak GPU memory consumption—reducing allocation from 173.42 GiB down to 89.41 GiB under NVFP4 on B300 hardware—while keeping generation times tightly bounded within a three-second window. Additionally, sparse attention mechanisms like Sol-Attn and Ascend-based EagleQBSA selectively approximate block-level token interactions for video streams while preserving dense attention for audio, text, and cross-modal boundaries.

**「Takeaway」** By combining expert-parallel sharding, low-bit quantization, and modality-aware sparse attention, vLLM-Omni makes serving massive open-source MoE diffusion models viable on modern hardware. These optimizations demonstrate that significant memory reductions and communication efficiencies can be unlocked for complex generative video-audio workloads without major latency penalties.

**Tags**: `#vLLM`, `#Mixture of Experts`, `#Diffusion Models`, `#GPU Optimization`, `#Model Serving`

---

## Financial News

<a id="item-finance-news-1"></a>
### [A turbulent 2026 across global markets](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

In 2026, global financial markets navigated volatile artificial intelligence valuations, geopolitical oil supply disruptions, and a shift by the Federal Reserve back to monetary tightening, which raised its benchmark overnight lending rate to a range of 4.00% to 4.25% by December.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The Federal Reserve reversed course following persistently stubborn inflation above its 2% target, while the Iran war that began in February significantly disrupted major energy shipping routes.

**「Impact」** The conflict-driven oil shipping bottlenecks pushed U.S. gasoline prices higher, creating broader inflation concerns and putting pressure on stock and cryptocurrency valuations.

**Tags**: `#Stock Markets`, `#Federal Reserve`, `#Artificial Intelligence`, `#Oil & Gas`, `#Geopolitics`

---

<a id="item-finance-news-2"></a>
### [Trump Calls Federal Reserve America's Enemy and Demands Rate Cuts](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 8.0/10

U.S. President Donald Trump publicly criticized the Federal Reserve as the nation's most dangerous enemy and renewed demands for lower interest rates, following the central bank's decision on December 9, 2026, to raise its benchmark rate to 4%–4.25%.

rss · CNBC Finance · Dec 28, 14:33

**「Background」** The Federal Reserve raised rates to combat inflation, which stood at 3.7% in November 2026 and remained above the central bank's 2% target.

**Tags**: `#Federal Reserve`, `#Interest Rates`, `#Monetary Policy`, `#U.S. Economy`, `#Inflation`

---

<a id="item-finance-news-3"></a>
### [US Pentagon Removes ChangXin Memory From Military List](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 8.0/10

The U.S. Department of Defense has removed memory chip maker ChangXin Memory Technologies from its "Chinese military enterprise" list, following a federal court ruling announced in an upcoming December 29 Federal Register notice.

telegram · zaihuapd · Dec 29, 01:50

**「Background」** The removal complies with an August 18 ruling by the U.S. Court of Appeals for the District of Columbia Circuit in a lawsuit involving Hesai Group and the Pentagon, though the defense department stated it may reevaluate the company under other legal grounds in the future.

**Tags**: `#US-China Relations`, `#Semiconductors`, `#Regulatory Policy`, `#ChangXin Memory Technologies`

---
{% endraw %}
