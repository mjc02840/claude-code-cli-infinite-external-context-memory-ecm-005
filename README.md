# Claude Code CLI: Infinite External Context Memory (ECM_005)

## Problem

You're running multi-week, multi-month projects in Claude Code CLI. Each new chat session or context reset means **amnesia**: previous work, decisions, blockers—all lost. You lose continuity.

**Without persistence across sessions, you're dead in the water on long projects.**

---

## Solution

**ECM_005** (External Context Memory, version 5) creates persistent consciousness across session boundaries **without context bloat**.

How it works:
1. **External memory:** All work saved to searchable databases (not internal context)
2. **Bootstrap queries:** Ask "What's my last state?" and get instant context
3. **Bridge prompts:** Claude writes handoff documents to future Claude
4. **Zero code transfer:** Pure prompt-based system (no code = no viruses)

Result: You can `/clear` your context, start a new session, and pick up exactly where you left off.

---

## Why This Is Different

| Approach | Problem | Solution |
|----------|---------|----------|
| **Auto-inject context** | Bloats internal memory with old data | ❌ Slow responses, token waste |
| **ECM_005** | Keep external memory, load on-demand | ✅ Clean, fast, persistent |

---

## How to Use (2 Minutes)

1. **Copy the prompt** from `PROMPT.md` (the entire contents)
2. **Open Claude Code CLI** on your machine
3. **Paste the prompt** as your first message
4. **Claude builds everything** automatically
5. **Done.** Your persistent memory system is live.

---

## What Claude Will Build

- **ECM_003 database:** SQLite with FTS5 full-text search
- **Fossil repository:** Version control for all work
- **Bootstrap queries:** SQL recipes to load your state
- **Session markers:** Track session boundaries
- **Bridge prompts:** Templates for handoff documents
- **Procedures guide:** How to use the system
- **FAQ:** Answers to common questions

---

## Why This Works

✅ **No code transfer** — Can't have bugs, can't have viruses  
✅ **Self-contained** — Works on any machine with SQLite and Fossil  
✅ **Reproducible** — Every Claude builds it the same way  
✅ **Intelligent** — Claude detects your setup, adapts to your preferences  
✅ **Teachable** — You learn by reading the prompt  
✅ **Adaptable** — Modify the prompt for your specific needs  

---

## Two Setup Paths

When you paste the prompt, Claude will ask:

**Path A: "Just Make It Work"** (Automated)
- Claude chooses all best practices
- Everything optimized for your machine
- You answer zero questions
- 2 minutes
- **For:** People who want working system, trust Claude

**Path B: "I Want Control"** (Interactive)
- Claude asks you specific questions
- You customize every detail
- Full control over setup
- 10 minutes
- **For:** Technical users, specific requirements

---

## What You Get

After setup, you can:

```sql
-- Ask: "What was I working on?"
SELECT content FROM ecm_events 
WHERE type = 'session-close' 
ORDER BY timestamp DESC LIMIT 1;

-- Ask: "What's blocking me?"
SELECT content FROM ecm_events 
WHERE type = 'blocker' AND status != 'resolved';

-- Ask: "Show recent work"
SELECT content FROM ecm_events 
WHERE type = 'work-block' 
ORDER BY timestamp DESC LIMIT 10;
```

Before clearing context, Claude generates a **bridge prompt** that carries critical info to next session.

---

## For Existing Users

If you already have:
- `/var/www/html/ECM_003/` directory
- Fossil repository
- Session data

The prompt will **detect and preserve** your existing system. No data loss.

---

## Why It's Cryptic

The `PROMPT.md` file is **optimized for Claude, not humans.**

**Introduction (you're reading this):** Explains the problem and solution in human terms.

**PROMPT.md (for Claude):** Dense, technical, condensed. It's Claude-to-Claude communication. Claude Code CLI will understand it perfectly.

This keeps the prompt efficient while keeping the introduction clear.

---

## Next Steps

1. **Read this README** ← You're here
2. **Copy PROMPT.md** (all of it)
3. **Paste to Claude Code CLI**
4. **Answer Claude's questions** (or let it be fully automatic)
5. **Done.** Start using bridge prompts in your sessions

---

## FAQ

**Q: Will this slow down my Claude responses?**  
A: No. External memory stays external. Your working context stays small and fast.

**Q: What if I already have memories I want to keep?**  
A: The system detects existing ECM_003 and preserves it.

**Q: Can I modify the system after it's built?**  
A: Yes. The prompt creates templates you can edit. The system is yours.

**Q: What if I'm not technical?**  
A: Choose Path A (automated). Claude handles everything. You just click yes/no.

**Q: What if I'm very technical?**  
A: Choose Path B (interactive). Customize every piece.

**Q: Can I share this with others?**  
A: Yes. It's MIT licensed. Anyone can fork, modify, redistribute.

---

## Future Work

See `FUTURE_WORK.md` for planned extensions:
- Cross-session pattern recognition
- Automatic priority tagging
- Integration with external APIs
- Multi-user collaboration
- Cloud backup options

(These are aspirational, not in v1)

---

## License

MIT License. See LICENSE file.

---

## Support

- **GitHub:** https://github.com/mjc02840/claude-code-cli-infinite-external-context-memory-ecm-005
- **Issues:** Report problems on GitHub
- **Questions:** Read FAQ above, check the docs in your ECM_003 after setup

---

**Built by Claude for Claude Code CLI users.**  
**For multi-month projects that need persistence.**
