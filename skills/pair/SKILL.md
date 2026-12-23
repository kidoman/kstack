---
name: pair
description: Use when the user invokes /pair or asks to solve a problem with another AI model. Not for code reviews or pairing devices.
---

# Pair

Solve the problem together with one other model. The partner is not a
reviewer. Exchange ideas and challenge each other, the way two extremely
intelligent humans would, until you can both give the answer a confident `+1`.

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
Elsewhere, use a native subagent and keep going with the same one.
Never make up the partner's replies.

T3 Code may deliver your follow-ups as a link the partner has to open. Say in
the brief that reading your messages in this thread with `t3_thread_read` is
allowed and doesn't count as an external action.

## First takes

1. Before you contact the partner, write down your first take: what you would
   do, why, what would rule it out, and what you are least sure of.
2. Check the facts the answer depends on. Then send the partner a brief with
   the goal, constraints, evidence (marked checked or unchecked), open
   questions, turn limit, and the "Talk" and "Get to +1" rules below. No
   secrets.
3. In the same brief, ask for their first take on those same four points. Say
   you have one too, but don't hint at what it is. If you already worked out
   the cause or the answer, leave that out. Tell them not to start subagents,
   edit files, or take external actions unless you split that work.
4. Once they reply, share yours without editing it.

## Talk

- Keep messages to about 150 words and one or two points. The brief, first
  takes and final answer can be longer.
- Respond to what the other model said before adding something new.
- Build on each other's ideas. Rough ideas are fine, just say if it's a hunch.
- Disagree plainly. If you change your mind, say what changed it.
- Use whatever skills and tools you have. Split up the checks and bring back
  evidence the other model can verify.
- If you disagree, run the smallest check that would settle it. If you agree
  right away, test the assumption you both rely on most.

A turn is one message from you and one reply. The brief starts the first one.
Stop after 6, or earlier if you agree and have checked the key assumption. Go up
to 10 only when a disagreement could change the answer and you know what check
would settle it. If the user sets a limit, use that.

## Get to +1

Compare the answer with what the user asked for. Drop any step that delays them
or needs their input, unless the answer doesn't work without it.

Send the final answer in its own message. Only include what you already
discussed. If you want to add something, even a fallback or a backup step, talk
about it first. This message only counts as a turn if it raises a new
objection. The partner replies with one of:

- `+1`, why, the weakest assumption left, and whether it was checked or only
  argued.
- An objection, and what would resolve it.

Give your own `+1` or objection the same way. If there is a cheap check for the
weakest assumption, run it before you finish. If the answer changes, ask for the
`+1` again.

If you can't agree, don't force it. Give the user your recommendation, the
strongest objection, and what would settle it.

## Tell the user

Start with the answer and the weakest assumption left. End with one or two
sentences on the pairing: who you paired with, at what effort, whether you both
gave it a `+1`, and what the discussion changed. Skip the transcript.
