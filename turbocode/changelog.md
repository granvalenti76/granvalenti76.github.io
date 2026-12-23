---
title: "TurboCode Changelog"
layout: turbocode
tc_page: changelog
toc:
  - { id: release-0-69, title: "0.69" }
  - { id: release-0-68, title: "0.68" }
  - { id: release-0-67, title: "0.67" }
  - { id: release-0-66, title: "0.66" }
  - { id: release-0-65, title: "0.65" }
  - { id: release-0-64, title: "0.64" }
  - { id: release-0-63, title: "0.63" }
  - { id: release-0-62, title: "0.62" }
  - { id: release-0-61, title: "0.61" }
  - { id: release-0-6-0, title: "0.6.0" }
  - { id: release-0-5-0, title: "0.5.0" }
  - { id: release-0-4-0, title: "0.4.0" }
  - { id: release-0-3-3, title: "0.3.3" }
  - { id: release-0-3-2, title: "0.3.2" }
permalink: /turbocode/changelog/
description: Release notes for TurboCode, a compact, fast agent harness for macOS written in Swift.
---

<section class="changelog-page">
    <header class="changelog-page__header">
        <div class="crumb">turbocode / changelog</div>
        <h1>Changelog</h1>
        <p>What changed in TurboCode, release by release.</p>
    </header>

    <article class="changelog-release" id="release-0-69">
        <header class="changelog-release__header">
            <div>
                <h2>0.69</h2>
                <p>Current release · Released 23 December 2026</p>
            </div>
            <a href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.69" target="_blank" rel="noopener noreferrer">View release on GitHub ↗</a>
        </header>

        <p class="changelog-release__summary">TurboCode 0.69 is about seeing what the model did. Commands appear in the chat while they run, and each turn ends with a receipt of the files it edited and the commands it ran. The inspector shows the session’s environment and starts from the list of changed files, and the composer shows what fills the context.</p>

        <div class="changelog-release__facts">
            <span>Turn receipt</span>
            <span>Live commands</span>
            <span>Environment inspector</span>
            <span>Context breakdown</span>
            <span>Line comments on edits</span>
        </div>

        <section class="changelog-section">
            <h3>Features</h3>
            <ul>
                <li><strong>Turn receipt.</strong> Under the answer you find the files the turn edited, with <strong>Undo</strong> and <strong>Review</strong>, and the commands it ran, with exit code and duration. It covers Bash, Swift Package Manager, and Xcode builds and tests. It comes from the tools rather than from the answer, and is saved with the chat.</li>
                <li><strong>Live commands.</strong> Each command appears in the chat while it runs, with the time elapsed, and takes its result when it finishes. This replaces the generic “Running command” line.</li>
                <li><strong>Your request stays in view.</strong> When your message scrolls off, a bar at the top of the chat shows it with the progress of its task list. Click it to go back to the message.</li>
                <li><strong>Commit button.</strong> <strong>Commit…</strong> under the latest receipt prepares a commit request in the composer, for the files this chat edited or for all uncommitted ones. You read it and send it.</li>
                <li><strong>Line comments in Review Changes.</strong> Annotate the lines of an applied edit, removed ones included, and send your notes to the model with <strong>Send Review</strong>.</li>
                <li><strong>Environment.</strong> The inspector shows the workspace and its path, the Git branch, <code>AGENTS.md</code>, and the session’s connectors, with or without Git. When there is no <code>AGENTS.md</code>, <strong>Create</strong> puts a request to write one in the composer.</li>
                <li><strong>Changes.</strong> The inspector starts from the list of files and opens one diff at a time. <strong>This chat</strong> lists the uncommitted files the chat edited with the edit tools; <strong>Uncommitted</strong> lists them all, including those changed by shell commands. Diff lines wrap by default.</li>
                <li><strong>Context breakdown.</strong> Click <strong>Context</strong> in the composer to see how much goes to tools, conversation, system prompt, and <code>AGENTS.md</code>. <strong>Compact Now</strong> is there for the models that support <code>/compact</code>.</li>
                <li><strong>Codex.</strong> The <strong>Persistent</strong> reasoning effort is available for the models that offer it.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Fixes</h3>
            <ul>
                <li><strong>Codex connection.</strong> Codex connects again when its model list contains a reasoning effort TurboCode does not know. The unknown effort is left out instead of making the whole list unreadable.</li>
                <li><strong>Steering.</strong> An answer steered between two tool calls stays below your message, and the text written before it is kept. Two steering messages in one Codex turn no longer repeat earlier text.</li>
                <li><strong>Saving mid-answer.</strong> Saving while an answer streams, for instance by opening the transcript, no longer records a second, partial copy of it.</li>
                <li><strong>Idle CPU use.</strong> A task list left with a step in progress no longer keeps using the CPU after the turn has ended.</li>
                <li><strong>Prompt cache.</strong> New sessions with the same configuration keep the same prompt prefix, so llama-server no longer recomputes it for each one.</li>
                <li><strong>Prepared requests.</strong> A request placed in the composer is no longer selected as a whole, so the next key adds to it instead of erasing it.</li>
                <li><strong>Folders without Git.</strong> The inspector no longer shows “Changes unavailable” for them.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Good to know</h3>
            <ul>
                <li><strong>Earlier chats.</strong> Chats from earlier versions show only their edits in the receipt, not their commands.</li>
                <li><strong>Inspector.</strong> It is open by default in Coding chats, at a narrow width you can drag wider. Closing it keeps it closed until you reopen it or restart the app.</li>
                <li><strong>Context figures.</strong> The total comes from the provider; the parts are estimates. Codex shows only the total.</li>
                <li><strong>Requirements.</strong> TurboCode needs macOS 27 and Apple silicon.</li>
                <li><strong>First launch.</strong> This build is ad-hoc signed and not notarized. If macOS blocks it, approve it in <strong>System Settings → Privacy &amp; Security</strong>, or right-click the app and choose <strong>Open</strong>.</li>
            </ul>
        </section>

        <p class="changelog-release__footer">See the <a href="https://github.com/granvalenti76/TurboCode/blob/v0.69/CHANGELOG.md" target="_blank" rel="noopener noreferrer">full changelog for v0.69</a> and <a href="https://github.com/granvalenti76/TurboCode/compare/v0.68...v0.69" target="_blank" rel="noopener noreferrer">all changes since v0.68</a>.</p>
    </article>

    <article class="changelog-release" id="release-0-68">
        <header class="changelog-release__header">
            <div>
                <h2>0.68</h2>
                <p>Previous release · Released 18 December 2026</p>
            </div>
            <a href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.68" target="_blank" rel="noopener noreferrer">View release on GitHub ↗</a>
        </header>

        <p class="changelog-release__summary">TurboCode 0.68 runs Claude models through Anthropic’s own Messages API, with effort chosen from the composer. Hosted providers need only a key in Settings: you pick Anthropic and DeepSeek models from your account’s own list. While a model reasons, the chat says what it is considering and how long the turn has taken.</p>

        <div class="changelog-release__facts">
            <span>Anthropic</span>
            <span>Model choice in Settings</span>
            <span>Reasoning captions</span>
            <span>Elapsed turn time</span>
            <span>Tool call recovery</span>
        </div>

        <section class="changelog-section">
            <h3>Features</h3>
            <ul>
                <li><strong>Anthropic.</strong> Add your key under <strong>Settings → Providers</strong> and use Claude in the composer, in built-in and custom profiles, as a delegating model, and in Studio. The built-in entry starts on Claude Haiku 5.5.</li>
                <li><strong>Anthropic model.</strong> Settings lists the models your key can reach, with their effort levels and whether thinking can be turned off. The composer offers those levels, and hides Off for a model that cannot turn thinking off.</li>
                <li><strong>Anthropic context window.</strong> Set it from 50,000 to 200,000 tokens. Automatic compaction, <code>/compact</code>, and the composer’s Context gauge follow it, so a chat can stay below Haiku’s higher-priced tier past 100,000 tokens.</li>
                <li><strong>Live reasoning captions.</strong> While a model reasons, the Apple on-device model describes in one short phrase what it is considering, beside a small animated wave. Captions are never saved or sent to the working model.</li>
                <li><strong>Elapsed time.</strong> A timer beside the live reasoning counts the whole turn, tools included, and keeps counting when you switch chats.</li>
                <li><strong>DeepSeek model.</strong> Settings lists the models your DeepSeek key can reach and writes your choice into <code>models.json</code>.</li>
                <li><strong>Toolbar.</strong> It is now transparent, and chat text fades out beneath its buttons. The delegated task activity button sits with the other inspector controls on the right.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Fixes</h3>
            <ul>
                <li><strong>Malformed tool calls.</strong> A tool call with malformed arguments, such as a missing required field, gets a corrective answer inside the turn, so the model can call again. After two corrections in a row for the same tool, the turn ends as before.</li>
                <li><strong>Continue after a failure.</strong> A turn ended by a tool call failure stays in the saved conversation, so “continue” reaches a model that still knows the request.</li>
                <li><strong>Bash results.</strong> Results are no longer reported as incomplete because of the banner <code>log stream</code> prints before its first record.</li>
                <li><strong>Removed models.</strong> A DeepSeek or Anthropic entry removed from <code>models.json</code> no longer comes back at the next launch.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Good to know</h3>
            <ul>
                <li><strong>Editorial Desk is off by default.</strong> This applies to existing users too, so its toolbar button and file actions are hidden after the update. Turn it back on with <strong>Settings → Editorial Desk → Enable Editorial Desk</strong>. Drafts, sections, and article types are kept.</li>
                <li><strong>Anthropic limits.</strong> The key is stored in the macOS Keychain. Anthropic is not offered as a delegated worker yet.</li>
                <li><strong>Reasoning captions.</strong> They need Apple Intelligence. Without it, or when the on-device model is the one answering, the plain “Reasoning” label stays. Captions refresh at most every 4 seconds, and Reduce Motion stops the animation.</li>
                <li><strong>Restoring a hosted entry.</strong> <code>~/.turbocode/offered-models.json</code> records which built-in hosted entries were already added. Delete an id there to restore its entry at the next launch. The local <code>llama</code> entry is always restored.</li>
                <li><strong>OpenAI settings.</strong> The unused OpenAI key and URL settings are gone; OpenAI is reached through the Codex ChatGPT login.</li>
                <li><strong>First launch.</strong> This build is ad-hoc signed and not notarized. If macOS blocks it, approve it in <strong>System Settings → Privacy &amp; Security</strong>, or right-click the app and choose <strong>Open</strong>.</li>
            </ul>
        </section>

        <p class="changelog-release__footer">See the <a href="https://github.com/granvalenti76/TurboCode/blob/v0.68/CHANGELOG.md" target="_blank" rel="noopener noreferrer">full changelog for v0.68</a> and <a href="https://github.com/granvalenti76/TurboCode/compare/v0.67...v0.68" target="_blank" rel="noopener noreferrer">all changes since v0.67</a>.</p>
    </article>

    <article class="changelog-release" id="release-0-67">
        <header class="changelog-release__header">
            <div>
                <h2>0.67</h2>
                <p>Previous release · Released 29 November 2026</p>
            </div>
            <a href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.67" target="_blank" rel="noopener noreferrer">View release on GitHub ↗</a>
        </header>

        <p class="changelog-release__summary">TurboCode 0.67 shows its plan while it works: a task list above the reply fills in step by step, in Coding and in Studio. Sessions can search the web through your own SearXNG instance or Brave, Bash stops asking approval for ordinary commands inside the workspace, and Prassitele’s sculpting skills run as Python scripts in Coding sessions.</p>

        <div class="changelog-release__facts">
            <span>Task list</span>
            <span>Plan and tasks skills</span>
            <span>Web Search</span>
            <span>Quieter Bash approvals</span>
            <span>Prassitele scripts</span>
        </div>

        <section class="changelog-section">
            <h3>Features</h3>
            <ul>
                <li><strong>Task list.</strong> Before multi-step work the model lays out its steps in a quiet frame above the reply, with one dot per step that fills as each step finishes and a soft pulse on the step in progress. The list updates in place as work is found and is saved with the session. Reduce Motion keeps only the state changes, and every row has a VoiceOver label.</li>
                <li><strong>Everywhere.</strong> The task list is part of every Coding and Studio session, custom profiles and custom system prompts included. Its rule sits right after Identity, in the part of the system prompt that TurboCode manages.</li>
                <li><strong>Plan and tasks skills.</strong> Two built-in skills, <code>plan</code> and <code>tasks</code>, give the model the method behind the list: thinking an unclear request through, splitting work into one to eight checkable steps, and keeping the list current. A user skill with the same name replaces them.</li>
                <li><strong>Suggest a task list.</strong> An opt-in switch under <strong>Settings → Agents → Behavior</strong> asks the Apple on-device model before each message whether the request needs several steps, and if so reminds the working model to use the list. A no, a timeout, or an unavailable on-device model leaves the message unchanged.</li>
                <li><strong>Web Search.</strong> Turned on per session from a chip on the home view or on the Connectors page. It tries your SearXNG instance first and Brave’s LLM Context API when SearXNG is off or fails. Results come back as numbered sources, sized to the model’s context window. Set it up under <strong>Settings → Permissions</strong>, where both providers have a <strong>Verify</strong> button.</li>
                <li><strong>Coding home.</strong> The Coding home view shows the connector switches for the chat about to start, like Studio’s.</li>
                <li><strong>Prassitele scripts.</strong> The <strong>head</strong> and <strong>torso</strong> blockout skills build a whole stage with one bundled Python script in Coding sessions, with no Prassitele checkout or numpy needed. Studio sessions get versions that use only the connector. Both ask before the merge and remesh, which cannot be undone part by part.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Fixes</h3>
            <ul>
                <li><strong>Bash approvals.</strong> Bash no longer asks to “rerun with external filesystem access” for commands that stay inside the workspace, such as <code>ls -la</code>. The approval card now says what was stopped (read, write, or both) and lists paths as “Outside the workspace”.</li>
                <li><strong>Python caches.</strong> Python run through Bash no longer writes bytecode caches into <code>~/Library/Caches</code>.</li>
                <li><strong>Prassitele torso.</strong> Torso commands always pass the x offset; without it the remesh numbers shifted and the torso was fused into a handful of quads.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Good to know</h3>
            <ul>
                <li><strong>Web Search privacy.</strong> Searches run on the Mac, even in Studio, so the Brave key stays in the Keychain and never enters the VM. The model sends only a query and filters, never a URL, and delegated workers never receive the tool. It is off in every new session.</li>
                <li><strong>The <code>task_list</code> tool.</strong> It is added to every non-delegate profile, including custom ones, and is the one tool that an explicit tool selection does not remove. It touches neither the Mac nor the VM.</li>
                <li><strong>Prompt cache.</strong> The system prompt gains the managed Task list area, so cached prompt prefixes are rebuilt once after the update.</li>
                <li><strong>Sessions and settings.</strong> Task lists are an optional field in sessions; the session schema stays at version 1 and older sessions open unchanged. <strong>Suggest a task list</strong> is off by default, and older settings files read it as off.</li>
                <li><strong>Bash sandbox.</strong> Commands run in their own session with <code>/dev/null</code> as standard input, and the sandbox allows writes to a closed list of harmless device nodes such as <code>/dev/tty</code>.</li>
            </ul>
        </section>

        <p class="changelog-release__footer">See the <a href="https://github.com/granvalenti76/TurboCode/blob/v0.67/CHANGELOG.md" target="_blank" rel="noopener noreferrer">full changelog for v0.67</a> and <a href="https://github.com/granvalenti76/TurboCode/compare/v0.66...v0.67" target="_blank" rel="noopener noreferrer">all changes since v0.66</a>.</p>
    </article>

    <article class="changelog-release" id="release-0-66">
        <header class="changelog-release__header">
            <div>
                <h2>0.66</h2>
                <p>Previous release · Released 25 November 2026</p>
            </div>
            <a href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.66" target="_blank" rel="noopener noreferrer">View release on GitHub ↗</a>
        </header>

        <p class="changelog-release__summary">TurboCode 0.66 lets you write your own system prompt, with the model’s help if you like, try it in a chat and rate it, and give the agent its own name. Long local conversations compact themselves, replies keep running while you browse other chats, and Settings is reorganized around what each pane decides. TurboCode is now licensed under the GPL v3.</p>

        <div class="changelog-release__facts">
            <span>System Prompts</span>
            <span>Agent name</span>
            <span>Automatic compaction</span>
            <span>Background replies</span>
            <span>New Settings</span>
        </div>

        <section class="changelog-section">
            <h3>Features</h3>
            <ul>
                <li><strong>System Prompts.</strong> A new page under Configuration. A prompt is built from blocks in fixed areas (identity, personality, communication, working method, user context, rules, examples); the tool rules, approvals, and session details stay in a locked part that TurboCode manages. The editor shows how much of the model’s context each part takes.</li>
                <li><strong>Prompt gallery.</strong> Choose Coding, Studio, or Delegate, and click a prompt to use it for that kind of session. The prompt in use has a ring, and the TurboCode default is always there to go back to. <strong>New Prompt</strong> can start from the default, from a blank prompt, or from a Markdown file in which each <code>##</code> heading becomes a block.</li>
                <li><strong>Try and rate.</strong> <strong>Try</strong> opens a new chat that runs a saved prompt while the profile keeps its own. A banner above the chat offers <strong>Rate…</strong> (five stars, quick reasons, a note) and <strong>Use This Prompt</strong>. Ratings belong to the version they were given to, and each card shows the current version’s average.</li>
                <li><strong>System Prompt Builder.</strong> A skill turned on per Coding session under <strong>Connectors → Skills</strong>. The model interviews you about the prompt’s purpose, shows a draft area by area, and saves it to the library once you approve. It never overwrites a prompt or puts one in use by itself.</li>
                <li><strong>Agent name.</strong> Name the agent and give it a sidebar icon under <strong>Settings → General → Agent</strong>. The model introduces itself by that name; the app is still TurboCode.</li>
                <li><strong>Automatic compaction.</strong> A llama-server conversation is compacted before a send once the previous turn filled more than a set share of the context: 80% by default, adjustable or off under <strong>Settings → Agents → Context</strong>. Compaction, automatic or <code>/compact</code>, keeps the first request whole, the newest exchanges, and a one-line receipt for each completed tool call.</li>
                <li><strong>Background replies.</strong> A reply keeps running while you open other chats; they open read-only until it finishes. A dot in the sidebar marks the chat that is working or has an unread reply, and a notification arrives when a reply finishes while TurboCode is in the background. <strong>New Chat</strong> during a reply asks before stopping it.</li>
                <li><strong>New Settings.</strong> Ten panes in five groups (TurboCode, Intelligence, Agents, Workspaces, Trust), each opening with what it decides, plus search across every control.</li>
                <li><strong>Server reasoning levels.</strong> Reasoning levels declared by llama-server’s <code>/props</code> are offered by their own names, such as <strong>Minimal</strong> or <strong>Max</strong>, and the composer shows the level actually sent.</li>
                <li><strong>Local Server settings.</strong> <strong>Settings → Providers → Local Server</strong> points the local model at another running server without editing <code>models.json</code>. <code>mlx_vlm.server</code> is recognized with its loaded model and image support, and the streamed thinking of <code>mlx_lm.server</code> is now shown.</li>
                <li><strong>Line edits in Studio.</strong> <code>vm_file</code> can replace a range of lines (<code>replace_lines</code>) instead of rewriting a whole file, and refuses an edit made against a stale read.</li>
                <li><strong>Studio in Profiles.</strong> Profiles show Studio’s tools and skills next to Coding’s, and a profile override can turn off Studio’s optional tools.</li>
                <li><strong>About TurboCode.</strong> The model can answer questions about TurboCode itself, keeps casual conversation casual, and in Studio follows guidance for unattended research and citing web sources.</li>
                <li><strong>llama-server guide and script.</strong> <code>LLAMA_SERVER.md</code> explains what TurboCode reads from llama-server and which flags it expects, and <code>Scripts/turbocode-llama-server.sh</code> is a configurable launcher. See <a href="{{ '/turbocode/docs/' | relative_url }}#local-server">Local LLM server</a>.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Fixes</h3>
            <ul>
                <li><strong>Studio VM boot.</strong> Studio VMs no longer fail to start after the app quits with the VM running; the writable layer is formatted with a journal.</li>
                <li><strong>Studio VM errors.</strong> VM errors name the failing step instead of showing an opaque gRPC error, and a stopped command is no longer reported as a timeout.</li>
                <li><strong>Studio VM lifecycle.</strong> Start, stop, reset, and commands run one at a time, and a cancelled command is killed in the VM instead of running to its timeout.</li>
                <li><strong>Studio tool order.</strong> Tool calls of one Studio reply no longer overlap, so a command can’t start before the file it runs has been written.</li>
                <li><strong>Studio write loops.</strong> A <code>vm_file</code> call without a path asks for one instead of acting on the session folder, and the tool no longer lets a model rewrite the same file over and over in one turn.</li>
                <li><strong>Connector calls.</strong> A local model that sent a connector’s tool name as the operation now reaches the tool.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Good to know</h3>
            <ul>
                <li><strong>License.</strong> TurboCode is licensed under the GNU General Public License v3.0 (GPL-3.0-only) instead of MIT. Third-party components keep their own licenses, listed in <code>THIRD_PARTY_NOTICES.md</code>.</li>
                <li><strong>Prompt cache.</strong> With the default prompt and the default name, the system prompt is unchanged, so cached prefixes stay valid. A custom prompt or name changes the prompt and rebuilds the session once.</li>
                <li><strong>Where prompts live.</strong> Saved prompts, profile assignments, ratings, and the agent’s identity are stored in <code>~/.turbocode/prompts/</code>. A chat opened with <strong>Try</strong> stores the prompt it is trying; other sessions keep their exact file format.</li>
                <li><strong>Tools page removed.</strong> What it showed is covered by Profiles and Settings, and Command-3 is free.</li>
                <li><strong>Project terminal.</strong> Now an opt-in setting under <strong>Settings → General → Workbench</strong>, off by default.</li>
                <li><strong>Sidebar.</strong> Both sidebar domains show five chats per step before <strong>Show More</strong>.</li>
                <li><strong>Configuration.</strong> Agent tuning gains an optional automatic compaction threshold; older configuration files read as the default.</li>
            </ul>
        </section>

        <p class="changelog-release__footer">See the <a href="https://github.com/granvalenti76/TurboCode/blob/v0.66/CHANGELOG.md" target="_blank" rel="noopener noreferrer">full changelog for v0.66</a> and <a href="https://github.com/granvalenti76/TurboCode/compare/v0.65...v0.66" target="_blank" rel="noopener noreferrer">all changes since v0.65</a>.</p>
    </article>

    <article class="changelog-release" id="release-0-65">
        <header class="changelog-release__header">
            <div>
                <h2>0.65</h2>
                <p>Previous release · Released 12 November 2026</p>
            </div>
            <a href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.65" target="_blank" rel="noopener noreferrer">View release on GitHub ↗</a>
        </header>

        <p class="changelog-release__summary">TurboCode 0.65 sets itself up on first launch, lets you follow and steer a working model without interrupting it, gives Studio bundled skills for pages, documents, and decks, and introduces a calmer visual language.</p>

        <div class="changelog-release__facts">
            <span>First-launch setup</span>
            <span>Progress answers</span>
            <span>Steering between tool rounds</span>
            <span>Studio skills</span>
            <span>Terracotta accent</span>
        </div>

        <section class="changelog-section">
            <h3>Features</h3>
            <ul>
                <li><strong>First-launch setup.</strong> TurboCode looks for a model server on the Mac (llama-server, LM Studio, Ollama, vLLM, Jan) or at an address you type for another machine. It reads the context window and vision support from llama-server, checks tool calls in the background, and writes <code>~/.turbocode/models.json</code> only when you choose <strong>Create and Start</strong>. Other servers ask for a context window.</li>
                <li><strong>Ask how it’s going.</strong> A short progress question asked while a model is busy no longer reaches that model. The on-device model answers it in a card above the composer from the live reasoning, text, and tool calls. Anything uncertain is queued as steering, and the card offers <strong>Send to Model</strong>.</li>
                <li><strong>Steering between tool rounds.</strong> Steering sent during a turn now reaches native models between tool rounds instead of waiting for the turn to end. <strong>Send Now</strong> still interrupts. Codex and the on-device model keep end-of-turn delivery.</li>
                <li><strong>Live Transcript.</strong> The Transcript sheet has a <strong>Live</strong> view that shows tool calls while they stream, with their arguments split into fields, a warning after three identical calls in a row, and a <strong>Stop Turn</strong> button.</li>
                <li><strong>Current date.</strong> The model is told the date in the first message of a conversation and again when the day changes.</li>
                <li><strong>Studio skills.</strong> Three bundled skills, loaded only when needed: <code>studio-web-design</code> for pages and HTML reports, <code>studio-documents</code> for printable documents, and <code>studio-presentations</code> for slide decks. Documents and decks are written as HTML and printed to PDF with the VM’s Chromium. A user skill with the same name replaces the bundled one.</li>
                <li><strong>Studio prompt principles.</strong> Work from what was observed, answer in the chat when that is enough, and look at a deliverable before calling it finished.</li>
                <li><strong>Artifacts library.</strong> One card per session, with the main file as thumbnail and every other file in the detail view. HTML artifacts are rendered for their thumbnails, so dark pages and single-page apps no longer appear blank.</li>
                <li><strong>Composer.</strong> Coding names the active workspace beside the branch, or offers <strong>Choose workspace…</strong>. In Studio, <strong>Share a folder</strong> moved into the composer, and <strong>Review &amp; Export</strong> appears as a tinted button only while files are waiting.</li>
                <li><strong>New visual language.</strong> A terracotta accent, serif display titles, shared surfaces for canvas, composer, and cards, and a choice between a translucent and a solid sidebar in <strong>Settings → General → Appearance</strong>.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Fixes</h3>
            <ul>
                <li><strong>Fast switching.</strong> Switching conversations quickly could save one conversation with another’s blocks. Context changes now run one at a time.</li>
                <li><strong>Refused sends.</strong> A send refused by the runtime is reported, and the text returns to the composer instead of vanishing.</li>
                <li><strong>Double steering.</strong> Pressing Return twice while steering was being submitted no longer queues the same message twice.</li>
                <li><strong>Unknown workers.</strong> A delegation to an unknown worker returns a readable refusal listing the valid workers, instead of ending the turn and possibly printing the coordinator’s prompt.</li>
                <li><strong>Menus.</strong> The app no longer shows two <strong>View</strong> menus, and the Artifacts library refreshes on its own after an export review.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Good to know</h3>
            <ul>
                <li><strong>Configuration.</strong> <code>models.json</code> is no longer written with a default entry on first launch, and an existing file is never overwritten. See <a href="{{ '/turbocode/docs/' | relative_url }}#first-launch">First launch</a>.</li>
                <li><strong>Prompt cache.</strong> The date note is added only to the model-facing text of a user message, so the system prompt and its cached prefix are unchanged.</li>
                <li><strong>Accent colour.</strong> An accent colour chosen in System Settings still takes precedence.</li>
            </ul>
        </section>

        <p class="changelog-release__footer">See the <a href="https://github.com/granvalenti76/TurboCode/blob/v0.65/CHANGELOG.md" target="_blank" rel="noopener noreferrer">full changelog for v0.65</a> and <a href="https://github.com/granvalenti76/TurboCode/compare/v0.64...v0.65" target="_blank" rel="noopener noreferrer">all changes since v0.64</a>.</p>
    </article>

    <article class="changelog-release" id="release-0-64">
        <header class="changelog-release__header">
            <div>
                <h2>0.64</h2>
                <p>Previous release · Released 10 November 2026</p>
            </div>
            <a href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.64" target="_blank" rel="noopener noreferrer">View release on GitHub ↗</a>
        </header>

        <p class="changelog-release__summary">TurboCode 0.64 turns Cowork into Studio: a home view that says what the mode is for, an Artifacts library with live previews of servers running in the VM, image viewing inside the VM, and built-in connectors that let one session work with another app on the Mac.</p>

        <div class="changelog-release__facts">
            <span>Cowork → Studio</span>
            <span>Artifacts library</span>
            <span>Live previews</span>
            <span><code>vm_view_image</code></span>
            <span>Connectors</span>
        </div>

        <section class="changelog-section">
            <h3>Features</h3>
            <ul>
                <li><strong>Studio.</strong> Cowork is now called Studio in the sidebar switch, Settings, the composer badge, error messages, and the documentation. Existing sessions open unchanged.</li>
                <li><strong>Studio home.</strong> A new Studio session opens on a home view with four capability cards and up to three recent artifacts. A card writes a starter into the composer without replacing what you typed, and an artifact opens the session that made it. The home view never starts the VM.</li>
                <li><strong>Vision inside the VM.</strong> Studio models with vision can look at images inside the VM with <code>vm_view_image</code>, such as a screenshot they rendered or a picture they downloaded. PNG, JPEG, GIF, and WebP files up to 10 MB are accepted.</li>
                <li><strong>Artifacts library.</strong> A sidebar item opens a grid of the files each session placed in <code>/out</code>, with thumbnails and a full-size preview. A toolbar button shows the active session’s artifacts in the inspector beside the chat. Copying to the Mac still goes through Review &amp; Export.</li>
                <li><strong>Live previews.</strong> Servers the agent left running in the VM appear as a live page in the inspector. A server must listen on <code>0.0.0.0</code> on a port from 1024 up to be reachable from the Mac. Opening the inspector never boots or restarts the VM.</li>
                <li><strong>Connectors.</strong> A connector lets a session use another app’s own MCP operations on <code>127.0.0.1</code>. It is enabled per session from the new <strong>Connectors</strong> page or the Studio home, and is off by default.</li>
                <li><strong>Prassitele.</strong> The first connector. Its images reach models with vision, and it offers the <code>prassitele-sculpting</code> skill.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Fixes</h3>
            <ul>
                <li><strong>Servers in Studio.</strong> The Studio prompt no longer tells the model to stop every server it starts; it points you to the Artifacts panel and keeps pages worth saving in <code>/out</code>.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Good to know</h3>
            <ul>
                <li><strong>Consent.</strong> Enabling a connector for a session is the consent for its calls. Delegated workers and Codex never receive connectors. Safari keeps its global switch and stays Coding-only.</li>
                <li><strong>Names.</strong> Settings keys, the <code>~/.turbocode/cowork/</code> folder, and the <code>vm_*</code> tool names keep the Cowork name; renaming them would need a session migration.</li>
            </ul>
        </section>

        <p class="changelog-release__footer">See the <a href="https://github.com/granvalenti76/TurboCode/blob/v0.64/CHANGELOG.md" target="_blank" rel="noopener noreferrer">full changelog for v0.64</a> and <a href="https://github.com/granvalenti76/TurboCode/compare/v0.63...v0.64" target="_blank" rel="noopener noreferrer">all changes since v0.63</a>.</p>
    </article>

    <article class="changelog-release" id="release-0-63">
        <header class="changelog-release__header">
            <div>
                <h2>0.63</h2>
                <p>Previous release · Released 8 November 2026</p>
            </div>
            <a href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.63" target="_blank" rel="noopener noreferrer">View release on GitHub ↗</a>
        </header>

        <p class="changelog-release__summary">TurboCode 0.63 lets local models see images dropped on the main view. It also removes the time limits that interrupted slow local models, and hardens how sessions are saved, restored, and recovered.</p>

        <div class="changelog-release__facts">
            <span>Image input</span>
            <span>No request time limits</span>
            <span>Session recovery</span>
            <span><code>supportsVision</code></span>
        </div>

        <section class="changelog-section">
            <h3>Features</h3>
            <ul>
                <li><strong>Image input.</strong> Drop PNG, JPEG, HEIC, WebP, GIF, or TIFF files on the main view to add thumbnails to the composer, up to four images of at most 20 MB each, for Llama-server and Apple on-device models. Sent images appear as thumbnails in the conversation.</li>
                <li><strong>Images in Cowork.</strong> Image input also works in Cowork sessions. The image reaches only the model and is never copied into the VM.</li>
                <li><strong>Vision detection.</strong> When the active model has no vision support, a brief notice is shown and the image is not added. Support is read from the new <code>supportsVision</code> key in <code>models.json</code> or, when the key is absent, from the running llama-server. Other backends do not accept images.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Fixes</h3>
            <ul>
                <li><strong>No more request timeouts.</strong> Model requests have no time limit, so slow local models no longer fail with “The request timed out.” The 300-second limit on delegated and powerful-model workers is gone too. Stop still cancels everything at once.</li>
                <li><strong>Unreadable sessions.</strong> One unreadable session file no longer empties the sidebar. Unreadable files are reported and never moved or rewritten, and an undecodable provider transcript no longer makes a conversation impossible to open.</li>
                <li><strong>Saves and threads.</strong> Switching threads during a save can no longer write one conversation’s content into another’s file, and a background result arriving during a title, pin, or rename update is no longer lost.</li>
                <li><strong>Newer session files.</strong> Sessions written by a newer TurboCode are no longer rewritten with data loss; they are treated as unreadable and protected from writes.</li>
                <li><strong>Deleting the active chat.</strong> The next chat in the same mode opens, skipping archived chats, so the sidebar no longer flips between Coding and Cowork.</li>
                <li><strong>Steering requests.</strong> Requests stay with their own conversation instead of following you into a new session, and resuming a failed or left-over request now sends it. Requests already copied into a session must be removed by hand.</li>
                <li><strong>Interrupted turns.</strong> Interrupting a turn no longer leaves tool calls without output, which OpenAI-compatible servers rejected on the next request.</li>
                <li><strong>Cowork sessions.</strong> The provider session is no longer rebuilt on every send, which added latency and cleared the composer’s context statistics.</li>
                <li><strong>Large patches.</strong> A large patch can no longer hang an edit once its output fills the pipe buffer.</li>
                <li><strong>Streaming tool calls.</strong> Servers that repeat tool-call ids and names in every stream chunk no longer produce corrupted values such as <code>call_xcall_x</code>.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Good to know</h3>
            <ul>
                <li><strong>Image privacy.</strong> Image bytes are never written to disk. Stored sessions keep only an <code>[Image: name]</code> marker, and a rebuilt session replaces earlier images with a text placeholder.</li>
                <li><strong>Configuration.</strong> <code>models.json</code> gains an optional <code>supportsVision</code> key. Existing files keep working unchanged; see <a href="{{ '/turbocode/docs/' | relative_url }}#vision">Enable image input</a>.</li>
                <li><strong>Requirements.</strong> macOS 27.</li>
            </ul>
        </section>

        <p class="changelog-release__footer">See the <a href="https://github.com/granvalenti76/TurboCode/blob/v0.63/CHANGELOG.md" target="_blank" rel="noopener noreferrer">full changelog for v0.63</a> and <a href="https://github.com/granvalenti76/TurboCode/compare/v0.62...v0.63" target="_blank" rel="noopener noreferrer">all changes since v0.62</a>.</p>
    </article>

    <article class="changelog-release" id="release-0-62">
        <header class="changelog-release__header">
            <div>
                <h2>0.62</h2>
                <p>Previous release · Released 11 October 2026</p>
            </div>
            <a href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.62" target="_blank" rel="noopener noreferrer">View release on GitHub ↗</a>
        </header>

        <p class="changelog-release__summary">TurboCode 0.62 introduces Cowork, a multi-purpose mode that runs builds, scripts, documents, and web artifacts inside an isolated Linux virtual machine. Coding remains unchanged: Cowork is a peer mode, activated once from Settings, and its results reach the Mac only through a reviewed export.</p>

        <div class="changelog-release__facts">
            <span>Cowork</span>
            <span>Linux VM</span>
            <span>Review &amp; Export</span>
            <span>Apple Containerization</span>
        </div>

        <section class="changelog-section">
            <h3>Features</h3>
            <ul>
                <li><strong>Cowork VM.</strong> One persistent Debian 12 VM managed through Apple Containerization 0.49.0, with Node.js 24, Python 3.11, headless Chromium, and common command-line tools. The guest boots in about 0.4 seconds.</li>
                <li><strong>Cowork settings.</strong> Under Settings → Cowork, enable Cowork, install and verify the pinned guest with staged, cancellable progress, choose processors, memory, and network access, reset the VM, and remove Cowork. The first install downloads about 760 MB and requires Apple silicon and about 2.2 GB of free space.</li>
                <li><strong>Coding | Cowork switch.</strong> A sidebar switch selects the mode. Sessions are created in the selected mode, lists never mix modes, and each session keeps its mode.</li>
                <li><strong>Shared folders.</strong> Each session can share a folder from the toolbar, mounted read-only at <code>/work</code>.</li>
                <li><strong>VM tools.</strong> <code>vm_exec</code>, <code>vm_file</code>, and <code>vm_export</code>. Cowork sessions receive only these tools plus the product guide and Markdown skills, and work with the on-device, Llama, and DeepSeek profiles.</li>
                <li><strong>Review &amp; Export.</strong> A per-file review of the session's <code>/out</code> folder with Skip, Replace, and Keep Both decisions, text diffs for conflicts, and a composer shortcut that appears when deliverables are waiting.</li>
                <li><strong>Diffs in the chat.</strong> Cowork file writes appear with the existing diff widget, without Undo or Git actions. The built-in product guide gains a Cowork page.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Safety</h3>
            <ul>
                <li><strong>No Mac shell fallback.</strong> Cowork commands never run on the Mac. Codex, which executes on the Mac, is not available in Cowork sessions.</li>
                <li><strong>Limited visibility.</strong> The VM sees only the shared folder (read-only) and its own outbox; sharing the disk root or home folder is refused.</li>
                <li><strong>Verified exports.</strong> Every file is re-verified before copying, symbolic links are never followed, build folders are excluded, files changed after review are reported, execute permission is stripped, and the macOS quarantine attribute is set.</li>
                <li><strong>Pinned guest.</strong> The guest kernel, image, and init filesystem are pinned by digest, and the kernel is verified by SHA-256 before installation.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Other updates</h3>
            <ul>
                <li><strong>Virtualization entitlement.</strong> The app target adds <code>com.apple.security.virtualization</code> and links <code>apple/containerization</code> pinned to exactly 0.49.0. The ACP helper does not link Containerization.</li>
                <li><strong>Session format.</strong> Session files gain optional <code>domain</code> and <code>coworkFolder</code> keys, and diff receipts gain an optional <code>location</code>. Older sessions decode unchanged.</li>
                <li><strong>Guest image.</strong> Built and published by <a href="https://github.com/granvalenti76/TurboCode-Cowork-Image/releases/tag/v0.62.0" target="_blank" rel="noopener noreferrer">TurboCode-Cowork-Image v0.62.0</a>.</li>
            </ul>
        </section>

        <p class="changelog-release__footer">See the <a href="https://github.com/granvalenti76/TurboCode/blob/v0.62/CHANGELOG.md" target="_blank" rel="noopener noreferrer">full changelog for v0.62</a> and <a href="https://github.com/granvalenti76/TurboCode/compare/v0.61...v0.62" target="_blank" rel="noopener noreferrer">all changes since v0.61</a>.</p>
    </article>

    <article class="changelog-release" id="release-0-61">
        <header class="changelog-release__header">
            <div>
                <h2>0.61</h2>
                <p>Previous release · Released 20 September 2026</p>
            </div>
            <a href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.61" target="_blank" rel="noopener noreferrer">View release on GitHub ↗</a>
        </header>

        <p class="changelog-release__summary">TurboCode 0.61 introduces AnchorSignal dynamic routing for local models. A small on-device semantic model selects a bounded tool package for each request, while profile permissions stay authoritative and sessions are not rebuilt when the selected tools remain unchanged.</p>

        <div class="changelog-release__facts">
            <span>Dynamic routing</span>
            <span>AnchorSignal</span>
            <span>Tool packages</span>
            <span>ACP fixes</span>
        </div>

        <section class="changelog-section">
            <h3>Features</h3>
            <ul>
                <li><strong>AnchorSignal semantic routing.</strong> Available for Apple on-device and supported local Llama conversations. Requests are matched against compact tool categories by cosine similarity, with a minimum similarity of <code>0.772</code> and the active profile's allowlist retained as the capability boundary.</li>
                <li><strong>Profile and Auto modes.</strong> The composer can select tools by profile or automatically. A compact, transient routing receipt reports the selected package and tool count; detailed status is available from the adjacent package control.</li>
                <li><strong>Bounded tool packages.</strong> Implementation, workspace inspection, search, Git, Xcode, guidance, and conversation. The Conversation package can list the workspace and read or edit files when the active profile permits it.</li>
                <li><strong>Dynamic Routing settings.</strong> Under Settings → Agents, TurboCode downloads the pinned AnchorSignal model archive, verifies its size and SHA-256 digest, installs it atomically, and prepares the device specialization through CoreAI's managed model cache.</li>
                <li><strong>Readiness gating.</strong> Auto routing becomes available only after the model files and CoreAI specialization pass validation, including a real embedding smoke test.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Fixes</h3>
            <ul>
                <li><strong>ACP client MCP.</strong> Standard environment entries are parsed correctly, failed setup cannot leave child processes running, slow requests do not block unrelated responses, and provider or permission work cannot outlive session shutdown.</li>
                <li><strong>Composer layout.</strong> Switching providers keeps the layout stable, and dynamic routing controls are hidden with a short native transition for unsupported DeepSeek and Codex conversations.</li>
                <li><strong>Routing UI.</strong> Removed the permanent AnchorSignal inspector and obsolete Metal animation, which made the short routing step visually dominant.</li>
                <li><strong>Routing diagnostics.</strong> Standardized on cosine similarity and kept the visible fallback threshold synchronized with the configured value.</li>
            </ul>
        </section>

        <p class="changelog-release__footer">See the <a href="https://github.com/granvalenti76/TurboCode/blob/v0.61/CHANGELOG.md" target="_blank" rel="noopener noreferrer">full changelog for v0.61</a> and <a href="https://github.com/granvalenti76/TurboCode/compare/v0.6...v0.61" target="_blank" rel="noopener noreferrer">all changes since v0.6</a>.</p>
    </article>

    <article class="changelog-release" id="release-0-6-0">
        <header class="changelog-release__header">
            <div>
                <h2>0.6.0</h2>
                <p>Previous release · Released 13 September 2026</p>
            </div>
            <a href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.6" target="_blank" rel="noopener noreferrer">View release on GitHub ↗</a>
        </header>

        <p class="changelog-release__summary">TurboCode 0.6 adds Xcode MCP and ACP integration, richer workspace inspection and review, clearer profile routing, and stronger lifecycle and safety boundaries across native and headless sessions.</p>

        <div class="changelog-release__facts">
            <span>Xcode MCP</span>
            <span>ACP integration</span>
            <span>Workspace file review</span>
            <span>Session metrics</span>
        </div>

        <section class="changelog-section">
            <h3>Workspace preview</h3>
            <figure class="product-demo__frame">
                <img src="{{ '/assets/images/turbocode-0-6-workspace.png' | relative_url }}" width="3064" height="1756" loading="lazy" alt="TurboCode 0.6 showing workspace files, a Markdown preview of the Xcode ACP setup guide, and context, cache hit, and session token statistics.">
                <figcaption>TurboCode 0.6: workspace file previews, Xcode ACP setup, and session metrics in the composer.</figcaption>
            </figure>
        </section>

        <section class="changelog-section">
            <h3>Features</h3>
            <ul>
                <li><strong>Built-in Codex profile.</strong> Explicit profile tool overrides control the tools available to Codex. Capabilities come from its bridge, and server sessions rebuild when the selected tools change.</li>
                <li><strong>Configured profile workers.</strong> Native and Codex delegation supports worker destinations, role guidance, independent capacity, and up to four concurrent workers.</li>
                <li><strong>Xcode MCP.</strong> Opt-in integration adds stdio JSON-RPC transport, paginated tool discovery, rich tool results, and an <code>xcode_mcp</code> gateway for Foundation Models and Codex sessions.</li>
                <li><strong>ACP integration.</strong> The bundled headless <code>turbocode-acp</code> helper supports initialization, sessions, prompts, updates, cancellation, and negotiated permissions through the shared runtime.</li>
                <li><strong>Client MCP servers.</strong> ACP sessions can discover and route tools from client MCP servers within each session, while the host runtime retains ownership of approvals and providers.</li>
                <li><strong>Unified Skills.</strong> <code>SKILL.md</code> selection is consistent across prompts, tools, slash activation, and Codex handoffs. On-demand MCP integrations retain their separate catalog.</li>
                <li><strong>Native translucent sidebar.</strong> The sidebar blends with the desktop while preserving native activation, appearance, and accessibility behavior.</li>
                <li><strong>Workspace previews.</strong> Markdown and source files can be previewed in place with bounded partial reads, persistent selection, Swift syntax highlighting, and compact Editorial Desk identity markers.</li>
                <li><strong>Workspace file review.</strong> Add line-scoped comments that re-anchor as a document changes, with prompts in the document's language and review comments kept separate from Git diff comments.</li>
                <li><strong>Composer controls and session metrics.</strong> Choose profiles and reasoning settings for each destination, and inspect session-scoped <code>Context</code>, <code>Cache hit</code>, and <code>Session tokens</code> statistics with optional persistence.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Fixes</h3>
            <ul>
                <li><strong>Bash approvals.</strong> Filesystem denials are detected even when hidden by redirects, truncated output, or a successful final shell command. Approval retries rerun the complete command after cleaning up process groups and inherited child processes.</li>
                <li><strong>ACP session lifecycle.</strong> Each session retains one provider runtime, rebuilds it only when the selected model changes, and serializes persistent stdio input to improve lifecycle handling and model caching.</li>
                <li><strong>ACP permissions and cancellation.</strong> Rejected permission requests prevent execution, and cancelled tool updates remain valid ACP states.</li>
                <li><strong>Interrupted transcripts.</strong> Stopping an interrupted turn no longer duplicates transcript content: profile-owned instructions are excluded from the portable history delta.</li>
                <li><strong>Plugin guidance.</strong> Model-facing instructions now point to the installed SDK package and its actual examples.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Other updates</h3>
            <ul>
                <li><strong>Shared prompt guidance.</strong> Refined role, collaboration, follow-through, and delegation instructions. Llama profiles search through Bash with <code>rg</code>, while profiles with the dedicated search capability continue to use it directly.</li>
                <li><strong>Project integration.</strong> Updated Xcode metadata, package integration, ACP helper setup, bundle configuration, and external model configuration guidance for the new integrations.</li>
                <li><strong>Public project boundary.</strong> Documented the separation between the public <code>dev</code> branch and the private commercial CyberDeck package, including its intentional public teaser.</li>
            </ul>
        </section>

        <p class="changelog-release__footer">See the <a href="https://github.com/granvalenti76/TurboCode/blob/v0.6/CHANGELOG.md" target="_blank" rel="noopener noreferrer">full changelog for v0.6</a> and <a href="https://github.com/granvalenti76/TurboCode/compare/v0.5...v0.6" target="_blank" rel="noopener noreferrer">all changes since v0.5</a>.</p>
    </article>

    <article class="changelog-release" id="release-0-5-0">
        <header class="changelog-release__header">
            <div>
                <h2>0.5.0</h2>
                <p>Previous release · Prerelease · Released 6 September 2026</p>
            </div>
            <a href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.5" target="_blank" rel="noopener noreferrer">View release on GitHub ↗</a>
        </header>

        <p class="changelog-release__summary">TurboCode 0.5 is a prerelease focused on controllable agent collaboration, profile-driven workers, and a more reviewable runtime workflow for Swift and SwiftUI development on macOS.</p>

        <div class="changelog-release__facts">
            <span>Agent collaboration</span>
            <span>Worker pools</span>
            <span>Codex profiles</span>
            <span>First-launch onboarding</span>
        </div>

        <section class="changelog-section">
            <h3>Highlights</h3>
            <ul>
                <li><strong>Runtime steering.</strong> Queue corrections while a turn is running, with explicit Codex turn and steer support for more responsive intervention.</li>
                <li><strong>Asynchronous delegation.</strong> Delegate work to worker pools and track concurrent activity without losing visibility into the overall session.</li>
                <li><strong>Explicit worker routing.</strong> Route work through <code>worker_id</code> and worker role descriptions, with busy-worker protection to avoid conflicting assignments.</li>
                <li><strong>Codex profiles.</strong> Profiles can provide worker-specific tool overrides, making the capabilities of each collaborating agent explicit.</li>
                <li><strong>Transcript projection.</strong> Transcript context projection is improved, with reversible exclusions for tool exchanges when a worker needs a more focused context.</li>
                <li><strong>Typed runtime receipts.</strong> Native and Codex runtimes now use executor-neutral streaming and typed tool receipts, giving the UI a more consistent view of progress and results.</li>
                <li><strong>Custom Profiles / Agent Team.</strong> The workspace for composing custom profiles and agent teams has been refined for collaborative workflows.</li>
                <li><strong>TypeScript onboarding.</strong> Plugin examples and SDK onboarding now cover more of the path from a first extension to a usable tool.</li>
                <li><strong>Additive first launch.</strong> TurboCode creates the local <code>~/.turbocode/</code> layout on first launch while preserving existing configuration and model endpoints during onboarding and migration.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Onboarding</h3>
            <ul>
                <li><strong>Local configuration.</strong> The first-launch layout includes <code>models.json</code>, <code>config.json</code>, and <code>profiles.json</code>, along with sessions, diagnostics, built-in Skills, TypeScript plugins and SDK files, a repository-map cache, and official and user documentation.</li>
                <li><strong>Migration safety.</strong> Existing user configuration and model endpoints are preserved when the new local layout is created or migrated.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Verification</h3>
            <ul>
                <li><strong>Bootstrap tests.</strong> <code>FirstLaunchBootstrapTests</code> passed 9/9 checks.</li>
                <li><strong>Repository hygiene.</strong> <code>git diff --check</code> passed, and the <code>dev</code> branch was merged from the existing 0.4 baseline.</li>
                <li><strong>Prerelease note.</strong> Real-provider interactive validation remains a release-gate task for the prerelease.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Demo</h3>
            <figure class="product-demo__frame">
                <video controls playsinline preload="metadata" poster="{{ '/assets/images/turbocode-demo-poster.jpg' | relative_url }}" aria-label="TurboCode 0.5 demo">
                    <source src="{{ '/assets/video/turbocode-0-5-demo.mp4' | relative_url }}" type="video/mp4">
                    Your browser does not support embedded video.
                </video>
                <figcaption>TurboCode 0.5 prerelease demo, attached to the GitHub release.</figcaption>
            </figure>
        </section>
    </article>

    <article class="changelog-release" id="release-0-4-0">
        <header class="changelog-release__header">
            <div>
                <h2>0.4.0</h2>
                <p>Previous release · Released 30 August 2026</p>
            </div>
            <a href="https://github.com/granvalenti76/TurboCode/blob/main/CHANGELOG.md" target="_blank" rel="noopener noreferrer">View full changelog on GitHub ↗</a>
        </header>

        <p class="changelog-release__summary">TurboCode 0.4 turns the application into a broader native agent harness, with a shared runtime, controlled TypeScript extensions, a more direct workspace and Git workflow, and new native macOS surfaces for managing work.</p>

        <div class="changelog-release__facts">
            <span>Shared runtime</span>
            <span>TypeScript plugins</span>
            <span>Editorial Desk</span>
            <span>Transcript export</span>
        </div>

        <section class="changelog-section">
            <h3>Highlights</h3>
            <ul>
                <li><strong>Shared runtime.</strong> Native and Codex sessions now share the same lifecycle for turns, tools, approvals, cancellation, persistence, and completion.</li>
                <li><strong>Workspace safety.</strong> File operations outside the active workspace show the exact operation and wait for explicit user approval.</li>
                <li><strong>TypeScript plugins.</strong> The new <code>@granvalenti/turbocode-sdk</code> supports typed tools, custom widgets, automatic discovery, profile activation, <code>/reload</code>, timeouts, cancellation, and crash recovery.</li>
                <li><strong>Editorial Desk.</strong> Drafts can be written, reviewed with sources and editorial findings, and published to the workspace in a controlled way.</li>
                <li><strong>Transcript sharing.</strong> A transcript can be sent to Notes or saved as JSON; multiple transcripts can be exported as a ZIP.</li>
                <li><strong>More native workflows.</strong> Workspace and chat management now includes immediate deletion, compact swipe actions, automatic conversation titles, and improved toolbar and sidebar presentation.</li>
            </ul>
        </section>
    </article>

    <article class="changelog-release" id="release-0-3-3">
        <header class="changelog-release__header">
            <div>
                <h2>0.3.3</h2>
                <p>Previous release · Released 21 August 2026</p>
            </div>
            <a href="https://github.com/granvalenti76/TurboCode/releases/tag/v0.3.3" target="_blank" rel="noopener noreferrer">View release on GitHub ↗</a>
        </header>

        <p class="changelog-release__summary">This release improves the backend used by TurboCode’s Local LLM profile, especially the Llama integration. The goal is simple: a native SwiftUI harness should remain responsive and useful with capable local models, including on Macs with 16 GB of RAM. The work also puts clearer boundaries around model capabilities and optional tools, laying the groundwork for a more modular architecture in future releases without changing the current user workflow.</p>

        <div class="changelog-release__facts">
            <span>6 features</span>
            <span>2 fixes</span>
            <span>Llama-focused</span>
            <span>16 GB Macs supported</span>
        </div>

        <section class="changelog-section">
            <h3>Features</h3>
            <ul>
                <li><strong>Live reasoning and runtime details.</strong> Llama responses now show reasoning updates while the model is working and report useful runtime details such as response time, generated tokens, and context usage.</li>
                <li><strong>Manual context compaction.</strong> Local Llama sessions can reduce older transcript content when the model is running out of room. TurboCode records a visible event so the conversation remains understandable.</li>
                <li><strong>Llama context ring.</strong> The composer now shows a Llama-only context ring after a turn completes, with used and total context values available on hover. Other profiles keep their existing footer.</li>
                <li><strong>Server configuration.</strong> Llama reads its server URL from <code>models.json</code> when the session is first created, so custom hosts and ports work consistently from the start.</li>
                <li><strong>Request-scoped reasoning updates.</strong> Reasoning updates are tied to the active model request and grouped when they arrive in quick bursts. This prevents an old request from writing into a new transcript and avoids unnecessary UI work.</li>
                <li><strong>Optional Safari browsing through MCP.</strong> Web browsing is disabled by default because MCP tools can add a large amount of text to the context; a few turns can reach roughly 25k tokens. Enable it from <code>Settings &gt; Agents &gt; Experimental</code> when using a model with fast token generation, so the extra tool work does not make the interaction feel slow.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Fixes</h3>
            <ul>
                <li><strong>Changes Inspector refresh.</strong> The inspector now refreshes workspace diffs when it opens, so it reflects the current repository state.</li>
                <li><strong>Window toolbar clipping.</strong> Chat text no longer shows through the macOS window toolbar or the top scroll edge. The fix keeps the existing workbench layout and sidebar alignment intact.</li>
            </ul>
        </section>
    </article>

    <article class="changelog-release" id="release-0-3-2">
        <header class="changelog-release__header">
            <div>
                <h2>0.3.2</h2>
                <p>Earlier release · 11 commits since 0.3.1</p>
            </div>
            <a href="https://github.com/granvalenti76/TurboCode" target="_blank" rel="noopener noreferrer">View source on GitHub ↗</a>
        </header>

        <p class="changelog-release__summary">A cumulative release focused on workspace exploration, bounded file access, model context, and code review.</p>

        <div class="changelog-release__facts">
            <span>10 substantial changes</span>
            <span>9 branch-specific commits</span>
            <span>49 files involved</span>
            <span>HEAD <code>59ba81b</code></span>
        </div>

        <section class="changelog-section">
            <h3>Added</h3>
            <ul>
                <li><strong>Ripgrep search.</strong> File discovery and content search with literal text, regular expressions, paths, globs, case sensitivity, hidden files, context lines, and filename-only results. Searches respect repository ignore rules, return workspace-relative paths, and never use a shell.</li>
                <li><strong>Search activity indicator.</strong> A small terminal-style timeline indicator shows what the model is searching and where, including completion feedback that respects Reduce Motion.</li>
                <li><strong>Bounded file reading.</strong> <code>read_file</code> now reads precise, resumable line ranges, reports line and token information, stops at line boundaries, and handles minified files with a single long line.</li>
                <li><strong>Inline review comments.</strong> Local comments can be created, edited, deleted, and sent with ⌘ Return. Anchors survive refresh and line movement; ambiguous anchors become stale instead of being guessed.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Changed</h3>
            <ul>
                <li><strong>Profiles and Skills.</strong> Profiles are now the only authority for runtime capabilities. Selected tools are registered directly, while Skills provide task instructions without changing the available tools.</li>
                <li><strong>Workspace discovery.</strong> <code>list_workspace</code> returns directory data without prescribing a backend-specific strategy. Xcode projects and workspaces remain ordinary directory entries.</li>
                <li><strong>Markdown presentation.</strong> Typography, spacing, lists, tables, code blocks, blockquotes, and separators now use a quieter native macOS treatment. Decorative output is normalized without changing the original conversation.</li>
                <li><strong>Review Changes and Inspector.</strong> Both surfaces have improved scrolling, line-number gutters, file sections, collapsed unchanged regions, focused expansion, and clearer change counts.</li>
                <li><strong>Swift review syntax.</strong> Swift keywords, types, attributes, numbers, strings, comments, multiline strings, raw strings, and nested multiline comments receive stateful highlighting.</li>
            </ul>
        </section>

        <section class="changelog-section">
            <h3>Fixed</h3>
            <ul>
                <li><strong>Llama prompt caching.</strong> Ordered JSON keys produce a stable KV-cache prefix, tool definitions keep their order when profiles are rebuilt, and completed tool calls remain in history for the relevant Llama profiles and overrides.</li>
                <li><strong>Backend history policy.</strong> History behavior now follows the actual backend rather than an editable profile name. Apple Foundation Models and DeepSeek keep their existing policies.</li>
                <li><strong>Legacy profile migration.</strong> Ripgrep keeps the internal legacy <code>grep</code> identifier so existing saved profiles migrate automatically. The old implicit <code>file-browser</code> Skill activation has been removed.</li>
                <li><strong>Review state.</strong> Multiple inline comments are aggregated correctly, stale comments block sending until resolved, and review drafts are cleared when changing workspace or conversation.</li>
            </ul>
        </section>

        <p class="changelog-release__footer">The review workflow has been manually tested with <code>Qwen3.6-35B-A3B-UD-IQ2_XXS.gguf</code>.</p>
    </article>
</section>
