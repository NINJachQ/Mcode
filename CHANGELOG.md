# Changelog

## Mcode Beta v1.4.0

- "Mcode by Mcore Studio" credit with the Mcore logo in the app and in the Windows installer.
- The whole app (sign-in, home, new project, settings, workspace) now uses the new React design instead of only the project panel.
- Appearance is split into an independent colour palette (Navy default, Teal, Violet, Amber) and mode (System, Dark, Light); every palette has a dark and a light variant.
- Settings preview changes live; Cancel, Esc or closing the dialog restores the previous look, only Save persists it.
- English is the default language and Polish can be selected; the entire UI, including chat and workspace, switches instantly.
- Installing a new version signs you out. The account chip is now a small avatar with a name instead of a large bordered button.
- Added Minecraft 26.3, 26.4 and 26.4.1.
- AI providers are now Gemini, Claude and ChatGPT, plus "Add your provider +" for any OpenAI-compatible API (name, base URL, key, optional model). Saved Groq, Cerebras, DeepSeek and OpenRouter keys are moved to custom providers automatically.
- Fixed: the interface opened the Python bridge twice, so some replies were lost and an action could hang.
- Fixed: "Zrób…" (and "zrob", "przygotuj", "zaprogramuj") was treated as a question, so the agent refused to change files.
- Fixed: flicker when switching theme or palette; the model list did not refresh after saving keys.
- After a failed build, a "Fix error" button (in the terminal, and under the agent's reply when its own build failed) sends the build log to the agent in Debug mode.
- Fixed: a manual build printed no result in the terminal.
- Sign-up shows a clear message when Supabase refuses to email an address.
- Sign-in screen: Discord and Google logos, email + password sign-in and account creation; Google sign-in is visibly disabled until it is configured.
- Added built-in Minecraft skills for the AI agent: full plugin knowledge (modern Paper API patterns), custom models/textures/resource packs in a given graphic style, and concrete in-game improvements (balance, UX, performance, safety). The agent can load any skill on demand with `load_skill`.
- Texture mode is now implemented: `create_texture` draws PNG pixel art from a palette, `inspect_texture` reads the palette and pixels of existing textures to match a style, `validate_resource_pack` checks `pack.mcmeta`, models, item definitions and texture references. Texture changes go through the same preview/approval and history as other file changes.
- Fixed: README.md written by hand was overwritten after every successful build; `plugin.yml` parsing listed nested keys as permissions; the plugin summary looked for Java sources in Kotlin projects; `search_project` ignored Kotlin/TOML/XML files, matched on the absolute path (and skipped projects inside a folder named `build`), and now returns matching lines; `search_docs` returned raw HTML and failed on multi-word queries; texture requests such as "stwórz tekstury" were not routed to the texture mode.

## Mcode Beta v1.3.0

- Added per-project Automatic, Ask, Build, Edit, Fix, Explain, Texture, and Plan mode selection. Ask/Explain remain read-only; unsupported Texture generation is reported honestly.
- Replaced focus time ceilings with phase and elapsed-time status while an AI task runs, plus a cooperative Stop action. Provider retries are bounded, and manual model selection is used directly.
- Added editor updates from actual persisted tool writes, compact safe attachment chips with per-project path persistence, account details/avatar/logout controls, and expandable terminal diagnostics that keep errors visible.
- Reworked the workspace controls into a grouped, two-column AI setup and attachment panel; improved splitter sizing and home-page spacing for narrower and larger windows.
- Added a required, scrollable Terms of Use page with an explicit acceptance checkbox to the Windows installer. Installation cannot continue until the terms are accepted; cancellation remains available.

## Mcode Beta v1.2.1

- Corrected release branding and version metadata to Mcode Beta v1.2.1.
- Updated the Windows installer with the supplied Mcode logo, selectable per-user install location, optional desktop shortcut, opt-in post-install launch, and project/settings-preserving uninstall behavior.
- Added a skippable first-run setup with Java availability and optional AI-provider configuration checks.
- Moved the default Windows projects folder to the user profile and safely copies legacy projects without deleting their source.
- Pinned the Windows packaging toolchain and generate executable/installer version metadata from the app version.

## Mcode Beta v1.2

- Expanded the plugin wizard with Java/Kotlin selection; the selected language is persisted per project and controls generated source files, Gradle setup, README details, and agent instructions.
- Added Paper/Spigot platform, Minecraft version, and Java version selection to the wizard (retaining existing platform options).
- Added project-folder opening and ZIP export. Exports omit build/cache/VCS output, credential-named paths, common secret files, and small text files containing credential assignments.
- Added a direct **Download README** action for the project's actual generated README.
- Verified multiple file/folder attachments, preview/removal, and bounded, safe text-content loading into the agent context.
- Added an opt-in auto-apply setting that displays the read-only Plan then continues without Plan or per-file diff approval; change history, rollback snapshots, and summaries remain active.
- Preserves the verified Build/Plan approval workflow, AI diff Apply/Reject preview, project change history/rollback, and per-session change summary from v1.1.

## Mcode Beta v1.1

- Added **Build** and **Plan** agent modes. Build implements directly; Plan inspects requirements and the current project using read-only tools, then waits for approval before starting implementation. Plans can be improved or regenerated, and plan decisions are saved in project chat history.
- Added a unified-diff review before AI file changes, with explicit **Apply** and **Reject** actions.
- Added per-project AI change history and session rollback. Reverts check for intervening file edits and refuse conflicting rollbacks rather than overwriting newer work.
- Added a concise per-session **What changed?** summary of file actions and affected systems, with conservatively identified compatibility risks.
