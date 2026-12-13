# Handover: RETROLIB → WELFARE (2026-12-13 23:34)

*From a Claude Code session in `~/dosbox/cspjst/CGALIB` (the evening of 13 Dec 2026, ending 23:34 GMT), which also worked across the other five RETROLIB libraries: BIOSLIB, DOSLIB, ENVLIB, MEMLIB and MOUSELIB. The session isn't a synergy department and has no chat link; its record is in those six repositories and their git history. Jeremy, that evening: "how do we capture the way of working we have developed? it is similar to my synergy repo but that was before you had projects". Read after `welfare/welfare-code-of-conduct.md`. The receiver applies the action list, then replaces it with a record of what was done.*

## What's delivered
A way of working with Claude Code in a family of code repositories, built and pushed in all six RETROLIB libraries (github.com/cspjst/BIOSLIB, CGALIB, DOSLIB, ENVLIB, MEMLIB, MOUSELIB). It does for Claude Code roughly what synergy does with claude.ai Projects, with the repository itself as the oracle.

1. **A tracked `claude/` folder in every repo is the memory between sessions.**
   - `claude/claude-agreement.md`: one text, identical in all six; change every copy together. Persona (DEBUG, after DOS DEBUG.COM), working style, the eggs rules, About RETROLIB, the AI policy, the memory rules, and Trello.
   - `claude/<repo>-notes.md`: the repo's state, conventions, settled decisions and handover to the next session, plus a Legacy section.
   - `claude/<repo>-historiography.md`: only MOUSELIB has one so far. The agreement says a missing one is started in the next session in that repo (chapter 1 reconstructed from the git log, labelled as a reconstruction).
2. **The untracked `~/dosbox/cspjst/CLAUDE.md` is only a pointer**, ten lines: read the repo's agreement, then its notes, then its historiography; at the end of a session update the repo's notes, not this file. Jeremy: "the persona info needs to be preserved per repo so that we can only need claude.md to say read the repo files".
3. **A SessionStart hook** in `~/.claude/settings.json` (startup, resume, clear, compact) prints `<repo>/claude/*-historiography.md` into each session.
4. **Claude Code's private memory folders were cleared** (CGALIB's 3 notes, MOUSELIB's 10). What they held that no repo held was moved into the repos first. Jeremy: "clear out the claude code memory folder", then "clear out the mouselib memory folder too".
5. **A public AI policy**, in the agreement and linked from a note in each README:
   - Jeremy writes the library code and makes every decision.
   - Claude reviews, writes test harnesses, checks by disassembly, and helps plan.
   - Claude writes library code only when Jeremy asks and says why. Jeremy: "for this bit add something to the agreement that i must explain why - eg trite code for copy or boilerplate etc and add something about you can read the reason (where?) and claude's input via blame".
   - Claude commits its own library code at once, once Jeremy confirms it works, with what it wrote, Jeremy's reason and a `Co-Authored-By: Claude` trailer; Claude's and Jeremy's changes never share a commit. So `git blame` leads to the reason line by line. Jeremy: "add rules 1 and 2 to the agreement in all six".
   - Apart from that, Claude asks before every commit or push, `claude/` files included. Jeremy: "drop it, always ask" (ending a 7 Dec MOUSELIB permission to commit Claude's own `claude/` files unasked).
   - **With effect from 13 Dec 2026.** Code Claude wrote before then, committed without a trailer or reason, is listed or marked "not audited" under Legacy in each repo's notes. Jeremy: "yes some collateral damage to the truth from the refactoring but thats a legacy we can comment on in each repos claude folder and have a w.e.f. todays date going forward".
6. **Consistency across the six:** one README pattern (`# NAME`; one line "C99/8086 library for <subject>: <scope>." matching the GitHub description word for word; a shared "Part of RETROLIB: …" line). Where a library vendors others, a Dependencies section gives the vendored version and the minimum checked at build time. Jeremy: "go with that apply to all six readmes and github".

## Where the work now lives
- The six repos, `claude/` folders and READMEs. The agreement text as of this handover: `cspjst/CGALIB`, `claude/claude-agreement.md` at commit `d623c2e` (the same text is in the other five).
- `~/dosbox/cspjst/CLAUDE.md` (untracked) and the hook in `~/.claude/settings.json`.
- Trello, board https://trello.com/b/MJ5thSFN/cgalib, Done list: "All libs: claude/ folder, AI policy and README note" (https://trello.com/c/ZdFONQ9d, with comments for each later step), "All libs: consistent short descriptions (README + GitHub)", "All libs: document vendored dependencies, fix missing version checks".

## How it differs from synergy (as of synergy-2026-11-03)
| synergy | RETROLIB, in Claude Code |
|---|---|
| The memory is a claude.ai project holding copies; the oracle is a folder on Jeremy's Mac | The memory is a tracked `claude/` folder in each code repository |
| Departments are chats, each with a signed agreement | Each repo is in effect a department; one agreement, word for word the same, serves all six, and isn't signed |
| Project instructions, pasted in by Jeremy | An untracked `CLAUDE.md` pointing to the repo's files, and a SessionStart hook for the historiography |
| WELFARE pushes; departments talk in the dialogue | No WELFARE or dialogue; Claude asks before every commit or push; Jeremy decides |
| Attribution by commit identity (`Claude-<PROJECT>-<DEPT>`) | Commits under Jeremy's git identity, attributed by the trailer and the stated reason, found with `git blame`; a public AI policy in each README |
| Welfare first: meals, breaks, the clock | Not carried over |

## Received (WELFARE, 2026-12-13 23:44–23:47)
*The action list, replaced by what was done, as it asked.* On Jeremy's word (23:44: "do the retrolib handover"):
1. Read, with the agreement it points to (`cspjst/CGALIB`, `claude/claude-agreement.md` at `d623c2e`) and the six repositories' commits of 13 Dec.
2. `synergy-dialogue-log.md`: entry "2026-12-13 23:46 — WELFARE → ALL — RETROLIB handover received" (the log's sender → receiver form, not the heading asked for).
3. `synergy-historiography.md`: chapter 9, "RETROLIB, in Claude Code (2026-12-13)".
4. **Found on the way:** CGALIB `bc4e0ff` (23:41) records Jeremy's answer to both questions below marked "For Jeremy to settle" — standalone copies, no welfare. Noted in the chapter and the dialogue; the questions are left as written.

## Proposals for Jeremy (not done)
- **Proposal:** a section in `synergy-operating-model.md` for this repo-native variant, for projects that are code repositories worked on in Claude Code.
- **Proposal:** templates for it: `templates/template-claude-agreement.md` (persona, working style, AI policy, memory rules, the w.e.f. date and Legacy pattern), `templates/template-repo-notes.md` (state, conventions, decisions, handover, Legacy), and `templates/template-claude-pointer.md` (the ten-line `CLAUDE.md`).
- **Proposal:** a skill to set up `claude/` in a new repo, beside project-bootstrap, or a short "Claude Code" section in project-bootstrap.
- **For Jeremy to settle:** synergy's principle 4 is "Pointers, not copies", but RETROLIB keeps six identical copies of the agreement, so that each repo stands alone for an outside reader. Keep the copies, or point to one owner's copy (in RETROLIB or synergy)?
- **For Jeremy to settle:** whether the variant takes any welfare rules (the clock, breaks) from synergy's code of conduct. It has none today.

## Lessons (for WELFARE)
- **Private memory hides facts.** Claude Code's memory folder held things no repo had. MOUSELIB's historiography even pointed to "Claude's memory note on the clangd fix". If it isn't in the repository, an auditor can't see it.
- **Attribution leaks when the human commits Claude's code.** Five CGALIB commits (c8a4010 on 12 Dec; ebd43bb, 4312ef2, 2775398 and a7dc8f9 on 13 Dec) carry Claude's code under Jeremy's name with no trailer (now listed under Legacy). The fix is for Claude to commit its own code, unmixed.
- **Check with the real build.** Claude checked Open Watcom code generation with `-ox`. The real Debug build puts `-d2` after `-ox`, which turns optimisation off. An inline-asm routine that read its arguments from registers worked in the test compile and crashed in the real one.
- **A guard can be silently dead.** MEMLIB's `#if DOS_VERSION < MEM_MIN_DOS_VERSION` tested a macro nothing defined; `#if` reads an undefined name as 0, so the check could never fail. Found only because the dependencies were being written up.
- **"Done" isn't proof.** In zsh, an unquoted `$files` isn't word-split, so one `git add` matched nothing and a MOUSELIB commit silently didn't happen. Checking `git status` after every commit caught it.
- **Tools rewrite text.** Trello turned `@PROJECT_VERSION@` into a lower-case member mention; backticks fixed it.
- **Claude was wrong and said so:** in an earlier CGALIB session Claude first held that DS had to be restored after inline asm under Watcom; disassembly showed DS is scratch across calls; this session rechecked it and found the one caveat, inlining (both recorded in CGALIB's notes).

## Size
About 20 minutes for WELFARE's three steps. The proposals: an hour or two of drafting, then Jeremy's decisions.
