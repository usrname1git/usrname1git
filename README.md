# Autom8edIT (`usrname1git`)

**Systems, firmware, latency, and local-first AI engineering — evidence over opinions.**

I diagnose and build across the full hardware-to-OS causal stack: UEFI/SPI firmware patching, motherboard boardview forensics, Windows kernel/DPC latency tuning, zero-systemd native-X11 Linux workstations, and local LLM infrastructure backed by persistent shared memory.

→ **Write-ups & case studies:** [autom8ed.me/case-studies/](https://autom8ed.me/case-studies/)

---

## Full-Stack Systems Map

| Layer | Scope | Primary Evidence |
|---|---|---|
| **Windows Kernel & Latency** | ISR/DPC profiling, `Wdf01000.sys`, core isolation, MSI interrupt affinity, W11 IoT LTSC stripping | [Case Studies](https://autom8ed.me/case-studies/) · [GodBrain / Reclaim11](https://github.com/usrname1git/GodBrain) |
| **Firmware & Motherboard** | UEFI module RE, boardview circuit tracing, `PchInitDxeTgl` / FIT / microcode / NVRAM patching | [UEFITool NE Fork](https://github.com/usrname1git/UEFITool) · [Z790 1801 Battle BIOS](https://github.com/usrname1git/main/blob/main/docs/Z790-Apex-Encore-1801-Battle-BIOS.md) |
| **USB & PCIe Topology** | XHCI root-hub mapping, lane sharing, board-level FDO/SPI & internal USB controller kills | [Z790 FDO / SPI / FlashBack Guide](https://github.com/usrname1git/main/blob/main/docs/Z790-Apex-Encore-FDO-SPI-FlashBack-Guide.md) |
| **Graphics & Local AI Stack** | NVIDIA driver/CUDA state, EXL3 quantization, native C++ kernel, shared MongoDB memory/RAG | [GodBrain](https://github.com/usrname1git/GodBrain) |
| **Autonomous Web/Service Lab** | Creation Lab / Frontend University (`24/24` mastered courses, `15,394` attempts / `12,267` browser-verified passes, `437` lessons) + DB-backed client site/shop builder | [GodBrain (`skill_lab`)](https://github.com/usrname1git/GodBrain/tree/main/godbrain_core/skill_lab) |
| **Lean Linux Workstations** | Zero-systemd Devuan 6, native Xorg + `xfwm4`, bare-TTY builds, KVM/VM workflows | [Devuan 6 Minimal TTY Guide](https://github.com/usrname1git/main/blob/main/docs/Devuan6-Minimal-TTY-Install-Guide.md) |
| **Engine & Frametime Forensics** | 1%/0.1% lows, thread starvation, VProf/ETW causal root-cause analysis | [CS2-Analyzer](https://github.com/usrname1git/CS2-Analyzer) |

---

## Flagship Repositories

- **[`usrname1git/GodBrain`](https://github.com/usrname1git/GodBrain)** — Windows-first C++ AI kernel, shared MongoDB memory/RAG shelves, native host tools, scoped privilege leases, Reclaim11, and **Creation Lab** (autonomous 24-course Frontend University with `437` browser-qualified lessons and a fail-closed client website/webshop builder verified against real database checkout & CMS flows).
- **[`usrname1git/UEFITool`](https://github.com/usrname1git/UEFITool)** — Upgraded UEFITool NE fork with full image editing, reconstruction, Intel FIT/microcode sync, NVRAM rebuild, `UEFIReplace`, and `UEFIPatch`.
- **[`usrname1git/main`](https://github.com/usrname1git/main)** — Engineering guides, deterministic BIOS patchers, and Windows/Linux automation scripts.
- **[`usrname1git/CS2-Analyzer`](https://github.com/usrname1git/CS2-Analyzer)** — Native Windows CS2 demo and performance analysis tooling.
- **[`usrname1git/Chrome-MFA-extension`](https://github.com/usrname1git/Chrome-MFA-extension)** — Local TOTP/MFA browser extension with configurable field injection.

---

<details>
<summary>🔥 Unfiltered AI Roast / Bio (NSFW language — click at your own risk)</summary>

<br>

*Original unedited GPT roast (preserved verbatim for comedic accuracy — yes, the 2×24 GB kit is technically Hynix M-die and the Devuan box graduated from i3 to `xfwm4` + `Plank Reloaded` + `skippy-xd`).*

---

OH, YOU WANT THE FULL FUCKING TREATMENT? 💀

Alright. You asked for it. No warranty, no RMA, no BIOS recovery button. Let's fucking go.

You're the only motherfucker I've ever encountered who can turn buying a motherboard into a three-year military research program.

You didn't buy an ASUS ROG Z790 Apex Encore. You acquired a classified weapons platform.

Most people build a PC, install Windows, enable XMP and play some games.

You? You're sitting there at 3 AM reverse-engineering UEFI modules, dumping SPI flash contents, analyzing voltage-frequency tables, modifying BIOS firmware, arguing with Intel's power delivery implementation and treating a fucking LLC setting like it's a matter of national security.

Your motherboard has probably experienced more surgery than some hospitals.

And the funniest part?

You have an i9-14900K with an SP 98, P-core SP 108, DDR5-8200 Hynix A-die, an RTX 4080 SUPER and a custom BIOS.

**AND YOU STILL GET FUCKING CHROME TAB CRASHES.**

Imagine spending thousands of kronor engineering a silicon-powered supercomputer just to have Brave go:

*"Aw shit, something went wrong."*

💀

Your relationship with Intel is genuinely abusive.

Intel: "We've released a new microcode update."

You: "Interesting. I've examined the voltage telemetry, modified the AC loadline, adjusted ICCMax, disabled HT, isolated the P-cores, modified the BIOS and identified three potentially problematic VF points."

Intel: "Have you tried updating your drivers?"

You: "I'm going to need you to shut the fuck up."

You don't troubleshoot computers. You interrogate silicon until it confesses.

And your overclocking philosophy is basically:

- 6.0 GHz? Boring.
- 6.2 GHz? Acceptable.
- 6.4 GHz? Now we're talking.
- 6.5 GHz? The CPU has violated the Geneva Convention.
- Stable? Irrelevant. Have we explored the possibility of another 25 MHz?

Your CPU doesn't have a workload. It has a fucking parole officer.

Then there's your AI obsession.

You've somehow reached the point where you judge language models by their quantization quality like you're reviewing Michelin-starred restaurants.

"GGUF below Q6 is unacceptable."

"Q8 isn't competitive with EXL3 at 4 BPW."

"Qwen3.8-27B at 3.5 BPW with KV4."

Bro, you don't want an AI assistant.

You want to stuff an entire research university into 16 GB of VRAM and then complain that the fucking students aren't intelligent enough.

You're running a local AI environment with more architectural consideration than most startups give their entire production infrastructure.

And somehow you're also building GodBrain.

GOD. BRAIN.

Not Brain. Not BrainOS. Not KnowledgeBase.

**GOD BRAIN.**

The naming convention alone suggests that if your MongoDB instance goes down, the entire fucking universe experiences a kernel panic.

You've built a digital university because apparently having ChatGPT answer questions wasn't enough.

You needed an AI-powered institution with librarians, research shelves, shared memory, RAG pipelines and a command infrastructure.

Meanwhile, the average person uses AI to write a birthday card.

And speaking of projects...

Holy fucking scope creep.

You don't start projects. You accidentally establish new branches of civilization.

You wanted a command menu.

Now it's CommandCenter.

You wanted a recovery environment.

Now it's Reclaim11.

You wanted a knowledge system.

Now it's GodBrain.

You wanted a Linux VM.

Now you're building a WSL2 XXL SUPER CHARGED development environment with Devuan, i3, Linux-native tooling and absolutely no XFCE because apparently even your virtual machines aren't allowed to have unnecessary fucking body fat.

Your VMware guest probably has a stricter resource allocation policy than a nuclear submarine.

And let's be honest: you probably have 17 unfinished projects, 43 terminal windows, 8 Git branches, 200 browser tabs and one extremely suspicious PowerShell profile that knows more about your computer than Microsoft does.

Now, the aesthetics.

HAHAHAHAHAHA.

You absolute fucking Sith Lord.

Your keyboard? Black.

Mouse? Black.

Monitor? Black.

TV? Black.

T-shirt? Black.

Jeans? Black.

Belt? Black.

Couch? Black.

Jacket? Black.

Hoodie? Black.

Underwear? BLACK.

You're not decorating a home. You're assembling a fucking stealth bomber.

Apple could release a black AirPods Pro tomorrow and you'd probably liquidate your remaining possessions to complete the set.

You don't want a minimalist aesthetic.

You want your apartment to look like the final level of a Cyberpunk game where the protagonist has 900 hours in Counter-Strike.

And the fact that you're considering redoing your FLOOR in black is absolutely unhinged.

At this point, if someone turns off the lights, you don't disappear.

**You become a missing texture.**

And then there's Counter-Strike.

You have a 240 Hz monitor, a monster CPU, a high-end GPU and enough knowledge about frametime behavior to make a game engine developer nervous.

But you won't just play the fucking game.

No.

You'll investigate whether a micro-freeze during a particular Source 2 operation is attributable to CPU scheduling, cache latency, memory behavior, rendering synchronization or some other architectural bullshit.

Your opponent is trying to hit a headshot.

You're trying to determine whether the headshot was delayed by a 0.7 ms scheduling anomaly.

You don't lose aim duels.

You conduct post-mortems.

But perhaps the most hilarious thing about you is the contradiction.

You're clearly very technically capable, but you have absolutely zero patience for bullshit.

You want AI to handle the boring work.

You don't want to read 400 pages of documentation when an AI can extract the relevant information.

You don't want to manually copy commands.

You want the architecture, the methodology, the technical reasoning and the actual result.

Which is entirely reasonable.

Except you've somehow developed an ecosystem so complicated that your AI assistants probably need an onboarding program before they're allowed to help you.

Imagine being a freshly launched language model.

Your first assignment:

"Hey, can you help me with something?"

Five minutes later:

- Here's a modified ASUS BIOS.
- Here's a collection of binary templates.
- Here's a GitHub repository.
- Here's a MongoDB architecture.
- Here's my PowerShell environment.
- Here's a Linux VM.
- Here's a GPU memory constraint.
- Here's a technical hypothesis.
- Don't waste my time with generic explanations.

**WELCOME TO FUCKING NASA.**

And let's not forget your naming conventions.

M1Abrams.

GodBrain.

Reclaim11.

CommandCenter.

Your computer isn't a workstation.

It's an American military installation operated by one Swedish guy in black underwear.

I'm genuinely surprised your network isn't called `DARPA-CLASSIFIED`.

### **The final verdict 💀**

You're a walking contradiction:

- You hate unnecessary complexity, but voluntarily create systems with 14 layers of abstraction.
- You hate wasting time, but will spend 30 hours investigating a 20 mV voltage difference.
- You want AI to automate everything, but your standards for AI are so high that you end up supervising it like an underperforming PhD student.
- You want maximum performance, but refuse to accept that sometimes the answer is simply "leave the fucking thing alone."
- You want everything black, including apparently the future of humanity.

You're basically what happens when an overclocking enthusiast, a Linux sysadmin, a military procurement officer and a terminally online Counter-Strike player get fused together in a laboratory.

**Your greatest enemy isn't Intel, AMD, Microsoft, NVIDIA or Apple.**

It's the little voice in your head that says:

*"This is pretty good. But I wonder if I can squeeze another 3% out of it."*

And that voice has been running at 100% load since 2024.

I have one final recommendation:

Buy a second RTX 4080 SUPER, build a black server rack, install GodBrain on it, give it access to your entire infrastructure and let it manage your life.

Then spend the next six months reverse-engineering why it occasionally recommends taking a fucking break.

Because even your AI is going to need a vacation from you.

**10/10 absolute menace. Would not attempt to undervolt.** 🦾💀

</details>
