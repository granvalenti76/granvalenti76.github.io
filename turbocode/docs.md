---
title: "TurboCode Documentation"
layout: turbocode
tc_page: docs
toc:
  - { id: get-started, title: Get started }
  - { id: workflow, title: Workflow }
  - { id: features, title: Main features }
  - { id: local-server, title: Local LLM server }
  - { id: configuration, title: Configuration files }
  - { id: safety, title: Safety and privacy }
  - { id: troubleshooting, title: Troubleshooting }
permalink: /turbocode/docs/
description: Install TurboCode, learn the session workflow and main features, and set up a local LLM server with llama-server.
---

<div class="docs-page">
        <header class="docs-header">
            <div class="crumb">turbocode / documentation · version 0.69</div>
            <h1>Using TurboCode</h1>
            <p class="docs-header__lead">Install the app, connect a model, and run your first task in Coding or Studio.</p>
            <div class="docs-paths">
                <a href="#install"><strong>New here?</strong>Install the app and pick a backend.</a>
                <a href="#local-server"><strong>Running a local model?</strong>Set up <code>llama-server</code> in six steps.</a>
                <a href="#session"><strong>Ready to work?</strong>Follow a session from request to review.</a>
            </div>
        </header>

        <section class="docs-section" id="get-started" aria-labelledby="get-started-title">
            <h2 id="get-started-title">Get started</h2>

            <h3 id="requirements">Requirements</h3>
            <ul>
                <li>macOS 27.</li>
                <li>Optional: Xcode 27 and Swift 6, only if you ask TurboCode to write Swift programs and use its Swift-specific tools.</li>
                <li>Optional: Node.js 24 or later for TypeScript plugins.</li>
                <li>Optional: a Mac with Apple silicon and about 2.2 GB of free space for Studio.</li>
            </ul>
            <p>For Swift work, install the full Xcode suite: the Command Line Tools alone are not enough for these tools, even with a standalone Swift package. Open Xcode once to accept its license and install any requested components, then check the active toolchain:</p>
            <pre tabindex="0" aria-label="Terminal commands"><code>xcodebuild -version
xcode-select -p</code></pre>

            <h3 id="install">Install</h3>
            <pre tabindex="0" aria-label="Terminal command"><code>brew install --cask granvalenti76/homebrew-tap/turbocode</code></pre>
            <div class="docs-note">
                <p>TurboCode is ad-hoc signed and not notarized. If macOS blocks the first launch, approve it in <strong>System Settings → Privacy &amp; Security</strong>, or right-click the app and choose <strong>Open</strong>.</p>
            </div>
            <p>To update or remove it later:</p>
            <pre tabindex="0" aria-label="Terminal commands"><code>brew upgrade --cask turbocode
brew uninstall --cask turbocode</code></pre>
            <h3 id="first-launch">First launch</h3>
            <p>When <code>~/.turbocode/models.json</code> is missing, TurboCode opens a setup sheet instead of writing a default configuration:</p>
            <ol>
                <li><strong>Welcome.</strong> <strong>Set Up Later</strong> closes the sheet without writing anything, and it returns on the next launch.</li>
                <li><strong>Discovery.</strong> TurboCode looks for a model server on this Mac (llama-server, LM Studio, Ollama, vLLM, Jan) and at any address you type under <strong>Another machine</strong>.</li>
                <li><strong>Review.</strong> For llama-server, the context window and vision support are read from the server. For other servers, choose the context window the model was loaded with. A short test checks tool calls; the result is shown but does not block setup.</li>
            </ol>
            <figure><img src="/assets/images/turbocode/onboarding-server.png" alt="TurboCode first-launch step that found a llama-server on the local network"><figcaption>Discovery found a llama-server on the local network.</figcaption></figure>
            <p><strong>Create and Start</strong> writes <code>models.json</code> with the chosen server as the <code>llama</code> entry. An existing file is never overwritten, and every value stays editable in Settings.</p>

            <h3 id="backends">Choose a backend</h3>
            <p>The backend can change between profiles. The workspace, conversation, tools, and review stay in TurboCode. The composer lists On-device, Codex, Llama, DeepSeek, and Anthropic, followed by your custom profiles.</p>
            <div class="docs-table" role="region" aria-label="Model backends" tabindex="0">
                <table>
                    <thead>
                        <tr><th scope="col">Backend</th><th scope="col">Best for</th><th scope="col">Setup</th></tr>
                    </thead>
                    <tbody>
                        <tr><th scope="row">Apple on-device</th><td>Short answers and small tasks, within about 8k tokens of context.</td><td>None. No server or API key.</td></tr>
                        <tr><th scope="row">Llama</th><td>Longer agentic work on your own hardware. The recommended local backend.</td><td>Run <code>llama-server</code>. See <a href="#local-server">Local LLM server</a>.</td></tr>
                        <tr><th scope="row">OpenAI Codex</th><td>Tasks that need a frontier model.</td><td>Install the Codex CLI, select the profile, and sign in through the browser when asked.</td></tr>
                        <tr><th scope="row">DeepSeek</th><td>Tasks that need a frontier model.</td><td>Add your API key in <strong>Settings → Providers</strong>. It is stored in the macOS Keychain.</td></tr>
                        <tr><th scope="row">Anthropic</th><td>Claude models, with effort chosen in the composer.</td><td>Add your API key in <strong>Settings → Providers</strong>, then choose a model and a context window there. The key is stored in the macOS Keychain.</td></tr>
                    </tbody>
                </table>
            </div>
        </section>

        <section class="docs-section" id="workflow" aria-labelledby="workflow-title">
            <h2 id="workflow-title">Workflow</h2>

            <h3 id="session">A session, step by step</h3>
            <ol class="docs-steps">
                <li>
                    <h4>Choose a workspace</h4>
                    <p>Select the folder you want to work in: any repository, an Xcode project, or a Swift package. Project tools stay inside this folder.</p>
                </li>
                <li>
                    <h4>Pick a profile</h4>
                    <p>Choose a model and reasoning level in the composer. The profile decides which tools the model receives.</p>
                </li>
                <li>
                    <h4>Describe the result you want</h4>
                    <p>Explain the behavior you expect and include constraints or an error message. You do not need to prescribe every code edit.</p>
                </li>
                <li>
                    <h4>Follow the work</h4>
                    <p>The model inspects the project, edits files, and runs focused builds or tests. Each step appears in the conversation as a visible tool result, with compact diagnostics rather than a complete compiler log.</p>
                </li>
                <li>
                    <h4>Review the changes</h4>
                    <p>Edits appear as change widgets in the conversation. Choose <strong>Review</strong> to see line-level diffs against the real working tree, add inline comments for the model, or choose <strong>Undo</strong> to revert a generated edit.</p>
                </li>
                <li>
                    <h4>Commit or come back later</h4>
                    <p>Ask the model to commit, or handle Git yourself. The conversation, tool activity, and session state are saved, so you can reopen the session later.</p>
                </li>
            </ol>

            <h3 id="steering">Steer a running task</h3>
            <p>The composer stays editable while a response is running.</p>
            <div class="docs-table" role="region" aria-label="Controls while a response is running" tabindex="0">
                <table>
                    <thead>
                        <tr><th scope="col">Control</th><th scope="col">What it does</th></tr>
                    </thead>
                    <tbody>
                        <tr><th scope="row">Return or Queue</th><td>Holds your instruction and delivers it at the next safe point. Native models receive it between tool rounds; Codex and the on-device model at the end of the turn.</td></tr>
                        <tr><th scope="row">Send now</th><td>Delivers queued instructions immediately when the backend allows it. Otherwise TurboCode interrupts the turn in a controlled way and continues.</td></tr>
                        <tr><th scope="row">Stop</th><td>Cancels the current requests and any delegated workers at once.</td></tr>
                    </tbody>
                </table>
            </div>
            <p>Pending requests and delivery problems stay visible in the steering queue above the composer until they are resolved. Each request stays with its own conversation.</p>
            <p>To check on a long run, ask a short question such as “how is it going?”. It does not reach the working model: the on-device model answers in a card above the composer from the live reasoning, text, and tool calls. To watch tool calls as they stream, open the <strong>Transcript</strong> and choose <strong>Live</strong>.</p>

            <h3 id="better-requests">Better requests</h3>
            <ul>
                <li>Keep one conversation focused on one workspace and one objective.</li>
                <li>State platform, deployment, compatibility, and UI constraints early.</li>
                <li>Ask TurboCode to verify a change when build or test coverage matters.</li>
                <li>Start a new conversation when you switch to an unrelated objective.</li>
                <li>Review generated changes before you publish or merge them.</li>
            </ul>
            <p>You can also use these composer commands:</p>
            <div class="docs-table" role="region" aria-label="Composer commands" tabindex="0">
                <table>
                    <thead>
                        <tr><th scope="col">Command</th><th scope="col">What it does</th></tr>
                    </thead>
                    <tbody>
                        <tr><th scope="row"><code>/documentation</code></th><td>Opens the built-in product guide.</td></tr>
                        <tr><th scope="row"><code>/task &lt;instructions&gt;</code></th><td>Starts one independent coding worker and adds its result to the conversation.</td></tr>
                        <tr><th scope="row"><code>/skill &lt;name&gt;</code> or <code>/&lt;name&gt;</code></th><td>Selects a Skill for the current request.</td></tr>
                        <tr><th scope="row"><code>/reload</code></th><td>Reloads TypeScript plugins without rebuilding TurboCode.</td></tr>
                    </tbody>
                </table>
            </div>
        </section>

        <section class="docs-section" id="features" aria-labelledby="features-title">
            <h2 id="features-title">Main features</h2>

            <h3 id="profiles">Profiles and tools</h3>
            <p>A profile combines a model, a system prompt, and a list of allowed tools. Profiles are the only thing that grants tools to a model, so you can create focused ones such as read-only, Git-only, or code review.</p>
            <p>Create your own under <strong>Custom Profiles</strong>. To see what a model can do right now, open the <strong>Tools</strong> view: it shows backend availability, context requirements, model capabilities, and installed Skills.</p>
            <p>The tools cover workspace listing, bounded file reads, ripgrep search, revision-bound edits, Swift repository maps, Xcode and SwiftPM operations, and structured Git.</p>

            <h3 id="instructions">AGENTS and Skills</h3>
            <p>Put repository instructions in <code>AGENTS.md</code>. Use Skills for reusable, task-specific instructions: the model sees each Skill’s name and description, and loads the full text only when it is relevant. Skills add instructions, but they never grant tools.</p>
            <p>A Skill is a <code>SKILL.md</code> file with a lowercase kebab-case <code>name</code> and a <code>description</code>, followed by the instructions:</p>
            <pre tabindex="0" aria-label="Example SKILL.md file"><code>---
name: release-notes
description: Write release notes from the changes on the current branch.
---

Summarize user-visible changes first, then list fixes.</code></pre>
            <p>TurboCode looks for Skills in these locations:</p>
            <ul>
                <li><code>.agents/skills/&lt;name&gt;/SKILL.md</code> in the workspace and its parent folders</li>
                <li><code>~/.agents/skills/</code> for your personal Skills, also compatible with Codex</li>
                <li><code>~/.turbocode/SKILLS/</code> for older user-level Skills</li>
            </ul>

            <h3 id="review">Review and Git</h3>
            <p>Every edit is tied to a fresh revision of the file, so a model cannot overwrite a file that changed after it was read. Git runs through a structured service rather than shell commands: status, diff, history, branches, staging, commits, merges, rebases, pulls, and pushes all appear as visible tool calls.</p>
            <p>By default, discard, clean, hard reset, rebase, force-delete, and force-push all ask for your approval first.</p>

            <h3 id="xcode">Xcode and Swift Package Manager</h3>
            <ul>
                <li><strong><code>xcode_project</code></strong> inspects containers and schemes, builds, and runs tests, returning file, line, error, and test-failure summaries. It reuses Xcode’s normal DerivedData, so builds stay incremental.</li>
                <li><strong><code>swift_package_manager</code></strong> initializes packages, manages dependencies, and builds, tests, and runs them. Manifest changes go through the same Review and Undo path as source edits.</li>
                <li><strong>Xcode MCP</strong> is an opt-in gateway to the tools Xcode provides. Set <code>experimental.xcodeMCPEnabled</code>, keep Xcode open on your project, and enable <strong>Allow external agents to use Xcode tools</strong> in Xcode’s Intelligence settings.</li>
                <li><strong>Xcode ACP agent</strong> makes TurboCode available inside Xcode. In Coding Intelligence settings, choose <strong>Add an ACP Agent</strong>, name it <code>TurboCode</code>, set the executable to the path below, and leave the interpreter empty.</li>
            </ul>
            <pre tabindex="0" aria-label="ACP helper path"><code>/Applications/TurboCode.app/Contents/Helpers/turbocode-acp</code></pre>
            <p>Apple on-device does not receive Xcode build or test tools. See the <a href="https://github.com/granvalenti76/TurboCode/blob/v0.69/ACP_AGENT_SETUP.md" target="_blank" rel="noopener noreferrer">ACP setup guide ↗</a> for the full procedure.</p>

            <h3 id="delegation">Delegation: Coordinator → Worker</h3>
            <p>A capable model can plan a task and hand subtasks to a smaller local model, which keeps frontier usage down while the coordinator stays responsible for the final answer.</p>
            <ol>
                <li>Create a custom profile and add <strong>Delegate Task</strong> under <strong>Included Capabilities</strong>.</li>
                <li>In <strong>Agent Team</strong>, configure up to four workers, each with its own model, tools, name, and role description.</li>
                <li>Optionally, turn off <strong>All tools</strong> under <strong>Worker tools</strong> to narrow what a worker can do. An empty selection creates a text-only worker.</li>
            </ol>
            <p>DeepSeek, Anthropic, Codex, Llama, and custom on-device profiles can coordinate. Llama, DeepSeek, and on-device models can work as workers.</p>

            <h3 id="routing">Dynamic routing</h3>
            <p>Small models work better with fewer tools. Dynamic routing uses a small on-device model, AnchorSignal, to match each request to one tool package: implementation, workspace inspection, search, Git, Xcode, guidance, or conversation. It can only narrow what the profile already allows.</p>
            <ol>
                <li>Open <strong>Settings → Agents</strong> and turn on <strong>Dynamic Routing</strong>. TurboCode downloads and verifies the model the first time.</li>
                <li>Choose <strong>Auto</strong> below the composer. A short receipt shows the selected package and tool count.</li>
            </ol>
            <p>Routing is experimental and available only for Llama and Apple on-device conversations.</p>

            <h3 id="images">Image input</h3>
            <p>Drop PNG, JPEG, HEIC, WebP, GIF, or TIFF files on the main view to add them to the composer, up to four images of 20 MB each. This works with Llama-server and Apple on-device models that support vision. Otherwise, a brief notice appears and the image is not added.</p>
            <p>Images are resized to at most 1568 px on the longest edge and are never written to disk. To use them with a local server, see <a href="#vision">Enable image input</a>.</p>

            <h3 id="studio">Studio</h3>
            <p>Studio is a second mode for work beyond the repository: web pages and apps, Python scripts, data, documents, and slide decks. It runs in an isolated Debian 12 virtual machine on Apple Containerization, with Node.js 24, Python 3.11, and headless Chromium.</p>
            <p>Studio is turned off by default, so its switch does not appear in the sidebar until you enable it and the installation finishes.</p>
            <ol>
                <li>Open <strong>Settings › Studio</strong> and turn on <strong>Enable Studio</strong>. TurboCode downloads the Linux image, about 760 MB, uses about 2.2 GB of disk space, and verifies the guest with a self-test.</li>
                <li>When the image is ready, the <strong>Coding | Studio</strong> switch appears at the top of the sidebar. Choose <strong>Studio</strong>, then start a new chat. The home view offers cards for web pages, data, documents, and your files; a card writes a starter prompt into the composer.</li>
                <li>Optionally, choose <strong>Share a folder</strong> in the composer. The VM sees it read-only at <code>/work</code>.</li>
                <li>When results are ready in <code>/out</code>, choose <strong>Review &amp; Export</strong>. It lists every file and shows diffs for conflicts. Nothing reaches your Mac until you approve it, and exported files are not executable and carry the quarantine attribute.</li>
            </ol>
            <figure><img src="/assets/images/turbocode/studio-home.png" alt="TurboCode Studio home with capability cards, connectors, and composer"></figure>
            <p><strong>Artifacts.</strong> The <strong>Artifacts</strong> item in the sidebar collects what every session placed in <code>/out</code>, one card per session. The inspector beside the chat shows the session’s files and opens servers the agent left running as a live page. A server must listen on <code>0.0.0.0</code> on a port from 1024 up to be reachable from the Mac.</p>
            <p><strong>Vision.</strong> Models with vision can look at images inside the VM, such as a screenshot of a page they just built. Images you drop in the chat reach only the model; the VM can open them only if they are also in the shared folder.</p>
            <p><strong>Skills.</strong> Studio bundles <code>studio-web-design</code>, <code>studio-documents</code>, and <code>studio-presentations</code>, loaded only when needed. Documents and decks are printed to PDF with the VM’s Chromium. A user skill with the same name replaces the bundled one.</p>
            <p>Studio works with the on-device, Llama, DeepSeek, and Anthropic profiles. Codex runs its own shell on the Mac, so it is not available in Studio.</p>

            <h3 id="connectors">Connectors</h3>
            <p>A connector lets a session work with another app on your Mac through that app’s own MCP server on <code>127.0.0.1</code>. Connectors are off by default and are enabled one session at a time from <strong>Connectors</strong> in the sidebar or from the Studio home; enabling one is the consent for its calls. Delegated workers and Codex never receive them.</p>
            <ul>
                <li><strong>Prassitele</strong> blocks out and adjusts sculptures in the running Prassitele app. Its rendered views reach models with vision. Available in Coding and Studio.</li>
                <li><strong>Safari</strong> opens pages, reads them, clicks, and types through <code>safaridriver</code>. Coding only, with a single switch in <strong>Settings → Agents</strong>.</li>
            </ul>

            <h3 id="plugins">TypeScript plugins</h3>
            <p>Plugins add typed tools and custom response widgets. Each one is a Node.js project built with <code>@granvalenti/turbocode-sdk</code>, and it runs as a separate process. TurboCode keeps control of approvals, workspace access, timeouts, and process lifecycle.</p>
            <p>Installed plugins live in <code>~/.turbocode/plugins/&lt;plugin-id&gt;/</code>. Run <code>/reload</code> after a change. See the <a href="https://github.com/granvalenti76/TurboCode/blob/v0.69/TurboCode/Documentation/turbocode-typescript-plugins.md" target="_blank" rel="noopener noreferrer">plugin guide ↗</a> and the <a href="https://github.com/granvalenti76/TurboCode/blob/v0.69/TurboCodeSDK/README.md" target="_blank" rel="noopener noreferrer">SDK reference ↗</a>.</p>
        </section>

        <section class="docs-section" id="local-server" aria-labelledby="local-server-title">
            <h2 id="local-server-title">Local LLM server</h2>
            <p>The Llama profile talks to any local inference server that speaks the OpenAI chat completions API: llama-server, MLX VLM, LM Studio, Ollama, vLLM and others. For the best experience, use <code>llama-server</code> from <a href="https://github.com/ggml-org/llama.cpp" target="_blank" rel="noopener noreferrer">llama.cpp ↗</a>. It can run on the same Mac as TurboCode, as shown below, or on a <a href="#other-servers">dedicated machine on your local network</a>.</p>

            <h3 id="why-llama-server">Why llama-server</h3>
            <p>llama-server answers <code>GET /props</code>, and TurboCode reads it so that nothing has to be configured by hand:</p>
            <ul>
                <li><strong>Context window.</strong> <code>default_generation_settings.n_ctx</code> is the context the model was loaded with. TurboCode sizes the conversation to it and follows a reload with a different <code>-c</code>.</li>
                <li><strong>Reasoning.</strong> <code>chat_template_caps.reasoning_effort_levels</code> lists the levels the model’s chat template accepts, for example <code>none</code>, <code>minimal</code>, <code>low</code>, <code>medium</code>, <code>high</code>, <code>max</code>. The composer offers exactly those levels and changes them live, per request, without restarting the server.</li>
                <li><strong>Image input.</strong> <code>modalities.vision</code> says whether a vision projector is loaded, so images are offered only when the model can see them.</li>
                <li><strong>Automatic compaction.</strong> Because the context window is known, TurboCode compacts the conversation before the next message once it passes a threshold (80% by default, <strong>Settings → Agents → Context</strong>), with the same summary as <code>/compact</code>.</li>
            </ul>
            <div class="docs-note">
                <p>Reasoning levels read from <code>/props</code> and automatic compaction arrive in version 0.66.</p>
            </div>

            <h3 id="server-setup">Setup</h3>
            <ol class="docs-steps">
                <li>
                    <h4>Install llama.cpp</h4>
                    <pre tabindex="0" aria-label="Terminal command"><code>brew install llama.cpp</code></pre>
                </li>
                <li>
                    <h4>Get a model</h4>
                    <p>Download a GGUF model whose chat template supports tool calls, sized for your Mac’s memory. See <a href="#recommended-models">Recommended models</a>.</p>
                </li>
                <li>
                    <h4>Start the server</h4>
                    <p>Download the <a href="#server-script">ready-to-use script</a> and point it at your model. Keep this Terminal window open.</p>
                    <pre tabindex="0" aria-label="Terminal commands"><code>curl -LO https://raw.githubusercontent.com/granvalenti76/TurboCode/v0.69/Scripts/turbocode-llama-server.sh
chmod +x turbocode-llama-server.sh
MODEL=~/models/Inkling-2-Mini-AD-IQ2_M.gguf ./turbocode-llama-server.sh</code></pre>
                    <p>To start llama-server yourself, pass at least <code>--jinja</code>, which tool calls require. The other <a href="#server-flags">recommended flags</a> explain what the script adds.</p>
                </li>
                <li>
                    <h4>Check that it responds</h4>
                    <pre tabindex="0" aria-label="Terminal command"><code>curl http://127.0.0.1:8080/health</code></pre>
                    <p>Wait until the model has finished loading. The server then answers <code>{"status":"ok"}</code>.</p>
                </li>
                <li>
                    <h4>Check the TurboCode endpoint</h4>
                    <p>If <code>models.json</code> does not exist yet, the <a href="#first-launch">first-launch setup</a> finds the server for you: port 8080 is one of those it probes. Otherwise, the default endpoint is <code>http://127.0.0.1:8080/v1</code>, so with the script’s defaults there is nothing to change. If you use a different address or port, edit the <code>llama</code> entry in <code>~/.turbocode/models.json</code>:</p>
                    <pre tabindex="0" aria-label="Part of the llama entry in models.json"><code>{
  "id": "llama",
  "provider": "openAICompatible",
  "url": "http://127.0.0.1:8080/v1",
  "repositoryMap": "compact",
  "enabled": true
}</code></pre>
                    <p>Change only the values you need and leave the other keys in place. TurboCode reads the URL when a session is first created, so start a new conversation afterward.</p>
                </li>
                <li>
                    <h4>Run a first request</h4>
                    <p>Select <strong>Llama</strong> in the composer, pick a reasoning level, and send a short request, such as “List this workspace”. After the turn, hover over the context ring in the composer to see the used and total context reported by the server.</p>
                </li>
            </ol>

            <h3 id="recommended-models">Recommended models</h3>
            <p>The model is your choice: TurboCode works with any model your server can run with tool calls. These are suggestions.</p>
            <p>On a Mac, mixture-of-experts (MoE) models give the best balance of quality and speed, because only a few billion parameters are active for each token. Good choices are:</p>
            <ul>
                <li><strong>Qwen3.6-35B-A3B</strong>, for a Mac with 32 GB or more.</li>
                <li><strong>SenseNova</strong>, with its looped transformer.</li>
                <li><strong>Inkling-2-Mini</strong>, described below.</li>
            </ul>
            <h4 id="inkling">Inkling-2-Mini</h4>
            <p>Inkling-2-Mini was released in November 2026 and drew attention right away for its looped transformer: the middle 12 of its 24 layers run three times for each token, which adds depth without adding weights. In my experience it is on par with the dense Qwen3.8-27B.</p>
            <p>It is a 26.4B mixture-of-experts model with 3.4B active parameters, text and image input, and an Apache-2.0 license. I often use TurboCode with it, in the <a href="https://huggingface.co/AtomicChat/Inkling-2-Mini-GGUF" target="_blank" rel="noopener noreferrer">AtomicChat GGUF build ↗</a>, which needs llama.cpp b12600 or newer.</p>
            <div class="docs-table" role="region" aria-label="Inkling-2-Mini files by Mac memory" tabindex="0">
                <table>
                    <thead>
                        <tr><th scope="col">Mac memory</th><th scope="col">File</th><th scope="col">Size</th></tr>
                    </thead>
                    <tbody>
                        <tr><th scope="row">32 GB or more (recommended)</th><td>A larger <code>Inkling-2-Mini-AD-*</code> quantization, such as <code>AD-Q4_K</code></td><td>16.5 GB</td></tr>
                        <tr><th scope="row">16 GB</th><td><code>Inkling-2-Mini-AD-IQ2_M.gguf</code></td><td>8.7 GB</td></tr>
                    </tbody>
                </table>
            </div>
            <p>For image input, also download <code>mmproj-Inkling-2-Mini-BF16.gguf</code> (642 MB). Prefer the <code>AD-</code> files; the model card lists which other files load on which llama.cpp build.</p>

            <h3 id="server-script">Ready-to-use script</h3>
            <p><a href="https://github.com/granvalenti76/TurboCode/blob/v0.69/Scripts/turbocode-llama-server.sh" target="_blank" rel="noopener noreferrer"><code>turbocode-llama-server.sh</code> ↗</a> starts llama-server with the <a href="#server-flags">recommended flags</a>. It is opinionated on purpose: one fixed set of flags gives a reproducible result, so a problem can be compared against a known setup.</p>
            <pre tabindex="0" aria-label="Terminal command with image input"><code>MODEL=~/models/Inkling-2-Mini-AD-IQ2_M.gguf \
MMPROJ=~/models/mmproj-Inkling-2-Mini-BF16.gguf \
./turbocode-llama-server.sh</code></pre>
            <div class="docs-table" role="region" aria-label="Script variables" tabindex="0">
                <table>
                    <thead>
                        <tr><th scope="col">Variable</th><th scope="col">Default</th><th scope="col">Meaning</th></tr>
                    </thead>
                    <tbody>
                        <tr><th scope="row"><code>MODEL</code></th><td>Required</td><td>GGUF model file.</td></tr>
                        <tr><th scope="row"><code>MMPROJ</code></th><td>Unset</td><td>Vision projector; set it to enable image input.</td></tr>
                        <tr><th scope="row"><code>LLAMA_SERVER</code></th><td><code>llama-server</code> from <code>PATH</code></td><td>The llama-server binary.</td></tr>
                        <tr><th scope="row"><code>HOST</code></th><td><code>127.0.0.1</code></td><td>Listen address; <code>0.0.0.0</code> serves the whole local network.</td></tr>
                        <tr><th scope="row"><code>PORT</code></th><td><code>8080</code></td><td>Listen port, one of those TurboCode probes on first launch.</td></tr>
                        <tr><th scope="row"><code>CTX</code></th><td><code>32768</code></td><td>Context window in tokens.</td></tr>
                        <tr><th scope="row"><code>KV</code></th><td><code>q4_0</code></td><td>KV cache type for K and V.</td></tr>
                        <tr><th scope="row"><code>EFFORT</code></th><td><code>low</code></td><td>Starting reasoning effort.</td></tr>
                    </tbody>
                </table>
            </div>
            <p>Arguments after <code>--</code> are passed to llama-server and override the defaults, for example <code>-- --temp 0.8</code>. <code>DRY_RUN=1</code> prints the command without starting the server, and <code>-h</code> shows the full help.</p>

            <h3 id="server-flags">Recommended flags</h3>
            <p>These are the flags the script passes, and why.</p>
            <div class="docs-table" role="region" aria-label="Recommended llama-server flags" tabindex="0">
                <table>
                    <thead>
                        <tr><th scope="col">Flag</th><th scope="col">Why</th></tr>
                    </thead>
                    <tbody>
                        <tr><th scope="row"><code>--jinja</code></th><td>Runs the model’s own chat template. Required for tool calls and for the reasoning levels in <code>/props</code>.</td></tr>
                        <tr><th scope="row"><code>-c 32768</code></th><td>32K fits a 16 GB Mac with the IQ2_M model. Raise it if memory allows.</td></tr>
                        <tr><th scope="row"><code>-np 1</code></th><td>One slot: the whole context belongs to one conversation and its prompt cache survives between turns.</td></tr>
                        <tr><th scope="row"><code>-fa on</code></th><td>Flash attention, required for a quantized KV cache.</td></tr>
                        <tr><th scope="row"><code>--cache-type-k q4_0</code>, <code>--cache-type-v q4_0</code></th><td>Cuts the KV cache to about a quarter of <code>f16</code>. <code>q8_0</code> keeps more quality where memory allows.</td></tr>
                        <tr><th scope="row"><code>--reasoning on</code></th><td>Enables the model’s thinking.</td></tr>
                        <tr><th scope="row"><code>--reasoning-preserve</code></th><td>Keeps earlier reasoning in the history for templates that support it. It is llama-server’s default; stated for clarity.</td></tr>
                        <tr><th scope="row"><code>--reasoning-effort low</code></th><td>The starting level. TurboCode sends the composer’s level with each request.</td></tr>
                        <tr><th scope="row"><code>--temp 0.6 --top-k 20 --top-p 1 --min-p 0.0</code></th><td>The sampling I use. The model’s own generation config uses temperature 1.0.</td></tr>
                        <tr><th scope="row"><code>--presence-penalty 0.0 --repeat-penalty 1.0</code></th><td>No penalties: they disturb code and tool-call arguments.</td></tr>
                        <tr><th scope="row"><code>--load-mode none</code></th><td>Reads the whole model into memory at startup instead of memory-mapping it.</td></tr>
                        <tr><th scope="row"><code>--metrics</code></th><td>Enables <code>GET /metrics</code>. See <a href="#server-endpoints">Server endpoints</a>.</td></tr>
                        <tr><th scope="row"><code>--no-mmproj</code> or <code>--mmproj FILE</code></th><td>Vision off, or on with the given projector.</td></tr>
                    </tbody>
                </table>
            </div>
            <p><code>--props</code> is not needed and the script leaves it out. TurboCode only reads <code>GET /props</code>, which always works; <code>--props</code> enables <code>POST /props</code>, which lets any client change the server’s global settings.</p>
            <p>If a model’s template does not handle tool calls correctly, replace it with <code>--chat-template-file FILE</code>.</p>

            <h3 id="vision">Enable image input</h3>
            <p>Image input needs a vision model and its matching multimodal projector file, usually named <code>mmproj</code>. With the script, set <code>MMPROJ</code>; by hand, pass <code>--mmproj FILE</code>. To confirm that the server has vision enabled, check that <code>modalities.vision</code> is <code>true</code> here:</p>
            <pre tabindex="0" aria-label="Terminal command"><code>curl http://127.0.0.1:8080/props</code></pre>
            <p>TurboCode reads this value automatically, so it follows the model actually loaded. For OpenAI-compatible servers without a <code>/props</code> endpoint, add this to the model’s entry in <code>models.json</code>:</p>
            <pre tabindex="0" aria-label="Key to add to models.json"><code>"supportsVision": true</code></pre>

            <h3 id="other-servers">Mac or a dedicated server</h3>
            <p>A model running on the same Mac shares memory and GPU with everything else you do. A machine on your local network that serves the model is better when you have one: the Mac stays responsive, and the server can keep a larger quantization or context loaded. On the server, start the script so that it listens on the network:</p>
            <pre tabindex="0" aria-label="Terminal command to run on the server"><code>HOST=0.0.0.0 MODEL=~/models/your-model.gguf ./turbocode-llama-server.sh</code></pre>
            <p>The first-launch setup finds it when you type its address under <strong>Another machine</strong>. Otherwise, check from your Mac that it responds, replacing the example address with your server’s:</p>
            <pre tabindex="0" aria-label="Terminal command to run on your Mac"><code>curl http://192.168.1.50:8080/health</code></pre>
            <p>Then set <code>url</code> in the <code>llama</code> entry of <code>models.json</code> on your Mac, keeping <code>/v1</code> at the end, and start a new conversation:</p>
            <pre tabindex="0" aria-label="Key to change in models.json"><code>"url": "http://192.168.1.50:8080/v1"</code></pre>
            <div class="docs-note docs-note--warning">
                <p><code>HOST=0.0.0.0</code> makes the server reachable by every device on your network, with no authentication. Do this only on a network you trust: your prompts and code travel to that machine.</p>
            </div>

            <h3 id="openai-compatible">Other servers</h3>
            <p>TurboCode tells three kinds of server apart, both on first launch and in <strong>Settings → Providers → Local Server</strong>. Every kind must answer <code>GET /v1/models</code>; what else it answers decides the kind.</p>
            <div class="docs-table" role="region" aria-label="Local server kinds" tabindex="0">
                <table>
                    <thead>
                        <tr><th scope="col">Server</th><th scope="col">Recognized by</th><th scope="col">Context window</th><th scope="col">Image input</th></tr>
                    </thead>
                    <tbody>
                        <tr><th scope="row">llama-server</th><td><code>GET /props</code> with <code>n_ctx</code></td><td>Read from the server, follows a reload</td><td>Read from <code>/props</code></td></tr>
                        <tr><th scope="row">MLX VLM (<code>mlx_vlm.server</code>)</th><td><code>GET /health</code> with <code>loaded_model</code>, <code>model_ready</code> and <code>apc_enabled</code></td><td>Chosen by you</td><td>On</td></tr>
                        <tr><th scope="row">Any other OpenAI-compatible server (LM Studio, Ollama, vLLM, …)</th><td>Neither of the above</td><td>Chosen by you</td><td>Off</td></tr>
                    </tbody>
                </table>
            </div>
            <p><a href="https://github.com/Blaizzy/mlx-vlm" target="_blank" rel="noopener noreferrer">MLX VLM ↗</a> runs models with Apple’s MLX framework. TurboCode preselects the model its <code>/health</code> names as loaded, even if <code>/v1/models</code> lists other cached models. Image input is on, because every model it serves goes through a vision processor. The context window is yours to choose: MLX VLM reports the model’s theoretical maximum (524K for SenseNova), not what fits in memory. It has no <code>/props</code>, so reasoning levels are not read.</p>

            <h3 id="server-endpoints">Server endpoints</h3>
            <p>llama-server exposes more than TurboCode uses today. All of them are plain <code>GET</code> requests on the server address.</p>
            <ul>
                <li><strong><code>/props</code></strong>, always on. Besides the context window, reasoning levels and vision, it reports the chat template’s capabilities (<code>supports_tool_calls</code>, <code>supports_parallel_tool_calls</code>, <code>supports_system_role</code>, <code>supports_preserve_reasoning</code>), the default sampling settings, the loaded model file and quantization, the number of slots, the llama.cpp build, and which optional endpoints are enabled.</li>
                <li><strong><code>/slots</code></strong>, on by default. Per slot: context size, whether it is processing, prompt tokens, how many were reused from the cache, tokens decoded, and the sampling and reasoning settings of the current request.</li>
                <li><strong><code>/metrics</code></strong>, with <code>--metrics</code>. Prometheus counters since the server started: prompt tokens processed and reused from the cache, tokens generated, time and throughput, requests processing and deferred, the longest sequence seen, and speculative decoding acceptance.</li>
                <li><strong><code>/health</code></strong>: <code>{"status":"ok"}</code> once the model is loaded.</li>
            </ul>
            <p>Every chat completion response also carries a <code>timings</code> object with the prompt and generation token counts, cached tokens and tokens per second for that single request.</p>
        </section>

        <section class="docs-section" id="configuration" aria-labelledby="configuration-title">
            <h2 id="configuration-title">Configuration files</h2>
            <p>Everything lives in <code>~/.turbocode/</code>. Common options are also available in <strong>Settings → Agents</strong>. Never put credentials in these files: API keys belong in the macOS Keychain.</p>
            <div class="docs-table" role="region" aria-label="Configuration files" tabindex="0">
                <table>
                    <thead>
                        <tr><th scope="col">Path</th><th scope="col">Contents</th></tr>
                    </thead>
                    <tbody>
                        <tr><th scope="row"><code>models.json</code></th><td>Model endpoints and capabilities.</td></tr>
                        <tr><th scope="row"><code>config.json</code></th><td>Agent, orchestrator, execution, Skill, and Git policies.</td></tr>
                        <tr><th scope="row"><code>profiles.json</code></th><td>Your custom model profiles.</td></tr>
                        <tr><th scope="row"><code>sessions/</code></th><td>Saved conversations.</td></tr>
                        <tr><th scope="row"><code>plugins/</code></th><td>Installed TypeScript plugins.</td></tr>
                        <tr><th scope="row"><code>cowork/</code></th><td>The Studio VM (the folder keeps its earlier name). Remove it with <strong>Remove Studio…</strong> in Settings; your sessions are kept.</td></tr>
                    </tbody>
                </table>
            </div>
            <p>If you edit a file by hand, choose <strong>Reload Configuration</strong> in the Agents settings or relaunch the app. TurboCode never overwrites a file it cannot validate; it shows the error so you can correct it. See the <a href="https://github.com/granvalenti76/TurboCode/blob/v0.69/CONFIGURATION.md" target="_blank" rel="noopener noreferrer">full configuration reference ↗</a>.</p>
        </section>

        <section class="docs-section" id="safety" aria-labelledby="safety-title">
            <h2 id="safety-title">Safety and privacy</h2>
            <ul>
                <li>Project tools are limited to the active workspace, and paths are checked again before each operation.</li>
                <li>Operations that discard work, rewrite history, delete files, or publish consequential remote changes need your approval, according to the configured policy.</li>
                <li>Apple on-device inference stays on your Mac. Llama inference stays on the machine that runs the server: your Mac or a private server on your network. Remote requests go only to the backend you select.</li>
                <li>Credentials are stored in the macOS Keychain. Diagnostics exclude prompts, generated source, file contents, and workspace paths.</li>
                <li>Studio commands run only in the VM, with no fallback to the Mac shell. No API keys or Mac environment variables enter the VM.</li>
            </ul>
            <div class="docs-note docs-note--warning">
                <p>TurboCode is experimental software and should not be treated as a security boundary. Review generated changes and Git operations before you publish them.</p>
            </div>
        </section>

        <section class="docs-section" id="troubleshooting" aria-labelledby="troubleshooting-title">
            <h2 id="troubleshooting-title">Troubleshooting</h2>
            <dl class="docs-faq">
                <dt>The Llama profile cannot reach the server</dt>
                <dd>Make sure <code>llama-server</code> is still running and <code>curl http://127.0.0.1:8080/health</code> responds, using your server’s address if it runs on your network. Check that <code>url</code> in <code>models.json</code> has the right host and port and ends in <code>/v1</code>, then start a new conversation.</dd>

                <dt>A local model seems stuck</dt>
                <dd>Model requests have no time limit, and a local model can stay silent for minutes while it processes a prompt. If a server disappears without closing the connection, the turn waits too. Check the server’s Terminal window, and press <strong>Stop</strong> to end the request.</dd>

                <dt>The model writes tool calls as text, or never calls tools</dt>
                <dd>Make sure the server runs with <code>--jinja</code> and the model’s template supports tool calling. If it does not, provide a compatible template with <code>--chat-template-file</code>.</dd>

                <dt>The context is smaller than expected</dt>
                <dd>Hover over the context ring to see the size reported by the server. With more than one slot, llama-server divides the context across them: start it with <code>-np 1</code>, as the script does, or increase <code>-c</code>.</dd>

                <dt>A dropped image is refused</dt>
                <dd>The active model has no vision support. Load a projector with <code>--mmproj</code> and <a href="#vision">check <code>/props</code></a>, or set <code>supportsVision</code> for servers without that endpoint. Codex and DeepSeek do not accept images.</dd>

                <dt>A tool is missing</dt>
                <dd>Tools depend on the model, the profile, and whether a workspace is open. Open the <strong>Tools</strong> view to see the resolved set. For custom profiles, check <strong>Included Capabilities</strong>.</dd>

                <dt>Xcode builds or tests fail to start</dt>
                <dd>The Swift-specific tools need the full Xcode suite. Open Xcode once to accept its license, then run <code>xcodebuild -version</code> and <code>xcode-select -p</code> to check the active toolchain.</dd>

                <dt>A session is reported as unreadable</dt>
                <dd>TurboCode reports unreadable session files and never moves or rewrites them. This includes sessions written by a newer version, so update TurboCode if that applies.</dd>
            </dl>
            <p>Still stuck? <a href="https://github.com/granvalenti76/TurboCode/issues" target="_blank" rel="noopener noreferrer">Open an issue on GitHub ↗</a>.</p>
        </section>
</div>
