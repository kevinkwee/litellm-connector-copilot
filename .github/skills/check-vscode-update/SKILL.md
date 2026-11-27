---
name: check-vscode-update
description: Decide whether a VS Code release breaks the connector. Use when a VS Code update is announced or has just been installed.
---

# Check a VS Code update

Read-only except for the verified range in `README.md` (step 7), unless the user asks for a fix. Download into a folder under `$env:TEMP`, delete that folder afterwards, and, unless you are fixing the connector, confirm `git status` lists nothing the check added apart from the range update in `README.md`.

## 1. Establish the versions

`<install>` is the VS Code installation folder.

- **Target**: the version named in the request. Without one, it is the installed build when the user says the update is already applied, and otherwise the first entry of `https://update.code.visualstudio.com/api/releases/stable`. A request naming only a minor, such as `v1.147`, takes the newest `1.147.x` entry of that list, or `1.<minor>.0` when that minor has not shipped.
- **Installed**: first line of `code --version`.

The update is pending when the installed build is older than the target. A staged update that has not been applied is pending too, with `<install>/updating_version` holding its commit.

On Windows, when `code` is not on `PATH`, read `resources/app/package.json` inside the commit folder that `<install>/bin/code.cmd` references.

## 2. Resolve the two refs

**Head** is the target. When its tag does not exist yet, use `release/1.<minor>` and then `main`, and say which ref resolved.

**Base** is always older than head:

- the installed build, when it is older than head;
- otherwise the release the user says they upgraded from, when it is older than head;
- otherwise the newest release of the minor before head's minor, for example `1.146.x` for head `1.147.0`. State this assumption in the report.

## 3. Compare the API surface

Read `engines.vscode` and `enabledApiProposals` from `package.json`, and confirm the target satisfies `engines.vscode`. Fetch `vscode.d.ts` and, for each typed proposal, `vscode.proposed.<name>.d.ts` from `https://raw.githubusercontent.com/microsoft/vscode/<head>/src/vscode-dts/`, stripping any `@<version>` suffix from a proposal entry first, then hash-compare each fetched file with its copy in `src/`. Skip the proposals in `CAPABILITY_ONLY_PROPOSALS`, which `scripts/download-api.mjs` lists because they publish no typings.

The `src/vscode*.d.ts` files are a gitignored snapshot of `main` from the last `npm ci`, so a file that differs from head is normal, not automatically a break. Diff the `src/` copy against head for each differing file, then search the connector's sources, not the typings, for every member the diff removes or retypes. A member the connector uses that head lacks or types differently is contract-breaking.

Identical bytes are the proof, and silence in the release notes is not. Repeat the hash comparison against `main` to give early warning about the next release.

## 4. Diff the host contract

A behavior change can ship with no typing change. The host files below are a starting point, not a boundary.

Enumerate each folder the bullets below name at base and at head with `gh api repos/microsoft/vscode/contents/<folder>?ref=<ref>`. Add every file whose name contains `languagemodel` or `byok`, ignoring case, and call such a file a name match. Enumerate `src/vs/workbench/contrib/chat/browser/agentSessions` too. It holds the parent of `agentHost`, so a new sibling folder would otherwise be missed. A subfolder of a bullet's folder that exists at one ref only is new or gone, so list it and apply the same name test to its files.

Download the base copy and the head copy of each bullet file and each name match into the temp folder, diff the base copy against the head copy with `git --no-pager diff --no-index --unified=4`, and read every hunk:

- `src/vs/workbench/api/common/extHostLanguageModels.ts`: every callback VS Code makes into the connector.
- `src/vs/workbench/api/browser/mainThreadLanguageModels.ts`: the renderer side of those callbacks.
- `src/vs/workbench/api/common/extHost.api.impl.ts`: the `vscode` namespace the connector calls, including `registerLanguageModelChatProvider`, `selectChatModels` and the `LanguageModel*Part` constructors.
- `src/vs/workbench/contrib/chat/common/languageModels.ts`: model info validation, configuration defaults, change events.
- `src/vs/workbench/contrib/chat/common/languageModelsConfiguration.ts`: per-group provider configuration.
- `src/vs/workbench/api/common/extHostTypeConverters.ts`, `src/vs/workbench/api/common/extHostTypes.ts` and `src/vs/workbench/api/common/extHost.protocol.ts`: conversion of text, thinking, data, tool-call and usage parts.
- `src/vs/workbench/services/extensions/common/extensionPoints.json`, `src/vs/workbench/services/extensions/common/extensionsRegistry.ts`, `src/vs/workbench/services/extensions/common/extensionManifestPropertiesService.ts` and `src/vs/workbench/services/extensions/common/extensionsProposedApi.ts`: the contribution points and capabilities that still exist, and which `enabledApiProposals` entries are honored.
- `src/vs/platform/extensions/common/extensionsApiProposals.ts` and `src/vs/platform/extensions/common/extensions.ts`: known proposals and the `agentsWindow` capability.
- `src/vs/workbench/contrib/chat/browser/agentSessions/agentHost/agentHostByokLmHandler.ts` and `src/vs/workbench/contrib/chat/browser/agentSessions/agentHost/agentHostLanguageModelProvider.ts`: the renderer handler and model provider on the Agents-window path.
- `src/vs/platform/agentHost/common/agentHostByokLm.ts`, `src/vs/platform/agentHost/common/agentHostClientByokLmChannel.ts`, `src/vs/platform/agentHost/node/byokLmBridgeRegistry.ts`, `src/vs/platform/agentHost/node/copilot/byokLmProxyService.ts` and `src/vs/platform/agentHost/node/copilot/byokResponsesTranslation.ts`: the bridge from the SDK to the provider, including the registry that picks the serving window and the request translation that decides the reasoning effort, tools and input items the connector receives.

Whenever a diff adds an import, including a diff produced by a file that exists only at base, diff the imported file too, wherever it lives, because a new file that changes this path almost always arrives through such an import.

Handle the base-only files first, then every other file this step selected (a bullet file, a name match or an imported file) that has no copy at the other ref:

- a file only at base was renamed, moved or removed. Find the commit with `gh api "repos/microsoft/vscode/commits?sha=<head>&path=<path>&per_page=1"`, then find the entry for that base path in `gh api --paginate repos/microsoft/vscode/commits/<sha> --jq '.files[]'`, under `previous_filename` when the status is `renamed` and under `filename` otherwise. A `renamed` entry's `filename` is the new path, so diff the base copy against it, and repeat the lookup on the new path when that new path is missing at head too. A `removed` entry means the code was deleted or moved into another file of the commit, so check the files the commit `added` first, then search the other patches for the names the base copy exports, and diff the base copy against the file that received them. When no file received them, the removal itself is the difference to classify.
- a file only at head is new, unless a file only at base was renamed to it or the base-only bullet already diffed it. Diff `/dev/null` against it and read it whole.

Then classify every difference, including the rename and removal diffs, as additive, behavior-only or contract-breaking.

## 5. Read the release notes

Fetch `https://raw.githubusercontent.com/microsoft/vscode-docs/main/release-notes/v1_<minor>.md` for every minor from base's to head's, and read the deprecation section of each. Search for `proposed`, `Language Model`, `provider` and `API`.

## 6. Compile only when it means something

`npx tsc -p ./ --noEmit` typechecks against the typings in `src/` and writes nothing. It answers a question about head only when step 3 found `src/vscode.d.ts` and every typed proposal byte-identical to head, so say which case applies.

During the check, do not run `npm run compile`, because its `precompile` step deletes `dist`, `out`, `coverage` and `test-results`, which removes the coverage baseline. Do not cite `npm run test:coverage` as evidence about a stable release either, because `.vscode-test.mjs` runs VS Code Insiders, which is ahead of every stable tag.

## 7. Report

Report one table with a row per check, then the verdict, then what the connector does on any path the release changed. Close with the next action:

- no break: record the range in `README.md`, then upgrade whenever convenient while the update is pending.
- typings differ, but no member the connector uses is missing or retyped at head: `npm run download-api` only brings `src/` up to `main`. Recommend it to the user and do not run it, because `AGENTS.md` permits only the npm scripts it lists. Then record the range in `README.md`.
- contract changed in the host contract check, or in a member the connector uses at head: fix the connector, then `npm run lint`, `npm run format` and `npm run test:coverage`, and record the range in the same change.

When the check passes, meaning the no-break or typings-differ outcome above, record the result in `README.md` under `## Supported VS Code versions`:

- Set the upper bound to head's minor, set the value marked `(oldest still supported)` to base's minor (step 2), and set the check date. Raise the upper bound only when head's minor is newer than the recorded upper bound.
- When base is newer than the recorded upper bound, the releases between them were never compared, so run the check again with base set to the recorded upper bound before recording the range.
- A patch release of a minor the range already covers updates the date and leaves both bounds as they are.

When the check needed a connector fix, record the range in the same change as the fix, and when that fix relies on anything base lacks, set the value marked `(oldest still supported)` to head's minor too. Skip the edit when the user asked for a report only.
