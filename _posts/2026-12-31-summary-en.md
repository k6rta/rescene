---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

{% raw %}
> From 51 items, 18 important content pieces were selected

---

**Technology News**
1. [NIST Updates Cryptographic Guidance with Aggressive Post-Quantum Transition Timelines](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird browser releases Windows alpha version](#item-tech-news-2) ⭐️ 8.0/10
3. [China's First Mandatory L2 Driving Assistance Standard Takes Effect in 2027](#item-tech-news-3) ⭐️ 8.0/10
4. [Cursor Releases Official Plugin Specification and Extensions Repository](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenBMB Releases VoxCPM2 Tokenizer-Free Multilingual TTS System](#item-tech-news-5) ⭐️ 7.0/10
6. [RAGFlow Gains Traction as an Agent-Native Database and RAG Engine](#item-tech-news-6) ⭐️ 7.0/10
7. [coreyhaines31 Releases Marketing Skills Toolkit for Claude Code and AI Agents](#item-tech-news-7) ⭐️ 7.0/10
8. [MinerU: Open-Source Tool Transforming Complex Documents into LLM-Ready Formats](#item-tech-news-8) ⭐️ 7.0/10
9. [nv-uefi-unlocker Brings Open-Source UEFI Unlocking to NVIDIA GPUs](#item-tech-news-9) ⭐️ 7.0/10
10. [Fingerprinting Terminal Emulators via Escape Sequences and Behavioral Metrics](#item-tech-news-10) ⭐️ 7.0/10
11. [An Intuitive and Visual Guide to Large Language Models](#item-tech-news-11) ⭐️ 7.0/10
12. [ByteDance Plans Seedance 3.0 Release Around 2027 Spring Festival](#item-tech-news-12) ⭐️ 7.0/10
13. [Qwen Releases Qwen-Image-3.5 Image Generation and Editing Model](#item-tech-news-13) ⭐️ 7.0/10
14. [Xiaomi Releases Xiaomi-Robotics-2 Embodied AI Model With 20-Hour Continuous Operation](#item-tech-news-14) ⭐️ 7.0/10

**Financial News**
1. [Federal Reserve Signals Further Interest Rate Hikes Ahead](#item-finance-news-1) ⭐️ 9.0/10
2. [China Issues New Rules on Food Delivery Subsidies](#item-finance-news-2) ⭐️ 8.0/10
3. [China Regulates Automotive Payment Terms](#item-finance-news-3) ⭐️ 7.0/10
4. [Samsung Reportedly Seeks 30% Mobile DRAM Price Increase from Apple](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NIST Updates Cryptographic Guidance with Aggressive Post-Quantum Transition Timelines](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

Five US government agencies, including the NSA, have issued a joint statement urging an accelerated transition to post-quantum cryptography. Concurrently, the National Institute of Standards and Technology \(NIST\) updated its guidance to deprecate elliptic-curve algorithms smaller than 384 bits immediately, setting a complete prohibition date of December 31, 2027. The updated timeline also targets DSA, deprecated Diffie-Hellman groups, pairing-based cryptography, and curves like P-256 and Ed25519 for immediate mitigation, while setting a deprecation date for RSA and curves of P-384 or larger after December 31, 2028, with a planned full ban after 2032.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「Background」** Federal cryptographic guidance governs the secure implementation of encryption, digital signatures, and key exchange across government systems and critical infrastructure, progressively phasing out vulnerable algorithms as mathematical and computing capabilities advance.

**「Impact」** Organizations and developers relying on traditional cryptographic algorithms like P-256, Ed25519, and smaller elliptic curves must accelerate their migration planning to meet the strict December 2027 prohibition deadline.

**「Community Discussion」** Commenters debated whether the guidance represents a substantive shift or a rehash of previous announcements, with some pointing out the notably aggressive timelines for moving away from smaller curves while others questioned whether a timeline stretching to 2032 is realistic given fast-moving technological changes.

**Tags**: `#cryptography`, `#security`, `#nist`, `#post-quantum`, `#compliance`

---

<a id="item-tech-news-2"></a>
### [Ladybird browser releases Windows alpha version](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

The independent Ladybird browser engine is now available in an alpha version for Windows. This release expands the browser's platform availability beyond its previous Unix-like environments, offering Windows users an early build of the from-scratch web rendering engine.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an independent web browser and rendering engine originally developed as part of the SerenityOS project before spinning off into a standalone, cross-platform open-source effort aimed at breaking the dominance of existing engines like Blink and WebKit.

**「Impact」** Windows developers and users can now test the independent rendering engine natively, facilitating broader cross-platform compatibility testing and early feedback on performance and stability outside of Unix-like systems.

**「Community Discussion」** Commenters reported initial memory consumption ranging from roughly 112MB on startup to 1.5GB under heavy loads, noting that memory usage dropped quickly after closing resource-intensive tabs. Users also praised the browser's lack of outbound requests upon launch and noted that Firefox-signed extensions like uBlock Origin can be adapted for use.

**Tags**: `#browsers`, `#windows`, `#open source`, `#software engineering`

---

<a id="item-tech-news-3"></a>
### [China's First Mandatory L2 Driving Assistance Standard Takes Effect in 2027](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 8.0/10

China's State Administration for Market Regulation announced the national standard GB 47955—2026 for connected vehicle combined driving assistance systems, which becomes mandatory on January 1, 2027. It classifies L2 driver assistance systems into three categories: basic single-lane, basic multi-lane, and pilot driving assistance. The standard establishes strict requirements for driver state monitoring, human-computer interaction, liability boundaries, data logging, and testing in typical domestic scenarios like construction zones and roundabouts.

telegram · zaihuapd · Dec 30, 13:38

**「Background」** L2 combined driving assistance systems automate longitudinal and lateral vehicle control simultaneously, but legally require the human driver to remain continuously engaged and supervise the driving environment at all times. Prior to this mandatory national standard, the rapidly growing L2 market operated primarily under disparate manufacturer specifications and general guidelines, leading to varying levels of safety features and unclear public messaging regarding driver liability.

**「Impact」** Automakers offering L2 driver assistance in China must update their system architectures, driver monitoring mechanisms, and data logging capabilities to comply with GB 47955—2026 before its implementation date.

**Tags**: `#autonomous driving`, `#regulation`, `#automotive industry`, `#artificial intelligence`, `#safety standards`

---

<a id="item-tech-news-4"></a>
### [Cursor Releases Official Plugin Specification and Extensions Repository](https://github.com/cursor/plugins) ⭐️ 7.0/10

The Cursor team has released the official plugin specification and initial extensions repository for the Cursor code editor, written in TypeScript. The repository quickly gained traction on GitHub, accumulating nearly 33,000 total stars and over 2,500 stars in a single day. This release establishes a standardized framework for developers to build and integrate custom plugins into the AI-powered editor.

github · cursor · Dec 31, 03:30

**「Background」** Cursor is an AI-powered code editor built as a fork of VS Code, designed to integrate large language models directly into the software development workflow. Previously, extending the editor relied primarily on native VS Code extensions or built-in AI features without a dedicated, native plugin architecture tailored specifically for Cursor's ecosystem.

**「Impact」** Developers and extension authors can now utilize the official specification to build, test, and distribute custom plugins designed specifically for the Cursor editor. Users should expect a growing ecosystem of specialized extensions as the community adopts the new framework.

**Tags**: `#artificial intelligence`, `#software engineering`, `#developer tools`, `#open source`

---

<a id="item-tech-news-5"></a>
### [OpenBMB Releases VoxCPM2 Tokenizer-Free Multilingual TTS System](https://github.com/OpenBMB/VoxCPM) ⭐️ 7.0/10

OpenBMB has released VoxCPM2, an open-source, tokenizer-free text-to-speech system designed for multilingual speech generation, voice design, and voice cloning. The Python-based project supports speech synthesis across 30 languages, allowing users to clone reference voices from short audio samples or design new speakers using plain text descriptions.

github · OpenBMB · Dec 31, 03:30

**「Background」** Traditional text-to-speech \(TTS\) pipelines typically rely on discrete text tokenizers to convert input text into intermediate representations before generating audio. Newer speech models increasingly explore direct, tokenizer-free architectures to capture expressive acoustic details and improve cross-lingual transfer without relying on rigid token boundaries.

**「Impact」** Developers and researchers working with speech generation can utilize VoxCPM2's open-source Python codebase to implement direct multilingual TTS and custom voice cloning capabilities in their applications.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/OpenBMB/VoxCPM">GitHub - OpenBMB / VoxCPM : VoxCPM 2 : Tokenizer - Free TTS for...</a></li>
<li><a href="https://voxcpm.app/">VoxCPM 2 — Free Tokenizer - Free TTS , Voice Cloning &amp; Design</a></li>
<li><a href="https://openbmb.github.io/voxcpm2-demopage/">VoxCPM 2 Demo Page</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#machine learning`, `#speech generation`, `#open source`

---

<a id="item-tech-news-6"></a>
### [RAGFlow Gains Traction as an Agent-Native Database and RAG Engine](https://github.com/infiniflow/ragflow) ⭐️ 7.0/10

The open-source repository infiniflow/ragflow has attracted significant developer attention on GitHub, gaining 635 stars in a single day to reach a total of 97,280 stars. The project functions as an agent-native database and Retrieval-Augmented Generation \(RAG\) engine that has expanded into context infrastructure, implemented primarily in Go.

github · infiniflow · Dec 31, 03:30

**「Background」** Retrieval-Augmented Generation \(RAG\) frameworks allow large language models to query external databases and document stores to ground their responses in factual data. Agent-native databases are specialized data systems designed to manage context, memory, and retrieval efficiently for autonomous AI agents.

**Tags**: `#artificial intelligence`, `#retrieval-augmented generation`, `#open source`, `#databases`, `#software engineering`

---

<a id="item-tech-news-7"></a>
### [coreyhaines31 Releases Marketing Skills Toolkit for Claude Code and AI Agents](https://github.com/coreyhaines31/marketingskills) ⭐️ 7.0/10

The coreyhaines31/marketingskills GitHub repository provides specialized marketing frameworks, conversion rate optimization \(CRO\), copywriting, SEO, analytics, and growth engineering tools tailored for Claude Code and AI agents. Written in JavaScript, the open-source project has gained significant traction, accumulating over 70,000 total stars. It integrates domain-specific marketing expertise directly into AI developer workflows.

github · coreyhaines31 · Dec 31, 03:30

**「Background」** Claude Code and other AI developer agents increasingly support custom skills and domain tools that extend their core programming capabilities into specialized workflows.

**「Impact」** Developers and growth engineers can now incorporate structured marketing strategies, SEO audits, and conversion optimization directly into their AI-assisted development environments.

**Tags**: `#artificial intelligence`, `#ai agents`, `#open source`, `#developer tools`

---

<a id="item-tech-news-8"></a>
### [MinerU: Open-Source Tool Transforming Complex Documents into LLM-Ready Formats](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10

Opendatalab's MinerU is a Python-based open-source repository that converts complex documents, including PDFs and Office files, into clean markdown and JSON formats. Reaching nearly 90,000 stars on GitHub, the tool is designed to support agentic workflows and machine learning pipelines by removing formatting bottlenecks. It processes unstructured document layouts into structured, LLM-ready data.

github · opendatalab · Dec 31, 03:30

**「Background」** Large language models and AI agents often struggle to parse unstructured files like multi-column PDFs, tables, and embedded graphics from raw document formats. Specialized conversion tools are required to extract clean text and structural hierarchies before feeding data into downstream retrieval-augmented generation or training pipelines.

**Tags**: `#artificial intelligence`, `#open source`, `#document processing`, `#python`, `#machine learning`

---

<a id="item-tech-news-9"></a>
### [nv-uefi-unlocker Brings Open-Source UEFI Unlocking to NVIDIA GPUs](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

Developer physicsdolphin released nv-uefi-unlocker, an open-source, Rust-based UEFI pre-driver utility for NVIDIA GPUs that bypasses firmware restrictions to enable Resizable BAR, subsystem sharing, and core unlocking. Verified on most RTX 20, 30, 40, and GTX 16 series cards, the tool operates during the UEFI boot phase using a SEC2 scrubber, FWSEC/WPR2, a signed Booter, and a general-purpose arbitrary PLM attack falcgen-payload without requiring physical VBIOS flashing or hardware modifications.

github · physicsdolphin · Dec 31, 03:30

**「Background」** GPU manufacturers often segment product performance tiers by physically or soft-shielding compute units, leaving certain lower-tier or mobile variants with disabled processing cores and restricted features like Resizable BAR. Firmware-level manipulation exploits processor blocks like NVIDIA's falcon microcontroller architecture to execute custom payloads before the operating system's graphics driver loads.

**「Impact」** Users can temporarily unlock additional compute units and enable advanced features such as ReBAR on supported NVIDIA GPUs across Windows, Linux, and Hackintosh environments, though doing so requires disabling secure boot and is reversible upon power loss. However, the tool cannot bypass physical fuses, leaving memory specifications unchanged, and carries inherent risks that restrict it primarily to hardware enthusiasts.

**Tags**: `#hardware`, `#systems engineering`, `#rust`, `#gpu`, `#reverse engineering`

---

<a id="item-tech-news-10"></a>
### [Fingerprinting Terminal Emulators via Escape Sequences and Behavioral Metrics](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A presentation at the 40th Chaos Communication Congress explores how terminal emulators can be fingerprinted using craftily generated escape sequences and behavioral metrics. The talk examines the privacy and security implications of the detailed information terminal software inadvertently divulges when queried. Attendees and commenters noted specific leakage vectors, such as unique response latencies and font or capability indicators.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Background」** Terminal emulators communicate with shell applications and command-line tools using standard ANSI escape sequences and environment variables like TERM to control text formatting, cursor positioning, and color capabilities.

**「Impact」** Users and developers relying on terminal emulators face potential tracking and information leakage risks, as malicious websites or servers could theoretically identify client software configurations and unique behavioral traits without explicit consent.

**「Community Discussion」** Commenters discussed practical identification methods, with one contributor noting that automatic response latencies for Cursor Position Reports and unique Unicode width measurements can effectively identify terminal types. Another participant highlighted a legitimate use case where knowing the active font helps an ASCII art editor accurately render exported images, while others debated the privacy implications of auto-detection heuristics.

**Tags**: `#terminal-emulators`, `#security`, `#privacy`, `#command-line`, `#computer-systems`

---

<a id="item-tech-news-11"></a>
### [An Intuitive and Visual Guide to Large Language Models](https://www.jonathanlhuang.com/llms/) ⭐️ 7.0/10

Jonathan Huang published an intuitive and visually driven guide explaining the inner workings of large language models. The resource aims to make core concepts accessible through clear graphical explanations, though no source text is available for its detailed contents.

hackernews · jonathanhuang · Dec 30, 16:38 · [Discussion](https://news.ycombinator.com/item?id=51120884)

**「Background」** Explaining the internal mechanisms of large language models to general audiences has been approached through various educational essays and interactive visualizations, such as Stephen Wolfram's 2023 guide.

**「Community Discussion」** Commenters praised the guide's visual format, with some wishing textbooks adopted a similar style. However, critics noted the explanation is limited and serves primarily as an introductory resource rather than an exhaustive technical deep-dive.

**Tags**: `#artificial intelligence`, `#machine learning`, `#large language models`, `#educational resources`

---

<a id="item-tech-news-12"></a>
### [ByteDance Plans Seedance 3.0 Release Around 2027 Spring Festival](https://mp.weixin.qq.com/s/RUAZOS9RDUhlirSf-TL_8w) ⭐️ 7.0/10

ByteDance plans to release the Seedance 3.0 video generation model around the 2027 Spring Festival, featuring a larger parameter scale and enhanced agent capabilities. The new version was initially designed to combine generation and editing into a single workflow, allowing users to create videos with brief instructions and refine them through conversation. Meanwhile, Seedance's annualized recurring revenue has receded from a peak of nearly $4.5 billion in the second half of the year, driven by reduced production from domestic comic-drama companies, though overseas revenue now accounts for more than half of the total. A Volcano Engine representative stated that the revenue figures are inaccurate.

telegram · zaihuapd · Dec 30, 09:39

**「Background」** Seedance is a prominent AI-powered video generation model developed by ByteDance and integrated into platforms like Volcano Engine to serve both domestic and international digital media markets.

**「Impact」** Developers and content creators relying on AI video tools should prepare for deeper agentic editing workflows and potential parameter scaling in upcoming generation platforms.

**Tags**: `#artificial intelligence`, `#video generation`, `#ByteDance`, `#machine learning`, `#industry news`

---

<a id="item-tech-news-13"></a>
### [Qwen Releases Qwen-Image-3.5 Image Generation and Editing Model](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

On December 30, Alibaba's Qwen team released the Qwen-Image-3.5 model for image generation and editing. The model supports text-to-image, image-to-image, and multi-round editing, with official claims of maintaining pixel-level consistency across more than 100 editing rounds, referencing up to 10 input images, natively outputting RGBA transparent images, and rendering text in dozens of languages. API pricing is set at $0.008 per input image for both 1K and 2K resolutions, while output pricing is $0.012 per 1K image and $0.024 per 2K image.

telegram · zaihuapd · Dec 30, 09:56

**「Background」** AI image generation models have increasingly focused on multi-turn editing capabilities and maintaining identity or pixel consistency across successive modifications. Earlier generation models often suffered from visual drift or degradation during multi-round editing workflows.

**Tags**: `#artificial intelligence`, `#machine learning`, `#image generation`, `#computer vision`, `#open source`

---

<a id="item-tech-news-14"></a>
### [Xiaomi Releases Xiaomi-Robotics-2 Embodied AI Model With 20-Hour Continuous Operation](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi has released the Xiaomi-Robotics-2 embodied AI model, described as an out-of-the-box model for real-world scenarios that achieved a 78.1% average task progress and a 54.2% success rate across 48 open-task evaluations. In a Xiaomi automotive factory parts-unpacking station, the model drove two robots to operate autonomously and continuously for 20 hours, folding 3,294 material boxes. Xiaomi stated that the model achieves previous-generation full-dataset performance using only one-fifth of the fine-tuning data, and the company plans to open-source the model while providing API services.

telegram · zaihuapd · Dec 30, 11:40

**「Background」** Embodied AI models integrate machine learning algorithms directly into physical robotic systems to perceive, reason, and execute physical tasks autonomously in unstructured environments. Factory automation environments require high reliability and adaptability to handle repetitive, long-duration industrial workflows.

**「Impact」** Developers and robotics organizations will gain access to Xiaomi-Robotics-2 through its upcoming open-source release and API services, allowing them to leverage data-efficient fine-tuning for industrial automation applications.

**Tags**: `#Robotics`, `#Artificial Intelligence`, `#Embodied AI`, `#Open Source`, `#Automation`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Federal Reserve Signals Further Interest Rate Hikes Ahead](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

Federal Reserve meeting minutes show officials expect further interest rate hikes and are open to larger moves amid persistent inflation, following an increase of the key borrowing rate to a range of 4%-4.25% at their December 8-9 gathering.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** Central bank policymakers raised their collective estimate of the neutral rate—the theoretical level where interest rates neither stimulate nor slow the economy—to 3.4% as inflation continues to run above the Fed's 2% target.

**「Impact」** Investors and markets experienced volatility with mixed stock prices and fluctuating Treasury yields as traders priced in additional interest rate hikes for 2027.

**Tags**: `#Federal Reserve`, `#Interest Rates`, `#Monetary Policy`, `#Inflation`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [China Issues New Rules on Food Delivery Subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

On December 30, China's State Administration for Market Regulation released ten guidelines prohibiting food delivery platforms from forcing merchants and delivery riders to shoulder subsidy costs, and requiring platforms to disclose subsidy rules at least seven days in advance.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The market regulator issued the rules to curb non-competitive pricing and prevent platforms from using large-scale subsidies to squeeze competitors or harm the interests of merchants, riders, and consumers.

**Tags**: `#Regulation`, `#Food Delivery`, `#Market Competition`, `#Anti-Monopoly`, `#China Economy`

---

<a id="item-finance-news-3"></a>
### [China Regulates Automotive Payment Terms](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

China's Ministry of Industry and Information Technology and the State Administration for Market Regulation conducted on-site inspections at major automotive and battery enterprises, including BYD and Seres, to investigate payment terms and ensure timely settlements for suppliers.

telegram · zaihuapd · Dec 30, 10:01

**「Background」** Large manufacturing companies often extend the time they take to pay smaller suppliers, creating cash flow pressures for smaller businesses. The regulators are enforcing compliance with the Regulations on Ensuring Payments to Small and Medium-Sized Enterprises to improve supply chain payment practices.

**「Impact」** Automotive and battery supply chain suppliers face improved cash flow visibility as regulators establish permanent inspection mechanisms to shorten payment cycles.

**Tags**: `#Regulation`, `#Supply Chain`, `#Automotive Industry`, `#Policy`

---

<a id="item-finance-news-4"></a>
### [Samsung Reportedly Seeks 30% Mobile DRAM Price Increase from Apple](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

According to the Seoul Economic Daily, Samsung has reportedly requested a 30% price increase for mobile DRAM from Apple, while first-quarter mobile DRAM contract prices are forecast to rise by up to 21% quarter-over-quarter.

telegram · zaihuapd · Dec 31, 00:47

**「Background」** Mobile DRAM \(dynamic random-access memory, a type of computer memory used in phones\) supplies have tightened as manufacturers shift production capacity toward high-bandwidth memory and server DDR5 \(a newer, faster generation of double data rate memory\).

**「Impact」** Consumer electronics manufacturers face rising component costs as memory chip prices increase.

**Tags**: `#Samsung`, `#Apple`, `#DRAM`, `#Semiconductors`, `#Supply Chain`

---
{% endraw %}
