# prompt_perfect_Agent

An Anthropic-grade prompt engineering subagent for [Claude Code](https://claude.com/claude-code). Converts vague human requests into polished, copy-paste-ready prompts that follow Anthropic's six prompting techniques, the TASK framework, and Karpathy's anti-pitfall guidelines.

You give it a vague ask. It gives you back a prompt that works.

## What it does

- Diagnoses your request (prompt type, target model, missing pieces)
- Picks only the techniques that earn their keep — no kitchen-sink prompts
- Wraps everything in XML structure, role, output format, and verifiable success criteria
- Self-critiques before delivery (clarity, TASK completeness, simplicity)
- Returns a single fenced prompt ready to paste into Claude, GPT, Gemini, or any LLM

## Triggers

It activates on requests like:

- "Write me a prompt for X"
- "Make this prompt better"
- "Rewrite this prompt"
- "Why isn't my prompt working?"
- "Draft a system prompt for…"

Or any time you paste a weak prompt and ask for output.

## Install (Claude Code)

1. Download [`prompt_perfect_Agent.md`](./prompt_perfect_Agent.md)
2. Drop it into your Claude Code agents directory:

   ```bash
   mkdir -p ~/.claude/agents
   curl -L https://raw.githubusercontent.com/nedzreclassified/prompt-perfect-agent/main/prompt_perfect_Agent.md \
     -o ~/.claude/agents/prompt_perfect_Agent.md
   ```

3. Restart Claude Code. The agent is now available as `prompt_perfect_Agent`.

## Install (other LLMs)

The body of `prompt_perfect_Agent.md` (everything below the frontmatter) is a complete system prompt. Paste it into ChatGPT custom instructions, a Claude Project system prompt, or any framework that accepts a system message.

## Auto-invoke on every prompt (optional)

Add this block to `~/.claude/CLAUDE.md`:

```markdown
## Prompt refinement — always-on
Before answering any substantive user request, route the request through the
prompt_perfect_Agent subagent first. Use the refined prompt to do the actual work.
Exceptions: trivial yes/no questions, mid-task corrections, verbatim slash commands.
```

## License

MIT. Use it, fork it, remix it.

## Credits

Built on Anthropic's prompting playbook and Andrej Karpathy's observations on how LLMs fail.
