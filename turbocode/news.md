---
title: "TurboCode 0.69: see what the model did"
layout: turbocode
tc_page: news
toc:
  - { id: news-0-69, title: "0.69 · Turn receipts" }
  - { id: news-0-68, title: "0.68 · Claude models" }
  - { id: news-0-67, title: "0.67 · Task list" }
  - { id: news-0-66, title: "0.66 · System Prompts" }
  - { id: news-0-65, title: "0.65 · First-launch setup" }
  - { id: news-0-64, title: "0.64 · Studio" }
  - { id: news-0-61, title: "0.61 · Dynamic routing" }
  - { id: news-0-6, title: "0.6 · Xcode integration" }
permalink: /turbocode/news/
description: What's new in TurboCode 0.68 and 0.69, from Claude models to live commands, turn receipts, and a context breakdown.
---

<div class="product-news-page">
    <header class="product-news-hero">
        <div class="product-news-hero__copy">
            <div class="crumb">turbocode / news · versions 0.68 and 0.69</div>
            <h1>See what the model did.</h1>
            <p class="product-news-hero__lead">TurboCode 0.69 shows commands while they run and ends each turn with a receipt of what was edited and run. It builds on 0.68, which brought Claude models to Coding and Studio.</p>
            <div class="product-news-hero__meta">
                <span>Current release</span>
                <span>23 December 2026</span>
            </div>
        </div>
    </header>

    <section class="product-news-section product-news-section--intro" id="news-0-69">
        <div class="product-news-section__label">
            <p class="product-eyebrow">0.69 · What’s new</p>
        </div>
        <div class="product-news-copy">
            <p>Each command now appears in the chat while it runs, with the time elapsed, and takes its result when it finishes. When the turn ends, a receipt under the answer lists the files it edited, with <strong>Undo</strong> and <strong>Review</strong>, and the commands it ran, with exit code and duration. The receipt comes from the tools, not from the model’s own account, so you can check whether the tests really ran.</p>
            <figure class="product-demo__frame">
                <img src="{{ '/assets/images/turbocode/turn-context-0-69.webp' | relative_url }}" width="2000" height="1232" alt="TurboCode 0.69: a Coding chat that checks Git status, the Environment inspector on the right, and the Context popover open above the composer.">
                <figcaption>The Environment inspector on the right, and the context breakdown above the composer.</figcaption>
            </figure>
            <p>The inspector now opens with the session’s environment: workspace, Git branch, <code>AGENTS.md</code>, and connectors. Below it, changes start from a list of files, for this chat or for everything uncommitted. In the composer, click <strong>Context</strong> to see how much goes to tools, the system prompt, and the conversation, and compact it from there with the models that support it.</p>
            <p>Reviewing is closer to hand, too. You can comment on the lines of an applied edit and send your notes to the model, and <strong>Commit…</strong> prepares a commit request for you to read and send. In a long answer, a bar at the top keeps your request in view with the progress of its task list.</p>
            <div class="product-actions">
                <a class="product-button product-button--primary" href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.69" target="_blank" rel="noopener noreferrer">Release v0.69</a>
                <a class="product-button" href="{{ '/turbocode/changelog/' | relative_url }}#release-0-69">Technical changelog</a>
            </div>
        </div>
    </section>

    <section class="product-news-section product-news-section--intro" id="news-0-68">
        <div class="product-news-section__label">
            <p class="product-eyebrow">0.68 · 18 December 2026</p>
        </div>
        <div class="product-news-copy">
            <p>Add your Anthropic key under <strong>Settings → Providers</strong> and Claude joins the composer, your profiles, and Studio. Settings lists the models your key can reach, and the composer offers the effort levels each one supports. You also choose the context window, from 50,000 to 200,000 tokens, and long chats compact themselves to stay inside it. DeepSeek gets the same model list, so neither provider needs a hand-edited file.</p>
            <p>Reasoning is easier to follow. While a model thinks, the Apple on-device model describes in a short phrase what it is considering, next to a small animated wave and the elapsed time of the whole turn. Captions are never saved or sent to the working model, and they need Apple Intelligence; without it, the plain “Reasoning” label stays.</p>
            <p>Failed tool calls are less disruptive, too. When a model sends malformed arguments, TurboCode tells it what was wrong inside the same turn so it can try again, and if a turn does end that way, “continue” picks up with the request still in the conversation.</p>
            <p>One thing to know before you update: <strong>Editorial Desk</strong> is now optional and off by default, for existing users too. Your drafts are kept, and you can turn it back on under <strong>Settings → Editorial Desk</strong>.</p>
            <div class="product-actions">
                <a class="product-button" href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.68" target="_blank" rel="noopener noreferrer">Release v0.68</a>
                <a class="product-button" href="{{ '/turbocode/changelog/' | relative_url }}#release-0-68">Technical changelog</a>
            </div>
        </div>
    </section>

    <section class="product-news-section product-news-section--intro" id="news-0-67">
        <div class="product-news-section__label">
            <p class="product-eyebrow">0.67 · 29 November 2026</p>
        </div>
        <div class="product-news-copy">
            <p>Before multi-step work, the model now writes its plan in a quiet frame above the reply: one dot per step, filled as each step finishes, with a soft pulse on the one in progress. The list updates as work turns up and is saved with the session. It is there in every Coding and Studio session, custom profiles and custom prompts included, and two built-in skills, <code>plan</code> and <code>tasks</code>, teach the model how to split work into steps you can check.</p>
            <figure class="product-demo__frame">
                <video controls playsinline preload="metadata" poster="{{ '/assets/images/turbocode/task-list-poster.jpg' | relative_url }}" aria-label="TurboCode 0.67 demo: a Studio session plans and builds a one-page website, ticking off its task list">
                    <source src="{{ '/assets/video/turbocode-0-67-task-list.mp4' | relative_url }}" type="video/mp4">
                    Your browser does not support embedded video.
                </video>
                <figcaption>A Studio session plans a coffee roastery’s web page, works through its task list, and opens the result in the Artifacts inspector.</figcaption>
            </figure>
            <p>Sessions can now search the web. Turn on <strong>Web Search</strong> for a chat and TurboCode asks your own SearXNG instance first, then Brave when SearXNG is off or fails, and hands the model numbered sources it can cite. Searches run on the Mac, so the Brave key never enters Studio’s VM, and the model never chooses a URL.</p>
            <p>Bash is quieter as well: ordinary commands that stay inside the workspace, like <code>ls -la</code>, no longer ask for approval, and when one does, the card says what was stopped and which paths are outside. Prassitele’s head and torso skills now run as a single bundled Python script in Coding sessions.</p>
            <div class="product-actions">
                <a class="product-button" href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.67" target="_blank" rel="noopener noreferrer">Release v0.67</a>
                <a class="product-button" href="{{ '/turbocode/changelog/' | relative_url }}#release-0-67">Technical changelog</a>
            </div>
        </div>
    </section>

    <section class="product-news-section product-news-section--intro" id="news-0-66">
        <div class="product-news-section__label">
            <p class="product-eyebrow">0.66 · 25 November 2026</p>
        </div>
        <div class="product-news-copy">
            <p>Version 0.66 lets you write your own system prompt. The new <strong>System Prompts</strong> page builds a prompt from blocks (identity, personality, working method, rules, and more) while TurboCode keeps the tool rules and approvals in a part it manages. <strong>Try</strong> runs a prompt in a new chat so you can rate it before using it, and the <strong>System Prompt Builder</strong> skill lets the model interview you and draft one. You can also give the agent its own name and icon.</p>
            <p>Long llama-server conversations now compact themselves before they fill the context, a reply keeps running while you read other chats, and Settings is reorganized into ten panes you can search. TurboCode is now licensed under the GPL v3.</p>
            <div class="product-actions">
                <a class="product-button" href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.66" target="_blank" rel="noopener noreferrer">Release v0.66</a>
                <a class="product-button" href="{{ '/turbocode/changelog/' | relative_url }}#release-0-66">Technical changelog</a>
            </div>
        </div>
    </section>

    <section class="product-news-section product-news-section--intro" id="news-0-65">
        <div class="product-news-section__label">
            <p class="product-eyebrow">0.65 · 12 November 2026</p>
        </div>
        <div class="product-news-copy">
            <p>On first launch, TurboCode now looks for a model server on your Mac or at an address you type for another machine: llama-server, LM Studio, Ollama, vLLM, or Jan. With llama-server it reads the context window and vision support on its own, checks tool calls in the background, and writes the configuration only when you choose <strong>Create and Start</strong>.</p>
            <figure class="product-demo__frame">
                <img src="{{ '/assets/images/turbocode/onboarding-welcome.png' | relative_url }}" loading="lazy" alt="TurboCode welcome sheet: your model, every change reviewable, Coding and Studio.">
                <figcaption>The new welcome sheet. Setup takes about a minute.</figcaption>
            </figure>
            <p>While a model works, you can ask how it is going. The question never reaches the busy model: the on-device model answers in a card above the composer, from the live reasoning and tool calls. Steering messages now reach native models between tool rounds instead of at the end of the turn, and the Transcript has a <strong>Live</strong> view that shows tool calls as they stream.</p>
            <p>Studio gets bundled skills for web pages, printable documents, and slide decks, printed to PDF with the VM’s Chromium. And the app has a calmer look: a terracotta accent, serif titles, and a choice of translucent or solid sidebar.</p>
            <div class="product-actions">
                <a class="product-button" href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.65" target="_blank" rel="noopener noreferrer">Release v0.65</a>
                <a class="product-button" href="{{ '/turbocode/changelog/' | relative_url }}#release-0-65">Technical changelog</a>
            </div>
        </div>
    </section>

    <section class="product-news-section product-news-section--intro" id="news-0-64">
        <div class="product-news-section__label">
            <p class="product-eyebrow">0.64 · 10 November 2026</p>
        </div>
        <div class="product-news-copy">
            <p>Version 0.64 renamed Cowork to Studio and gave it a home: four cards for web pages, data, documents, and your files, plus your most recent artifacts. Everything still runs in a sandboxed Linux VM, and nothing reaches your Mac until you approve it.</p>
            <figure class="product-demo__frame">
                <img src="{{ '/assets/images/turbocode/studio-home.png' | relative_url }}" loading="lazy" alt="TurboCode Studio home with capability cards, the Prassitele connector, and the composer.">
                <figcaption>The Studio home.</figcaption>
            </figure>
            <p>The new Artifacts library collects what each session placed in <code>/out</code>, and the inspector beside the chat opens servers left running in the VM as live pages. Models with vision can look at images inside the VM, so they can check a page they just built. Connectors let one session work with another app on your Mac; Prassitele is the first.</p>
            <div class="product-actions">
                <a class="product-button" href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.64" target="_blank" rel="noopener noreferrer">Release v0.64</a>
                <a class="product-button" href="{{ '/turbocode/changelog/' | relative_url }}#release-0-64">Technical changelog</a>
            </div>
        </div>
    </section>

    <section class="product-news-section product-news-section--intro" id="news-0-61">
        <div class="product-news-section__label">
            <p class="product-eyebrow">0.61 · 20 September 2026</p>
        </div>
        <div class="product-news-copy">
            <p>Version 0.61 introduces AnchorSignal dynamic routing for Apple on-device and local Llama conversations. A small semantic model matches each request to a compact tool category, such as implementation, workspace inspection, search, Git, Xcode, guidance, or conversation. The active profile’s allowlist stays the capability boundary, so routing can only narrow what a profile already permits.</p>
            <p>The composer offers <strong>Profile</strong> and <strong>Auto</strong> modes, with a brief receipt showing the selected package and tool count. To enable it, open <strong>Settings → Agents</strong> and turn on <strong>Dynamic Routing</strong>. The first time, TurboCode downloads and verifies the model; once it is ready, Auto becomes available below the input field. Routing is not offered for DeepSeek and Codex conversations.</p>
            <div class="product-actions">
                <a class="product-button product-button--primary" href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.61" target="_blank" rel="noopener noreferrer">Release v0.61</a>
                <a class="product-button" href="{{ '/turbocode/changelog/' | relative_url }}#release-0-61">Technical changelog</a>
            </div>
        </div>
    </section>

    <section class="product-news-section product-news-section--intro" id="news-0-6">
        <div class="product-news-section__label">
            <p class="product-eyebrow">0.6 · 13 September 2026</p>
        </div>
        <div class="product-news-copy">
            <p>Version 0.6 added opt-in Xcode MCP integration and a bundled headless ACP helper, so TurboCode can run as an external agent in Xcode. Workspace files can be previewed in place and reviewed with line-scoped comments that re-anchor as the document changes. Profiles gained configured workers with up to four running concurrently, a built-in Codex profile, unified <code>SKILL.md</code> handling, and session metrics for context, cache hits, and tokens.</p>
            <figure class="product-demo__frame">
                <img src="{{ '/assets/images/turbocode-0-6-workspace.png' | relative_url }}" width="3064" height="1756" loading="lazy" alt="TurboCode 0.6 showing workspace files, a Markdown preview of the Xcode ACP setup guide, and context, cache hit, and session token statistics.">
                <figcaption>TurboCode 0.6: workspace previews, Xcode ACP setup, and session metrics.</figcaption>
            </figure>
            <div class="product-actions">
                <a class="product-button" href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.6" target="_blank" rel="noopener noreferrer">Release v0.6</a>
                <a class="product-button" href="{{ '/turbocode/changelog/' | relative_url }}#release-0-6-0">Technical changelog</a>
            </div>
        </div>
    </section>
</div>
