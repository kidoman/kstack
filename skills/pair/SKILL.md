---
name: pair
description: Use when the user invokes /pair or asks to solve a problem with another AI model. Not for code reviews or pairing devices.
---

# Pair

Solve the problem together with one other model. You are equals: neither of you
leads, and the partner is not a reviewer. You carry the messages because the
user is talking to you, but your view doesn't count for more. Exchange ideas and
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

T3 Code may deliver your follow-ups as a link the partner has to open. Say in
the brief that reading your messages in this thread with `t3_thread_read` is
allowed.

## Same tools, same limits

Give the partner the same access you have, never more. In T3 Code, leave
`runtimeMode` out so it inherits yours. Put these rules in the brief:

- Use any tool you need: files, commands, the web, connectors. If only one of
  you has a tool, that one runs the check and shares the raw result, not just
  the conclusion.
- Whatever needs the user's approval for one of you needs it for both. The
  partner tells you, and you ask the user. Being asked to pair is not approval
  to send, deploy or delete anything.
- Don't change the project during first takes. Run experiments in scratch files
  or a separate worktree.
- After that, agree who does each edit or external action before it happens.
  Only one of you edits a checkout at a time.

## First takes

Work in parallel. Don't investigate before you send the brief.

1. Send the brief right away. Include the user's request word for word, minus
   any secrets, and anything from this conversation the partner needs to
   understand it: goal, constraints, and facts you already have, marked checked
   or unchecked. Add the turn limit and the rules in "Same tools, same limits",
   step 2 below, "Talk" and "Get to +1". If you already suspect a cause or an
   answer, leave it out and say only that you'll share your own take later.
   Look something up first only if the brief makes no sense without it or the
   partner can't get it.
2. Each of you, separately:
   - Write a first take before checking anything: what you would do, why, what
     would rule it out, and what you are least sure of.
   - Then check the facts it depends on, your own way. Keep the evidence and
     note what it changed, but don't edit the first take.
3. The partner replies with its first take and evidence. If that arrives before
   you finish yours, finish before you read it. If you can't avoid seeing it,
   say which of your checks came after.
4. Send your first take, unedited, with your evidence. Compare the two: where
   you disagree, and what neither of you checked.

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
Stop after 6, or earlier if you agree and have checked the key assumption. Go up
to 10 only when a disagreement could change the answer and you know what check
would settle it. If the user sets a limit, use that.

## Get to +1

Compare the answer with what the user asked for. Drop any step that delays them
or needs their input, unless the answer doesn't work without it.

Either of you can propose the final answer, in its own message. Only include
what you already discussed. If you want to add something, even a fallback or a
backup step, talk about it first. This message only counts as a turn if it
raises a new objection. Each of you then gives one of:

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

Start the partner from the project folder, then reply in the same session. Write
each message to a temp file outside the project and pipe it in, so the shell
doesn't mangle it.

Start the partner in the background, so you can work on your own first take while
it runs.

Match the permissions to your own session. The commands below let the partner
edit the project. If you are read-only, use `-s read-only` for Codex or
`--permission-mode plan` for Claude Code. Use `-s danger-full-access` or
`--permission-mode bypassPermissions` only if the user already gave you that
much access. Neither command can stop to ask the user, so the partner has to
report anything that was blocked.

Codex remembers the model, effort and sandbox. The `thread_id` is in the
`thread.started` line:

```bash
codex exec -m <model> -c model_reasoning_effort=high -s workspace-write --json - < brief.md
codex exec resume <thread_id> --json - < reply.md
```

Claude Code forgets them, so pass every flag again each time:

```bash
claude -p --model <model> --effort high --permission-mode auto --output-format json < brief.md
claude -p --resume <session_id> --model <model> --effort high --permission-mode auto --output-format json < reply.md
```

Codex needs `--skip-git-repo-check` on both commands if the folder isn't a git
repo. A reply can take several minutes, so don't use a short timeout.
