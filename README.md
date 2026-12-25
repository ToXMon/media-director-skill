# media-director skill (v3)

Direct high-quality AI media, film and images, from no idea to a perfected prompt, on any harness that can generate media.

A director's workflow, not a prompt library: excavate the idea, lock it into a checkable brief, generate cheap stills first, judge them with a separate eye, and only then spend on motion. Harness-agnostic: works with AdaL, Gemini, Claude Code / Codex / Antigravity, or your own self-hosted media agent.

## The spine

Phases 0-7: excavate the idea -> the brief card -> the lookbook -> prompt craft -> cheap batches under a cap -> a separate judge with typed PASS/RETRY verdicts -> iterate worst-part-first -> the taste ledger.

## What's new in v3

Folded in the realism rules from Billel's [AI Realism using Muse 2 guide](https://x.com/billelxyz/status/2134231591895322866):

- **Judge rubric for video.** Six realism checks, any fail is a RETRY: nobody performs for the camera; the camera has an operator with named flaws; details are specific and worn; the background stays alive; the sound is the room's sound; the character is locked by the sheet.
- **Brief additions.** "Who is filming" (operator + specific flaws), "leave the background alive", and the ending stops mid-life, never on a final pose.
- **Reference rule.** One photo per faithful element plus one dedicated close-up per small detail; character sheets are identity only.
- **Cost row.** Soul 2.0 character sheets under a cent; Muse Video 2 at $0.04/second on fal.

## Install

- **AdaL:** drop `SKILL.md` into AdaL's skills.
- **Claude Code / Codex / Antigravity:** put it at `.claude/skills/media-director/SKILL.md` (or include it in `AGENTS.md`) and invoke by name.
- **Chat models (Gemini, etc.):** paste the file as context and walk the phases.
- **Self-hosted agent:** embed the phases as the system brief, implement the Review schema as typed output, keep the caps and gates in your tool layer.

## Sources

Jodie Foster MasterClass (directing), DataTalks.Club Production AI Agents Module 2 (brief cards, keyframe batching, typed judge verdicts, gates in code), AdaL blog (remake, context, iteration), and Billel's Muse 2 realism guide.

License: MIT.
