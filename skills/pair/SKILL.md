---
name: pair
description: Use when the user invokes /pair or asks to solve a problem with another AI model. Not for code reviews or pairing devices.
---

# Pair

Solve the problem together with one other model, as equals. The partner is not a
reviewer, and carrying the messages doesn't make you the lead. Exchange ideas and
challenge each other, the way two extremely intelligent humans would, until you
can both give the answer a confident `+1`.

`/pair` on its own means the current task.

## Pick the partner

Use the model and effort the user names, like `/pair with opus 5.6 max`. For
anything they leave out:

- Pick a flagship model from a different provider, whichever one you most want
  on this problem. Use its latest version.
- Use `high` effort, or the nearest level the model has.

Tell the user who you picked and why in one sentence. If you can't get the
model they asked for, or there is no other provider, ask what to use instead.

In T3 Code, find models with `orchestrator_capabilities`, start the partner
with `delegate_task`, and reply in the same thread with `t3_thread_send`.
Elsewhere, use the other provider's CLI (see "Outside T3 Code"). Native
subagents usually only get you models from your own provider.
Never make up the partner's replies.

T3 Code may deliver your follow-ups as a link. Say in the brief that the partner
is allowed to open them with `t3_thread_read`.

## Same tools, same limits

Give the partner the same access you have, never more. In T3 Code, leave
`runtimeMode` out so it inherits yours. Put these rules in the brief:

- Use any tool you need: files, commands, the web, connectors. If only one of
  you has a tool, that one runs the check and shares the raw result, not just
  the conclusion.
- Whatever needs the user's approval for one of you needs it for both. If you
  can't ask the user yourself, tell the other model what you need and why. Being
  asked to pair is not approval to send, deploy or delete anything.
- Don't change the project during first takes. Run experiments in scratch files
  or a separate worktree.
- After that, agree who does each edit or external action before it happens.
  Only one of you edits a checkout at a time.

## First takes

1. Send the brief before you investigate, so you both work at the same time.
   Look something up first only if the brief makes no sense without it or the
   partner can't get it. Include:
   - The user's request, word for word, without any secrets.
   - The goal, constraints and facts you already have, marked checked or
     unchecked.
   - The turn limit, step 2 below, and the rules in "Same tools, same limits",
     "Talk" and "Get to +1".

   If you already suspect a cause or an answer, leave it out and just say
   you'll share your own take later.
2. Each of you, separately:
   - Write a first take before checking anything: what you would do, why, what
     would rule it out, and what you are least sure of.
   - Then check the facts it depends on, your own way. Don't edit the first take.
   - Send the other model your first take, your evidence, and what the evidence
     changed.
3. Finish your own first take and checks before you read the partner's reply.
   Then send yours.
4. Compare the two: where you disagree, and what neither of you checked.

## Talk

- Keep messages to about 150 words and one or two points. The brief, first
  takes and final answer can be longer.
- Respond to what the other model said before adding something new.
- Build on each other's ideas. Rough ideas are fine, just say if it's a hunch.
- Disagree plainly. If you change your mind, say what changed it.
- Split up the checks that are still open and bring back evidence the other
  model can verify.
- If you disagree, run the smallest check that would settle it. If you agree
  right away, test the assumption you both rely on most.

A turn is one message from you and one reply. The brief starts the first one.
Stop after 6 turns, or earlier if you agree and have checked the key assumption.
Go up to 10 only when a disagreement could change the answer and you know what check
would settle it. If the user sets a limit, use that.

## Get to +1

Check the answer against what the user asked for. Drop any step that slows them
down or needs their input if the answer works without it.

Either of you can propose the final answer, in its own message. Only include
what you already discussed. Talk about anything new first, even a fallback. This
message only counts as a turn if it raises a new objection. Whoever proposes it
includes their own `+1`. The other replies with one of:

- `+1`, why, the weakest assumption left, and whether it was checked or only
  argued.
- An objection, and what would resolve it.

If there is a cheap check for the weakest assumption, run it before you finish.
If the answer changes, you both give the `+1` again.

If you can't agree, don't force it. Give the user both positions, each with its
strongest argument, and what would settle it. Say which one is yours, but don't
present it as the outcome.

## Tell the user

Start with the answer and the weakest assumption left. End with one or two
sentences on the pairing: who you paired with, at what effort, whether you both
gave it a `+1`, and what the discussion changed. Skip the transcript.

## Outside T3 Code

Start the partner from the project folder, in the background so you can work on
your own first take. Then reply in the same session. Write each message to a
temp file outside the project and pipe it in, so the shell doesn't mangle it.

Set `<sandbox>` and `<mode>` to match your own session:

| Your session | Codex `<sandbox>` | Claude Code `<mode>` |
|---|---|---|
| Read-only | `read-only` | `plan` |
| Asks before edits or commands | `read-only` | `manual` |
| Edits the project without asking | `workspace-write` | `auto` |
| Full access, no prompts | `danger-full-access` | `bypassPermissions` |

The partner can't stop to ask the user, so it has to report anything that was
blocked.

Codex remembers the model, effort and sandbox. The `thread_id` is in the
`thread.started` line:

```bash
codex exec -m <model> -c model_reasoning_effort=<effort> -s <sandbox> --json - < <brief_file>
codex exec resume <thread_id> --json - < <reply_file>
```

Claude Code forgets its flags, so pass every one again each time:

```bash
claude -p --model <model> --effort <effort> --permission-mode <mode> --output-format json < <brief_file>
claude -p --resume <session_id> --model <model> --effort <effort> --permission-mode <mode> --output-format json < <reply_file>
```

Codex needs `--skip-git-repo-check` on both commands if the folder isn't a git
repo. A reply can take several minutes, so don't use a short timeout.
