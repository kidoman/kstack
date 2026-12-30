# kstack

The agent skills I wrote for myself, cleaned up so anyone can use them. There is
only one right now.

## Skills

| Skill | Say | What it does |
|---|---|---|
| `pair` | `/pair` | Makes your current model solve a problem together with a model from another provider, instead of just using it as a reviewer. |

## pair

```
/pair
/pair with fable 5.2 high to figure out the details
validate our current testing trajectory with /pair before we go too far down the wrong branch
```

In Codex, use `$pair`.

Neither model leads. Both start at the same time with the same access, and each
writes its own answer and checks its own facts before seeing the other's. Then
they talk it out in short messages, split up any open checks, and stop when both
can give the same answer a confident `+1`. If they can't agree, you get both
positions and what would settle it.

The partner can do whatever your current session can, including editing files.

If you don't name a model, yours picks its own partner and tells you why.

### When to use it

You probably don't need this for 99% of the problems you throw at AI. But when
it's useful, it's damn nifty.

It is not supposed to replace the human in the loop. It just makes it a tad more
likely that you hit the bullseye, or get as close as possible, on the first try.
Two models can both give a `+1` and still be wrong about what you want, so you
still make the call.

- **Good for:** finding out why something is broken, designs that are hard to
  undo, and decisions where a mistake is expensive.
- **Skip it for:** simple choices, like what price to list something at. Both
  models usually start with the same answer.

## Install

```bash
git clone https://github.com/kidoman/kstack

# Claude Code
mkdir -p ~/.claude/skills && cp -R kstack/skills/* ~/.claude/skills/

# Codex
mkdir -p ~/.agents/skills && cp -R kstack/skills/* ~/.agents/skills/
```

## Requirements

`pair` needs a way to run another provider's model. I use
[T3 Code](https://github.com/pingdotgg/t3code), and that's what I built it for.
You can pick any model, watch the two of them talk, and step in.

It also works from plain Claude Code if you have the Codex CLI installed and
logged in. The other way round, with Codex talking to Claude Code, should work
too, but I haven't tried it.

## Thanks

To Theo for [tstack](https://github.com/t3dotgg/tstack). This repo copies its
layout, and the turn limit in `pair` comes from his `sol-loop`.

## License

[MIT](LICENSE)
