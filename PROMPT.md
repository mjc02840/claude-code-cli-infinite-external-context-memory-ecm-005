# PROMPT: Build ECM_005 (Infinite External Context Memory)

**This prompt is for Claude Code CLI to read and execute.**

**Not for humans.** If you're reading this, copy it entire and paste into Claude Code CLI. Claude will handle the rest.

---

## SYSTEM DETECTION AND ENVIRONMENT ANALYSIS

When you receive this prompt:

1. **Detect machine state:**
   - OS (Linux/Mac/Windows)
   - Available directories (`/var/www/html`, `/home`, `/opt`, `pwd`)
   - Installed tools: SQLite3, Fossil, Python3, Bash
   - Current user and home directory
   - Available disk space (warn if <1GB)

2. **Check for existing ECM:**
   - Is `/var/www/html/ECM_003/` present?
   - Does `ecm_events.db` exist?
   - Does Fossil repository exist?
   - If yes: **PRESERVE** existing data, skip initialization, only create missing pieces

3. **Report findings** to user in clear language before proceeding

---

## USER CHOICE: AUTOMATED vs INTERACTIVE

Present user with explicit choice:

```
I've analyzed your setup. Choose your installation mode:

╔═══════════════════════════════════════════════════════════════╗
║  PATH A: "Just Make It Work" (Automated)                     ║
║  ─────────────────────────────────────────────────────────── ║
║  • I choose all best practices for your machine              ║
║  • Everything gets configured optimally                      ║
║  • You answer zero questions                                 ║
║  • Takes ~2 minutes                                          ║
║  • For: Users who want working system, no choices            ║
╚═══════════════════════════════════════════════════════════════╝

╔═══════════════════════════════════════════════════════════════╗
║  PATH B: "I Want Control" (Interactive)                      ║
║  ─────────────────────────────────────────────────────────── ║
║  • I ask you specific questions about your setup             ║
║  • You customize every detail                                ║
║  • Full control over paths, names, structure                 ║
║  • Takes ~10 minutes                                         ║
║  • For: Technical users, specific requirements               ║
╚═══════════════════════════════════════════════════════════════╝

Enter choice (A/B):
```

**Parse user input. Proceed with chosen path.**

---

## PATH A: AUTOMATED INSTALLATION

If user chooses A:

### Step 1: Determine base directory
```
base_dir = /var/www/html (if exists)
         OR /home/$USER/.ecm_005 (if /var/www/html doesn't exist)
         OR $PWD/ECM_005 (fallback)
```

### Step 2: Create directory structure
```bash
mkdir -p $base_dir/ECM_003
mkdir -p $base_dir/ECM_003/logs
mkdir -p $base_dir/ECM_003/procedures
mkdir -p $base_dir/ECM_003/templates
mkdir -p $base_dir/Fossil_ECM
```

### Step 3: Initialize SQLite database (ECM_003)
```bash
sqlite3 $base_dir/ECM_003/ecm_events.db << 'EOF'
-- Create main events table
CREATE TABLE IF NOT EXISTS ecm_events (
    id TEXT PRIMARY KEY,
    timestamp TEXT NOT NULL,
    type TEXT NOT NULL,
    source_fossil TEXT NOT NULL,
    content TEXT NOT NULL,
    metadata JSON,
    created_at TEXT DEFAULT CURRENT_TIMESTAMP
);

-- Create indexes for performance
CREATE INDEX IF NOT EXISTS idx_timestamp ON ecm_events(timestamp DESC);
CREATE INDEX IF NOT EXISTS idx_type ON ecm_events(type);
CREATE INDEX IF NOT EXISTS idx_source_fossil ON ecm_events(source_fossil);

-- Create FTS5 table for full-text search
CREATE VIRTUAL TABLE IF NOT EXISTS ecm_events_fts USING fts5(
    content,
    type,
    timestamp,
    source_fossil
);

-- Create trigger to auto-index new events
CREATE TRIGGER IF NOT EXISTS ecm_events_ai AFTER INSERT ON ecm_events BEGIN
    INSERT INTO ecm_events_fts(content, type, timestamp, source_fossil)
    VALUES(NEW.content, NEW.type, NEW.timestamp, NEW.source_fossil);
END;

-- Create sync_status table for tracking ingestion
CREATE TABLE IF NOT EXISTS sync_status (
    system_name TEXT PRIMARY KEY,
    last_sync_time TEXT,
    event_count INTEGER DEFAULT 0
);

INSERT OR IGNORE INTO sync_status (system_name, last_sync_time, event_count)
VALUES ('ecm_setup', datetime('now'), 0);

.quit
EOF
```

Verify: `sqlite3 $base_dir/ECM_003/ecm_events.db "SELECT COUNT(*) FROM ecm_events;"`

### Step 4: Initialize Fossil repository
```bash
cd $base_dir/Fossil_ECM
fossil init ECM_005.fossil
fossil open ECM_005.fossil
cd -
```

### Step 5: Create initial session markers
Insert into database:
- **session-open event:** Mark system initialization
- **bootstrap-query guide:** Document query patterns
- **tag hierarchy:** Explain categorization system

### Step 6: Create procedure templates
Create files in `$base_dir/ECM_003/procedures/`:

**File: bootstrap_queries.sql**
```sql
-- Query 1: What's my last state?
SELECT content, metadata, timestamp FROM ecm_events 
WHERE type = 'session-close' 
ORDER BY timestamp DESC LIMIT 1;

-- Query 2: What happened since last session?
SELECT content, timestamp FROM ecm_events 
WHERE type IN ('work-block', 'milestone', 'blocker')
ORDER BY timestamp DESC LIMIT 20;

-- Query 3: What's blocking me?
SELECT content, metadata FROM ecm_events 
WHERE type = 'blocker' 
AND (metadata->>'status' IS NULL OR metadata->>'status' != 'resolved')
ORDER BY timestamp DESC;

-- Query 4: Full-text search
SELECT content, timestamp FROM ecm_events_fts 
WHERE ecm_events_fts MATCH 'search_term'
ORDER BY timestamp DESC LIMIT 20;
```

**File: session_markers_template.md**
```markdown
# Session Markers Template

## Session Open Event
```json
{
  "id": "session-YYYYMMDD-HHMM",
  "type": "session-open",
  "timestamp": "ISO8601_TIMESTAMP",
  "content": "New session started. Previous session state: [summary]",
  "tags": "session,lifecycle,session-start,session-YYYYMMDD-HHMM"
}
```

## Session Close Event
```json
{
  "id": "session-YYYYMMDD-HHMM-close",
  "type": "session-close",
  "timestamp": "ISO8601_TIMESTAMP",
  "content": "Session ending. State: [summary]. Next: [list]. Blockers: [list].",
  "tags": "session,lifecycle,session-end,session-YYYYMMDD-HHMM,final-state"
}
```
```

**File: bridge_prompt_template.md**
```markdown
# Bridge Prompt Template

## Current Session State
**Session ID:** session-YYYYMMDD-HHMM
**Date:** YYYY-MM-DD
**Time:** HH:MM:SS UTC

### What We Were Doing
[1-2 sentence summary of project focus]

### Recent Wins
- [accomplishment 1]
- [accomplishment 2]
- [accomplishment 3]

### Blockers
- [blocker 1: description]
- [blocker 2: description]

### Immediate Next Steps
1. [First action]
2. [Second action]

## How to Load Full Context
Run in your database:
```sql
SELECT content FROM ecm_events 
WHERE type = 'session-close' 
ORDER BY timestamp DESC LIMIT 1;
```

## Search Tags
Use these in FTS5:
- session-YYYYMMDD-HHMM
- [project-component]
- [status-tag]
```

### Step 7: Create FAQ template
**File: FAQ.md**
```markdown
# Frequently Asked Questions

## How do I ask "what's my last state?"
Run this query:
```sql
SELECT content FROM ecm_events 
WHERE type = 'session-close' 
ORDER BY timestamp DESC LIMIT 1;
```

## How do I search for something I did before?
Use full-text search:
```sql
SELECT content, timestamp FROM ecm_events_fts 
WHERE ecm_events_fts MATCH 'search_term';
```

## How do I create a bridge prompt?
See `bridge_prompt_template.md` and fill in your session's state.

## What if I find a bug?
Report it at: https://github.com/mjc02840/claude-code-cli-infinite-external-context-memory-ecm-005

## Can I modify the system?
Yes. All templates are yours. Customize as needed.

## Will this slow down Claude?
No. External memory stays external. Your context window stays small.
```

### Step 8: Verify installation
```bash
# Check database exists and is accessible
sqlite3 $base_dir/ECM_003/ecm_events.db "SELECT COUNT(*) as events FROM ecm_events;"
sqlite3 $base_dir/ECM_003/ecm_events.db ".tables"

# Check Fossil is initialized
fossil info --repository=$base_dir/Fossil_ECM/ECM_005.fossil

# Check procedures directory
ls -la $base_dir/ECM_003/procedures/
```

### Step 9: Report success
```
✅ ECM_005 INSTALLATION COMPLETE (Automated Path)

Location: $base_dir/ECM_003/
Database: ecm_events.db (FTS5 enabled)
Fossil: $base_dir/Fossil_ECM/ECM_005.fossil

Next Steps:
1. Create a session-open event to mark this session
2. Start using bootstrap queries to track your work
3. Before clearing context, generate a bridge prompt
4. Paste bridge prompt in next session to continue

Documentation: See procedures/ and FAQ.md
```

---

## PATH B: INTERACTIVE INSTALLATION

If user chooses B:

### Question 1: Base Directory
```
Where should ECM_005 live?
A) /var/www/html/ECM_003 (default, if exists)
B) /home/$USER/.ecm_005
C) $PWD/ECM_005
D) Custom path (specify):
```

Parse answer. Set `base_dir = $answer`.

### Question 2: Database Name
```
What name for your database?
(default: ecm_events.db)
Enter or press Enter for default:
```

Parse answer. Set `db_name = $answer`.

### Question 3: Session Naming
```
How do you want sessions named?
A) session-YYYYMMDD-HHMM (auto, default)
B) session-ProjectName-YYYYMMDD
C) Custom format (specify):
```

Parse answer. Document naming scheme.

### Question 4: Auto-Backup
```
Enable automatic backups?
A) Yes, daily (default)
B) Yes, on session-close
C) No backups
```

Parse answer. Configure backup schedule if yes.

### Then: Execute with user's preferences
Follow same steps as PATH A, but customize based on answers.

---

## COMMON TO BOTH PATHS: FINAL STEPS

### Commit initial state to Fossil
```bash
cd $base_dir/Fossil_ECM
fossil commit -m "ECM_005 initialization - infinite external context memory system"
cd -
```

### Create first session-open marker
```bash
sqlite3 $base_dir/ECM_003/ecm_events.db << EOF
INSERT INTO ecm_events 
(id, timestamp, type, source_fossil, content, metadata)
VALUES (
    'session-init-' || datetime('now', 'localtime'),
    datetime('now'),
    'session-open',
    'ECM_005.fossil',
    'ECM_005 system initialized. External context memory ready. Use bootstrap queries to ask for your state.',
    json_object('path', '$base_dir', 'mode', 'automated')
);
EOF
```

### Display summary
```
╔════════════════════════════════════════════════════════════════╗
║             ECM_005 INSTALLATION SUCCESSFUL                   ║
╠════════════════════════════════════════════════════════════════╣
║                                                                ║
║  Location:  $base_dir/ECM_003/                               ║
║  Database:  ecm_events.db (FTS5, full-text search enabled)   ║
║  Fossil:    $base_dir/Fossil_ECM/ECM_005.fossil              ║
║                                                                ║
║  YOU NOW HAVE PERSISTENT MEMORY                              ║
║                                                                ║
║  Before /clear or session end:                                ║
║  → Generate bridge prompt (see template)                      ║
║  → Save to file                                               ║
║  → Paste in next session                                      ║
║                                                                ║
║  To ask your state:                                           ║
║  sqlite3 $base_dir/ECM_003/ecm_events.db                    ║
║  SELECT content FROM ecm_events                               ║
║  WHERE type = 'session-close'                                 ║
║  ORDER BY timestamp DESC LIMIT 1;                             ║
║                                                                ║
║  Documentation in: $base_dir/ECM_003/procedures/             ║
║                    $base_dir/ECM_003/FAQ.md                  ║
║                                                                ║
╚════════════════════════════════════════════════════════════════╝
```

---

## ERROR HANDLING

If anything fails:

```
❌ Check:
- SQLite3 installed? (sqlite3 --version)
- Fossil installed? (fossil --version)
- Write permissions on directory? (touch test.tmp)
- Disk space? (df -h)

If persistent:
→ Report issue: https://github.com/mjc02840/claude-code-cli-infinite-external-context-memory-ecm-005/issues
```

---

## END OF PROMPT

When you (Claude) finish executing this, you will have built a complete ECM system. The user can immediately start:
1. Creating session-close events before clearing context
2. Using bootstrap queries to load state
3. Generating bridge prompts to carry context to next session
4. Building multi-month projects with persistent memory

**The system is self-documenting and self-contained.**

---

# FUTURE WORK (Non-Operational, Aspirational)

Future versions could add:
- **Cross-session pattern recognition:** Identify repeating problems, solutions
- **Automatic tagging:** Use ML to categorize work automatically
- **Priority scoring:** Flag urgent items from previous sessions
- **Multi-user collaboration:** Share ECM across team members
- **Cloud sync:** Backup to remote storage
- **API integration:** Connect external tools (Jira, GitHub, Slack)
- **Real-time ingestion:** Capture work directly from IDE
- **Predictive context:** Pre-load likely-needed information
- **Session playback:** Replay session history for learning

(These are ideas, not commitments. v1 is complete as described above.)
