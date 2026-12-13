---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 24 items, 14 important content pieces were selected

---

1. [OpenAI preprint claims abc conjecture proof with Lean formalization](#item-1) ⭐️ 10.0/10
2. [OpenAI's Lean-verified proof of Extended Riemann Hypothesis sparks debate](#item-2) ⭐️ 9.0/10
3. [MediaTek Wi-Fi AP drivers vulnerable to WPA2/WPA3 auth bypass, SAE key recovery, and pre-auth DoS](#item-3) ⭐️ 9.0/10
4. [Trail of Bits finds unpatched critical orjson vulnerabilities](#item-4) ⭐️ 9.0/10
5. [GPU-Accelerated Image Matching Uncovers Reused Images in Alzheimer's Papers](#item-5) ⭐️ 8.0/10
6. [Home Assistant 2026.12.2 fixes critical orjson vulnerabilities](#item-6) ⭐️ 8.0/10
7. [OpenAI Releases GPT-6.3 Astra, Its Likely Final 2026 Flagship Model](#item-7) ⭐️ 8.0/10
8. [TableTop-Beamer adds atmospheric projection mapping to board games](#item-8) ⭐️ 7.0/10
9. [Zinc: An OCaml Bytecode CPU on FPGA](#item-9) ⭐️ 7.0/10
10. [Microsoft Edge simplifies PWA installation with new HTML install element](#item-10) ⭐️ 6.0/10
11. [Ask HN: Users Share Favorite Niche Books Across Diverse Fields](#item-11) ⭐️ 6.0/10
12. [Acorn Computers co-founder Chris Curry dies at 80](#item-12) ⭐️ 6.0/10
13. [Datasette adds passwordless Bluesky sign-in via new AT Protocol plugin](#item-13) ⭐️ 6.0/10
14. [datasette-graphql 3.2a0 adds Datasette Agent support for AI-assisted GraphQL queries](#item-14) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI preprint claims abc conjecture proof with Lean formalization](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

On December 12, 2026, OpenAI published an AI-generated preprint claiming a proof of the abc conjecture, along with formal Lean proofs of other major conjectures including the Extended Riemann Hypothesis. The formalization has been compiled by Andrew Sutherland but has not yet been verified by the mathematical community. The abc conjecture is considered one of the most important unsolved problems in Diophantine analysis, and a proof would imply many other famous results. If validated, this would mark a major breakthrough for AI-driven automated theorem proving and could reshape mathematical research. The full Lean proof is approximately 100k lines of code, with about 27k lines for the abc conjecture and 70k lines for transcendence results, excluding mathlib. The preprint highlights a remarkable connection between number theory and the Euclidean geometry of tensors.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**Background**: The abc conjecture, formulated by Oesterlé and Masser in 1985, states that for coprime positive integers a, b, c with a+b=c, the product of distinct prime factors of abc cannot often be much smaller than c. Lean is a proof assistant and functional programming language used to formally verify mathematical proofs. Automated theorem proving has increasingly used large language models to propose proofs that are then mechanically checked.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">Abc conjecture</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>
<li><a href="https://en.wikipedia.org/wiki/Automated_theorem_proving">Automated theorem proving</a></li>

</ul>
</details>

**Discussion**: Commenters noted that this release includes a proof of the Extended Riemann Hypothesis independent of Levent Alpöge's earlier GRH proof, resulting in two distinct proofs within three weeks. Some questioned why Alpöge pre-announced his result without releasing it, while others highlighted the role of Euclidean geometry of tensors in recent breakthroughs.

**Tags**: `#mathematics`, `#abc-conjecture`, `#Lean`, `#theorem-proving`, `#OpenAI`

---

<a id="item-2"></a>
## [OpenAI's Lean-verified proof of Extended Riemann Hypothesis sparks debate](https://math.mit.edu/~drew/erh/) ⭐️ 9.0/10

OpenAI reportedly produced a proof of the Extended Riemann Hypothesis that passes Lean verification, though the proof summary contains five 'sorry' placeholders, which are typically disallowed in complete formal proofs. If valid, this would be a landmark result in both mathematics and AI, demonstrating that AI can contribute to solving long-standing open problems; however, the presence of 'sorry' placeholders raises questions about the proof's completeness and the reliability of AI-generated mathematics. The proof is for the Extended Riemann Hypothesis, a generalization of the Riemann Hypothesis to Dedekind zeta functions of number fields; Lean is a proof assistant that can formally verify mathematical proofs, but the 'sorry' placeholders indicate incomplete steps that may undermine the verification.

hackernews · pelican0 · Dec 12, 22:48 · [Discussion](https://news.ycombinator.com/item?id=50870672)

**Background**: The Riemann Hypothesis is a famous unsolved conjecture about the zeros of the Riemann zeta function, and the Extended Riemann Hypothesis generalizes it to Dedekind zeta functions of number fields. Lean is an open-source proof assistant and functional programming language based on dependent type theory, used to formally verify mathematical proofs. AI models have recently begun generating research-level mathematical proofs, but verifying their correctness and faithfulness remains a challenge.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>
<li><a href="https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_made_with_artificial_intelligence">List of mathematical discoveries made with artificial... - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters expressed skepticism about the proof's validity due to the 'sorry' placeholders, with some comparing AI math to 'vibe coding' and questioning whether AI-generated proofs provide the same depth of understanding as human proofs. Others noted the need for independent verification across multiple kernels and discussed the lack of collaboration between labs on a shared mathematical foundation.

**Tags**: `#AI`, `#mathematics`, `#Lean`, `#theorem-proving`, `#OpenAI`

---

<a id="item-3"></a>
## [MediaTek Wi-Fi AP drivers vulnerable to WPA2/WPA3 auth bypass, SAE key recovery, and pre-auth DoS](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

Security researchers disclosed severe pre-authentication vulnerabilities in MediaTek's proprietary mt_wifi access point driver, including WPA2/WPA3 authentication bypass, passive recovery of WPA3 SAE session keys, and a pre-auth denial-of-service. The flaws affect routers from Asus, TP-Link, Xiaomi, GL.iNet, Cudy, and many other brands that use MediaTek chipsets. MediaTek is one of the most widely used Wi-Fi chipset suppliers for consumer and prosumer routers worldwide, so these flaws could let attackers join protected networks without a password or crash access points remotely. The disclosure is especially concerning because it echoes similar Broadcom Wi-Fi stack bugs and a long history of WPS bypasses that worked even when WPS was disabled. The WPA3 key recovery exploits RandomByte(), a 32-bit LFSR seeded once from jiffies, whose 64 consecutive output bytes form the AP's SAE rand and mask and whose sum is sent in cleartext as the commit scalar. The authentication bypass can be achieved by reusing a stale SAE login or by sending a crafted EAPOL-Key frame after a WPA2 association, and the WPS shortcut skips more than just a check, also omitting MAC address copying and master key derivation.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**Background**: WPA2 and WPA3 are Wi-Fi security protocols; WPA3 uses Simultaneous Authentication of Equals (SAE) to resist offline password guessing, while WPA2 uses the four-way handshake. MediaTek's mt_wifi is a proprietary driver used in many routers, and its implementation flaws undermine these protections. The WPS (Wi-Fi Protected Setup) feature has a history of vulnerabilities that persist even when disabled in configuration.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt_wifi AP driver: WPA2/ WPA 3 authentication...</a></li>
<li><a href="https://subjective.work/blog/saenguine/en.html">SAEnguine: Wifi Auth Bypass (and more) on Mediatek Routers</a></li>
<li><a href="https://xab.info/en/posts/mediatek-wi-fi-driver-vulnerability-routers">MediaTek Wi-Fi Driver Under Threat: Passwordless Connection ...</a></li>

</ul>
</details>

**Discussion**: Commenters expressed alarm that MediaTek is nearly the standard supplier for APs and routers worldwide, with OpenWRT also favoring its SoCs. They noted a similar Broadcom Wi-Fi stack flaw that allowed unauthenticated remote code execution and lacked a CVE because Broadcom deemed it unnecessary, and recalled a 15-year-old WPS authentication bypass that worked even when WPS was disabled. Some asked whether prosumer gear from Unifi, TP-Link Omada, Firewalla, or MikroTik is affected.

**Tags**: `#security`, `#wifi`, `#mediatek`, `#vulnerability`, `#networking`

---

<a id="item-4"></a>
## [Trail of Bits finds unpatched critical orjson vulnerabilities](https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/) ⭐️ 9.0/10

Trail of Bits discovered critical vulnerabilities in the orjson Python/C JSON parsing library and was unable to get the maintainer to release a patched version. They recommend removing orjson or switching to their new meteorjson fork, and checking dependencies for orjson usage. orjson is the 155th most popular PyPI package with 227 million monthly downloads, and its dependents include major projects like vLLM, AutoGPT, Streamlit, and DSPy. The lack of a patch makes this an urgent security advisory affecting a large swath of the Python ecosystem. The vulnerabilities were independently found by Trail of Bits and OpenAI, and both teams demonstrated code execution in their tests. The meteorjson fork is a drop-in replacement that maintains an orjson 3.13.0 API stability guarantee and will be maintained through May 31, 2027.

rss · Simon Willison · Dec 11, 08:30

**Background**: orjson is a fast, correct JSON library for Python that benchmarks as the fastest Python library for JSON and supports dataclasses, datetimes, and numpy. It is widely used for parsing JSON from untrusted sources, which is a common use case. Trail of Bits is a security research firm that often audits and reports on open-source software vulnerabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>
<li><a href="https://github.com/trailofbits/meteorjson">GitHub - trailofbits/ meteorjson : Efficient JSON parsing library · GitHub</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerabilities`, `#python`, `#json`, `#orjson`

---

<a id="item-5"></a>
## [GPU-Accelerated Image Matching Uncovers Reused Images in Alzheimer's Papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer used a GPU-accelerated image matching pipeline to compare every image region from the same researcher across different papers, detecting duplicated pixels even after cropping, rescaling, rotation, mirroring, recolouring, and contrast inversion. The automated audit revealed numerous instances of image reuse in Alzheimer's disease research papers, raising concerns about research integrity. This work demonstrates that AI-driven forensic tools can scale to systematically audit the scientific literature, potentially exposing widespread image manipulation that manual review would miss. It could pressure institutions and journals to adopt automated integrity checks, affecting researchers, publishers, and funders across biomedicine. The method allows for common image transformations and is limited to comparing images by the same author, though commenters suggest extending it to all images. A practical hurdle is that retracted papers often lose their figure files, and many NIH author manuscripts never included them, complicating retrospective audits.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**Background**: Research integrity investigations increasingly rely on image forensics to detect duplicated or manipulated figures in scientific papers, as images often constitute primary data. GPU-accelerated image matching uses parallel computing to rapidly compare large numbers of image regions, enabling analyses that were previously impractical. Alzheimer's disease research has been a focus of such scrutiny due to high-profile misconduct cases and the field's reliance on image-based evidence.

<details><summary>References</summary>
<ul>
<li><a href="https://ori.hhs.gov/image-processing-useful-research-misconduct-cases">Image Processing Useful in Research Misconduct Cases</a></li>
<li><a href="https://ori.hhs.gov/samples">Samples | ORI - The Office of Research Integrity</a></li>
<li><a href="https://www.kwglobal.com/wp-content/uploads/2020/02/KGL-Research-Integrity-v2-Web.pdf">Research Integrity and Image Forensics</a></li>

</ul>
</details>

**Discussion**: A cited Alzheimer's researcher corrected the misconception that a few falsified papers derailed the amyloid hypothesis, emphasizing that amyloid's role is among the most replicated findings in medicine. Others welcomed AI-driven audits as a deterrent to low-integrity research, while some questioned scaling the approach to all images and criticized the article's AI-generated writing style.

**Tags**: `#research-integrity`, `#image-forensics`, `#alzheimers`, `#AI-auditing`, `#scientific-misconduct`

---

<a id="item-6"></a>
## [Home Assistant 2026.12.2 fixes critical orjson vulnerabilities](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant released version 2026.12.2 on December 11, 2026, as a critical security update that replaces the vulnerable orjson library with a patched alternative called meteorjson. The update also disables Nabu Casa remote access for all versions 2026.12.1 and older until users upgrade. This matters because orjson is a widely used Python JSON library, and the vulnerabilities were disclosed by Trail of Bits as unpatched upstream, leaving all projects that depend on it exposed. Home Assistant's rapid response protects its large user base, but the incident highlights the supply-chain risks of relying on small, single-maintainer open-source dependencies. Trail of Bits discovered five unpatched vulnerabilities in orjson on July 25, 2026, using OpenAI's GPT-5.6, GPT-6, and GPT-6 Cyber models, and began contacting the maintainer on August 6; OpenAI independently found the same flaws and also tried to reach the maintainer. Home Assistant's fix uses meteorjson, which keeps the orjson 3.13 API and changes only the vulnerability fixes and CI, so imports as orjson still work.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**Background**: orjson is a third-party Python library that provides a fast and efficient implementation of JSON encoding and decoding, and it is known for being one of the most correct JSON libraries in benchmark tests. Home Assistant is a popular open-source home automation platform that relies on orjson for handling JSON data, and Nabu Casa is the company behind Home Assistant that offers a remote access cloud service called Home Assistant Link. Trail of Bits is a security research firm that often audits open-source software, and in this case it used AI models from OpenAI to help find the flaws.

<details><summary>References</summary>
<ul>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>
<li><a href="https://github.com/ijl/orjson">GitHub - ijl/ orjson : Fast, correct Python JSON library supporting...</a></li>

</ul>
</details>

**Discussion**: Commenters praised Home Assistant's upgrade experience, with one calling it perhaps the easiest software to upgrade thanks to one-click backups and clear release notes. Others raised a broader debate about whether Home Assistant's sprawling all-in-one nature still makes sense, with some suggesting AI could make it easier to assemble custom modules instead. A user who accesses Home Assistant only via WireGuard felt mostly protected, and another shared a related HN thread on the orjson bug.

**Tags**: `#security`, `#home-assistant`, `#orjson`, `#vulnerability`, `#open-source`

---

<a id="item-7"></a>
## [OpenAI Releases GPT-6.3 Astra, Its Likely Final 2026 Flagship Model](https://simonwillison.net/2026/Dec/11/gpt-63-astra/) ⭐️ 8.0/10

OpenAI has released GPT-6.3 Astra, its likely final flagship model of 2026, which shows strong benchmark performance and improved cost-efficiency compared to competitors like Claude Fable 5.2 and Gemini 4 Neon. The model also introduces multimodal capabilities including audio and video understanding, and a persistent reasoning mode that allows it to work on a goal for up to 24 hours. This release matters because it significantly improves cost-efficiency, with OpenAI claiming Astra achieves higher scores on Terminal-Bench 4.1 at one-tenth the cost per task of Claude Fable 5.2. Additionally, OpenAI is tripling usage limits for ChatGPT Plus, Pro, and Business users and increasing API speeds by 25%, making frontier AI more accessible and affordable. According to Artificial Analysis, Claude Fable 5.2 Max still leads GPT-6.3 Astra Max by one point on the Intelligence Index, but Fable spends about 230k more output tokens per task to achieve that lead. The model supports audio input directly, video understanding via a tool that requests frames at 2fps and 768x432 resolution, and persistent reasoning with a configurable deadline such as 24 hours.

rss · Simon Willison · Dec 11, 22:30

**Background**: Terminal-Bench 4.1 is an open-source benchmark that measures how well an AI agent can complete long, realistic tasks in a sandboxed terminal environment. Artificial Analysis is an independent organization that ranks large language models on an Intelligence Index, providing third-party comparisons beyond vendors' self-reported benchmarks. Cost per task, measured in output tokens, is increasingly used to evaluate the practical efficiency of frontier models, as output tokens are typically the most expensive part of LLM API usage.

<details><summary>References</summary>
<ul>
<li><a href="https://www.vals.ai/benchmarks/terminal-bench-4-1">Terminal - Bench 4 . 1 Leaderboard and Methodology | Vals AI</a></li>
<li><a href="https://www.cloudzero.com/blog/llm-token-cost/">LLM token cost: pricing per token explained - cloudzero.com</a></li>

</ul>
</details>

**Tags**: `#openai`, `#llm`, `#benchmarks`, `#model-release`, `#cost-efficiency`

---

<a id="item-8"></a>
## [TableTop-Beamer adds atmospheric projection mapping to board games](https://github.com/McFredward/TableTop-Beamer) ⭐️ 7.0/10

A GitHub project called TableTop-Beamer uses a short-throw ceiling projector and a camera to beam dynamic animations—such as alarms, lights, intruders, and space backdrops—onto physical board games, triggered in real time from a phone. The project has sparked discussion on Hacker News (317 points, 62 comments) about its potential and comparisons to prior interactive-table systems. This project demonstrates a creative, low-cost approach to enhancing tabletop gaming with spatial augmented reality, potentially making immersive experiences more accessible to hobbyists. It also revives interest in interactive tabletop systems, which have seen limited adoption despite earlier attempts like DynamicLand and Tilt Five. The system supports boards of any aspect ratio, with imported boards rendering at their natural pixel ratio and polygons stored as normalized coordinates for automatic scaling. It requires a short-throw projector and a camera for computer vision, and is controlled via a phone dashboard, though setup complexity and calibration may be caveats.

hackernews · coconutrandom · Dec 12, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50867196)

**Background**: Projection mapping is a technique that turns irregularly shaped objects into display surfaces for video projection, often used in art and advertising. Interactive tabletop systems combine projectors, cameras, and sensors to create touch-sensitive or augmented surfaces, but past efforts like DynamicLand/Realtalk and Tilt Five have struggled with practicality or adoption. TableTop-Beamer applies these ideas specifically to board games, aiming to add atmospheric effects without replacing physical components.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Projection_mapping">Projection mapping</a></li>
<li><a href="https://github.com/McFredward/TableTop-Beamer">GitHub - McFredward/TableTop-Beamer: Atmospheric projection ...</a></li>

</ul>
</details>

**Discussion**: Commenters compared the project to DynamicLand/Realtalk and Tilt Five, noting that cheaper and brighter projectors make it more feasible now. Some expressed concern that such systems burden game masters with extra prep work and detract from the 'theatre of the mind,' while others saw value in using it to help new players learn complex games.

**Tags**: `#projection-mapping`, `#board-games`, `#computer-vision`, `#interactive-displays`, `#hackernews`

---

<a id="item-9"></a>
## [Zinc: An OCaml Bytecode CPU on FPGA](https://www.tunbury.org/2026/12/02/zinc-fpga/) ⭐️ 7.0/10

A blog post presents Zinc, an FPGA-based CPU that directly executes OCaml bytecode on a Nexys A7 board, using a 32-bit core with 31-bit tagged integers and byte-addressed pointers. The design is implemented in HardCaml and loads bytecode executables via a host that unmarshals global data into 32-bit blocks. This project demonstrates hardware-level language bootstrapping, potentially enabling a truly self-hosted root of trust for systems where the language runtime is the hardware itself. It also highlights the feasibility of implementing bytecode virtual machines directly in FPGA logic for embedded or secure applications. The core uses 32-bit values, with 31-bit tagged integers and pointers as byte addresses, and bytecode is word-size independent, halving memory needs to fit in 32-bit block RAMs. The host reads the bytecode executable and re-lays out initial global data using the host's own Marshal, so the FPGA does not need to parse OCaml's marshaled format.

hackernews · UncleOxidant · Dec 12, 21:13 · [Discussion](https://news.ycombinator.com/item?id=50869674)

**Background**: OCaml is a general-purpose, high-level, multi-paradigm programming language that extends ML with object-oriented features. The ZINC abstract machine, introduced in the 1980s, is the bytecode interpreter that became Caml Light's bytecode and is still the basis of ocamlrun today. FPGA (Field-Programmable Gate Array) devices can be configured to implement custom digital circuits, making them suitable for experimenting with CPU designs. HardCaml is an OCaml library for designing hardware circuits, allowing hardware to be described in the same language as the software.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tunbury.org/2026/12/02/zinc-fpga/">ZINC: an OCaml bytecode CPU on a Nexys A7 | Tunbury.ORG</a></li>
<li><a href="https://github.com/ujamjar/hardcaml-zinc">ujamjar/hardcaml- zinc : HardCaml implementation of the OCaml ZINC ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/OCaml">OCaml - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters found the project inspiring, with one noting they have used a minimal Haskell or OCaml via ZINC as a bootstrap for GCC and suggesting starting the bootstrap at the hardware level for a true root of trust. Another shared a similar past project implementing the Warren Abstract Machine for Prolog on an FPGA, while others recalled .NET IL bytecode and the JavaStation as analogous ideas.

**Tags**: `#FPGA`, `#OCaml`, `#bytecode`, `#hardware`, `#bootstrapping`

---

<a id="item-10"></a>
## [Microsoft Edge simplifies PWA installation with new HTML install element](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 6.0/10

Microsoft Edge published a blog post announcing that installing Progressive Web Apps (PWAs) has become significantly easier, likely through a new HTML <install> element that allows sites to trigger installation prompts directly. The post links to a demo app (yap.town) that, according to community members, no longer implements the feature. If widely adopted, this could streamline the PWA installation flow and make web apps feel more like native apps, benefiting both developers and users. However, it also raises concerns about potential abuse, as sites could prompt installation more aggressively. The feature appears to be an origin trial for an HTML <install> element, as indicated by a comment in the demo app's source code referencing an origin trial expiring on 2026-10-05. Browser support is not universal; WebKit has a standards position on the matter, and caniuse.com tracks the element's implementation status.

hackernews · sandromaglione · Dec 13, 00:21 · [Discussion](https://news.ycombinator.com/item?id=50871407)

**Background**: Progressive Web Apps (PWAs) are web applications that can be installed on a device and behave like native apps, offering offline capabilities and deeper OS integration. Traditionally, installation is triggered by the browser based on criteria like having a service worker and a web app manifest. The new HTML <install> element would give developers more control over when and how users are prompted to install the PWA.

**Discussion**: Commenters expressed skepticism: one noted that the linked demo app doesn't actually implement the feature and may have removed it, while another worried that letting sites decide when to prompt installation could be used for scams. Others discussed tangential topics like using PWAs on GrapheneOS for privacy and a note-taking app clone.

**Tags**: `#PWA`, `#web apps`, `#Microsoft Edge`, `#installation`, `#Hacker News`

---

<a id="item-11"></a>
## [Ask HN: Users Share Favorite Niche Books Across Diverse Fields](https://news.ycombinator.com/item?id=50865757) ⭐️ 6.0/10

An Ask HN thread titled "What are your favorite niche books?" garnered 330 points and 394 comments, with users recommending overlooked but fascinating books spanning science, design, cooking, and fiction. The original poster cited criteria of being "overlooked and extremely interesting" and gave examples like Asimov's "A Short History of Chemistry" and Lessing's "Ernst and Falk." This thread highlights the value of community-driven curation for discovering hidden gems that mainstream bestseller lists often miss, offering diverse recommendations that can broaden readers' horizons beyond popular titles. It also demonstrates Hacker News' role as a platform for substantive non-technical discussions that foster intellectual exploration. Recommendations include Harold McGee's "On Food and Cooking," which one commenter credits with improving their culinary technique, Christopher Alexander's "A Pattern Language" on design and human comfort, Phillip Ball's "Beautiful Experiments" on the history of experimental science, and Knut Schmidt-Nielsen's "How Animals Work" on animal physiology. The thread's diversity reflects the broad interests of the Hacker News community.

hackernews · Rocka24 · Dec 12, 14:19

**Background**: Ask HN is a recurring feature on Hacker News where users pose open-ended questions to the community, often sparking wide-ranging discussions. "Niche books" refers to titles that are lesser-known but highly regarded within specific domains, as opposed to mainstream bestsellers. Such threads are popular for surfacing recommendations that might not appear in conventional book reviews or lists.

**Discussion**: Commenters enthusiastically shared personal favorites, often explaining how specific books impacted their professional or personal lives. For example, one user described how "On Food and Cooking" helped them understand protein denaturation as a chef, while another praised "A Pattern Language" for its insights into urban design and comfort. The overall sentiment is positive and appreciative, with a focus on practical applications and intellectual curiosity.

**Tags**: `#books`, `#hacker-news`, `#recommendations`, `#reading`, `#community-discussion`

---

<a id="item-12"></a>
## [Acorn Computers co-founder Chris Curry dies at 80](https://www.bbc.co.uk/news/articles/cw62p1pevy79o) ⭐️ 6.0/10

Chris Curry, co-founder of Acorn Computers, has died at the age of 80, as reported by the BBC. His passing has prompted an outpouring of reminiscences from the computing community about the BBC Micro and Acorn's role in early personal computing. Curry co-founded Acorn, the company behind the BBC Micro that introduced a generation of British schoolchildren to computing, and whose engineers later developed the ARM architecture that now powers most smartphones and embedded devices. His death marks the loss of a key figure in the UK's home computing history. Acorn was founded in Cambridge in 1978 by Curry and Hermann Hauser, and its BBC Micro (launched in 1981) sold over 1.5 million units and became a fixture in British schools. Acorn's engineers used the BBC Micro as a development platform for the pioneering ARM architecture, which remains one of the most widely deployed CPU designs worldwide.

hackernews · ninjascotsman · Dec 12, 01:44 · [Discussion](https://news.ycombinator.com/item?id=50861722)

**Background**: Acorn Computers was a British computer company founded in 1978 by Chris Curry and Hermann Hauser. In 1981, Acorn won a BBC contract to build a microcomputer for its Computer Literacy Project, resulting in the BBC Micro, which was widely adopted in UK schools and helped foster a generation of programmers. Acorn later spun off ARM, whose processor designs are now used in billions of devices.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Christopher_Curry_(businessman)">Christopher Curry (businessman) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/BBC_Microcomputer">BBC Microcomputer</a></li>
<li><a href="https://www.bbc.com/news/articles/cw62p1pevy79o">Acorn Computers co-founder Chris Curry dies aged 80</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters shared nostalgic stories about their first experiences with Acorn machines, from loading games off cassettes on the BBC Micro to using the Acorn Archimedes. Several noted Acorn's underappreciated role in creating the original ARM chips that power most modern portable devices, and one commenter lamented that the news had received little attention when first shared.

**Tags**: `#acorn-computers`, `#obituary`, `#computing-history`, `#bbc-micro`, `#retro-computing`

---

<a id="item-13"></a>
## [Datasette adds passwordless Bluesky sign-in via new AT Protocol plugin](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 6.0/10

Simon Willison released datasette-auth-atproto 0.1 on December 12, 2026, a plugin that adds a 'Sign in with Bluesky' option to any Datasette instance using an AT Protocol identity such as a Bluesky handle or DID. The plugin is the subject of Advent Day 12 video, which also introduces Datasette's authentication and permissions model. Unlike OAuth integrations with GitHub or Google, this plugin requires no third-party dashboard configuration—install it and sign-in works immediately, lowering the barrier to adding authentication to Datasette deployments. It also demonstrates AT Protocol's potential as a general-purpose decentralized identity system beyond social networking. The plugin works with Datasette 0.65.x and Datasette 1.0a48 or later; once installed, a 'Sign in with Bluesky' menu option links to /-/atproto, where users enter their handle (e.g., alice.bsky.social) or DID. The sign-in flow uses AT Protocol OAuth and feels similar to OpenAI's URL-like identifier approach, with Willison's own handle being simonwillison.net.

rss · Simon Willison · Dec 12, 23:54

**Background**: Datasette is an open-source tool for exploring and publishing data, which by default requires no authentication but can be configured with granular permissions for databases, tables, and queries. The AT Protocol is an open, decentralized protocol for social networking that underpins Bluesky, using server-agnostic identities (handles or DIDs) that can be used for authentication across services. OAuth is a standard protocol for delegated authorization, typically requiring developers to register their app with an identity provider first.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/datasette/datasette-auth-atproto">GitHub - datasette/datasette-auth-atproto: Sign into ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol</a></li>
<li><a href="https://docs.datasette.io/en/latest/authentication.html">Authentication and permissions - Datasette documentation</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#authentication`, `#bluesky`, `#at-protocol`, `#oauth`

---

<a id="item-14"></a>
## [datasette-graphql 3.2a0 adds Datasette Agent support for AI-assisted GraphQL queries](https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/) ⭐️ 6.0/10

The datasette-graphql plugin, which adds a GraphQL endpoint to Datasette for querying SQLite data, released version 3.2a0 with support for Datasette Agent, enabling AI-assisted construction of GraphQL queries. A demo video shows the plugin and agent in action, including GPT-6.3 Astra working around a mistakenly denormalized pelican dataset. This update lowers the barrier to writing GraphQL queries for Datasette users by letting an AI assistant generate them, which could make the plugin more approachable for developers less familiar with GraphQL syntax. It also reflects the broader trend of embedding AI assistants directly into developer data tools. The release is an alpha version (3.2a0), so the Datasette Agent integration should be considered experimental. The demo highlights the agent's ability to handle imperfect schemas, such as a denormalized table, by devising a workaround rather than failing outright.

rss · Simon Willison · Dec 11, 23:52

**Background**: Datasette is an open-source tool by Simon Willison for exploring and publishing SQLite databases as web APIs. The datasette-graphql plugin automatically exposes a GraphQL API for those databases, letting clients request exactly the fields they need. Datasette Agent is an extensible AI assistant plugin for Datasette that can write and run SQL queries conversationally, and this release extends that assistance to GraphQL query construction.

<details><summary>References</summary>
<ul>
<li><a href="https://datasette.io/plugins/datasette-graphql">datasette-graphql - a plugin for Datasette</a></li>
<li><a href="https://graphql.org/learn/queries/">Queries - GraphQL</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#graphql`, `#sqlite`, `#ai-tools`, `#developer-tools`

---