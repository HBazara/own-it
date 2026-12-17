# own-it

A Claude Code skill that keeps you in charge of what you build with AI.

When someone asks "how does it work?" or "why did you build it that way?", the answer shouldn't be "I don't know, Claude built it." This skill makes Claude build *with* you instead of *for* you:

- **Before building:** what it needs from you, the real options with their cost and risk, and your pick before its recommendation.
- **While building:** a one-line note whenever the plan changes, and why.
- **After building:** a short ownership brief. It starts with a 30-second version. Then it covers what it is and why it's worth it, how it works, how we know it works, why this way, a plain explanation for a customer, risks and how to switch it off, and the questions you'll likely get. It ends with one question for you to answer and one small change for you to try.

It scales with impact: it stays out of quick questions and adds a few lines to small changes. The full brief is for real builds and for any change that spends money, touches customer data or is hard to undo. Say "just build" when you're in a hurry, or "teach me" when you want to learn more.

## Install

Copy the `own-it` folder into your Claude skills folder: `~/.claude/skills/` (or `$CLAUDE_CONFIG_DIR/skills/` if you set one), or `.claude/skills/` inside a project to use it only there. You can also run it on existing work with `/own-it <what to explain>`.

Claude usually picks it up on its own when you plan or build. To make that reliable, add this line to `~/.claude/CLAUDE.md`:

```
- Whenever we plan, design, build or change something together, use the `own-it` skill (sized to the impact of the work), and finish every build with its ownership brief.
```

Briefs are saved, if you agree, in `~/build-notes/`, along with a `concepts.md` that grows as you learn, so explanations get shorter over time.

## The eight questions

Built around the questions Mike Burger (Headquarters for AI) asks while building with AI:

1. What do you need from me to build this?
2. Why did you do it that way?
3. What options did we have? Why is this the best one?
4. Could we have considered an alternative approach?
5. Explain it so I could walk a customer through it.
6. Document it so it's simple and easy to understand.
7. What are the risks of what we built?
8. What questions might I get about this solution?

Also inspired by ideas in [mattpocock/skills](https://github.com/mattpocock/skills) and Cursor's [plugins](https://github.com/cursor/plugins).

## License

MIT
