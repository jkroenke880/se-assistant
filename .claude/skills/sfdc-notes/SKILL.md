---
name: sfdc-notes
description: This skill should be used when the user wants to "generate SFDC notes", "create Salesforce notes", "update SFDC", "sync salesforce", "make salesforce updates", or needs to prepare notes for posting to Salesforce opportunities.
version: 1.0.0
---

# SFDC Notes Generator

Generate formatted Salesforce opportunity notes by scanning client activity and tracking what's been synced.

## How This Works

When invoked, this skill:

1. **Scans client directories** for recent activity (transcripts, running-notes, context updates)
2. **Compares against last sync** using `sfdc-notes-tracker.md` to detect changes
3. **Extracts key updates** from the most recent/relevant source
4. **Formats as SFDC notes** in the standard format: `YYYY-MM-DD: Eric Walters | [1-2 sentence update]`
5. **Flags stale deals** with suggested "no activity" notes
6. **Outputs ready-to-paste notes** for review before posting to SFDC

## Usage

**Invoke with:**
- `/sfdc-notes` - Generate notes for all clients with activity
- `/sfdc-notes ClientName` - Generate note for specific client only
- `/sfdc-notes --all` - Include all clients even without recent activity

**After posting to SFDC:**
- Review the generated tracker update at the end of output
- Copy it to update `sfdc-notes-tracker.md` to mark these as synced

## Workflow

### Step 1: Load Sync Tracker
- Read `sfdc-notes-tracker.md` from project root
- Parse last sync date and note content for each client
- If tracker doesn't exist, create it with empty state

### Step 2: Scan Client Directories
For each directory in `clients/`:
- Get client name from directory name
- Check file modification dates:
  - `docs/running-notes.md` (highest priority - most curated)
  - `transcripts/*.md` (secondary - latest conversation)
  - `context.md` (fallback - general updates)
- Compare timestamps against last sync date from tracker

### Step 3: Determine Activity Status

**NEW ACTIVITY** (✅):
- Files modified since last sync timestamp
- Extract update from most recent source

**STALE** (⚠️):
- No file changes in 7+ days
- Generate suggested "no update" note using last known state

**UPCOMING** (📅):
- Check context.md for scheduled meetings in "Next Steps"
- Note if call is scheduled soon

### Step 4: Extract Update Content

**Priority order for content:**

1. **If running-notes.md updated:**
   - Extract Executive Summary (current status)
   - OR extract most recent Timeline entry (last call/event)
   - Focus on: current deal stage, recent development, next steps

2. **If new transcripts exist:**
   - Read most recent transcript (by YYYY-MM-DD filename)
   - Extract purpose/topic from filename
   - OR read first few lines for context
   - Summarize: what was discussed, key outcome, next steps

3. **If context.md updated:**
   - Check "Next Steps" section for recent changes
   - Check "Notes" section for latest entry
   - Check "Deal Overview" for stage changes

4. **If NO new activity:**
   - Use last synced note from tracker
   - Prefix with "[SUGGESTED]" tag
   - Update date to today
   - Add context: "No new updates this week. [last state]. [next expected touchpoint]."

### Step 5: Format Output

Generate markdown output with sections per client:

```markdown
## SFDC Notes - Generated 2026-04-20

### Client Name ✅ NEW ACTIVITY
2026-04-20: Eric Walters | [Extracted 1-2 sentence update focused on: what happened, current state, next steps]

### Another Client ⚠️ STALE (14 days since last activity)
[SUGGESTED] 2026-04-20: Eric Walters | No new updates this week. Still awaiting customer response on [last known blocker from tracker]. Next scheduled touchpoint [if known].

### Third Client 📅 UPCOMING MEETING
2026-04-20: Eric Walters | [Current status]. Demo scheduled for [date from context.md].

---

## Copy to sfdc-notes-tracker.md after posting:

[Provide updated tracker content with new sync timestamps and notes]
```

## SFDC Note Writing Guidelines

**Format:** `YYYY-MM-DD: Eric Walters | [update]`

**Good notes are:**
- **Concise** (1-2 sentences max)
- **Specific** about what happened or current state
- **Action-oriented** with clear next steps or blockers
- **Factual** not speculative

**Content to include:**
- Recent meeting/call and key outcome
- Current deal status or stage change
- Blockers or risks ("waiting on X", "missed meeting")
- Next scheduled touchpoint
- Decision maker engagement level

**Content to avoid:**
- Internal speculation or opinions
- Overly technical details
- Multiple unrelated updates crammed together
- Marketing speak or fluff

**Examples:**

✅ **Good:**
- "Demo went well, they're concerned about API rate limits for mobile volume. Sending technical doc and scheduling architecture review next week."
- "Still waiting for customer to re-engage. They missed the last meeting."
- "Contract review in progress with legal. Expected signature by end of month."

❌ **Bad:**
- "We had a great conversation and they seemed very interested in our amazing product capabilities and we're super excited about this opportunity."
- "Discussed various technical requirements and different use cases and answered several questions about integrations and also talked about pricing."

## Tracker File Format

**File:** `sfdc-notes-tracker.md` (project root)

```markdown
# SFDC Notes Sync Tracker

Last full sync: 2026-04-20

## Client Name
- **Last Updated:** 2026-04-20
- **Last Note:** Demo went well, they're concerned about API rate limits for mobile volume. Sending technical doc and scheduling architecture review next week.
- **Files at Sync:**
  - context.md: 2026-04-18
  - docs/running-notes.md: 2026-04-20
  - transcripts/2026-04-18-demo.md: 2026-04-18

## Another Client
- **Last Updated:** 2026-04-06
- **Last Note:** Still waiting for customer to re-engage. They missed the last meeting.
- **Files at Sync:**
  - context.md: 2026-04-05
```

## Activity Detection Logic

**Check file modification dates:**
```bash
# Get last modified date
stat -f "%Sm" -t "%Y-%m-%d" <filepath>
```

**Priority for content extraction:**
1. `docs/running-notes.md` - Executive Summary or latest Timeline entry
2. Newest `transcripts/YYYY-MM-DD-*.md` - Most recent conversation
3. `context.md` - Next Steps or Notes sections

**Stale threshold:** 7+ days since last file modification

## Templates for Common Scenarios

### No Activity - Waiting on Customer
```
YYYY-MM-DD: Eric Walters | No new updates this week. Still awaiting customer response on [specific blocker/question]. Next follow-up scheduled for [date if known, else "TBD"].
```

### No Activity - Internal Blocker
```
YYYY-MM-DD: Eric Walters | No customer contact this week. Waiting on [internal dependency/approval]. Expected resolution by [date].
```

### No Activity - Scheduled Future Meeting
```
YYYY-MM-DD: Eric Walters | No updates since last sync. Next touchpoint scheduled for [date] to [purpose].
```

### Multiple Clients - Bulk Update
```
YYYY-MM-DD: Eric Walters | No significant updates this week across portfolio. Active deals progressing normally.
```

## Edge Cases

**Client directory exists but no files:**
- Flag as "⚠️ NO DATA" 
- Note: "Client directory exists but no context files found. May need initial setup."

**Tracker has client not in directories:**
- Skip in output (may be archived/closed)
- Note in comments section

**Multiple transcripts same day:**
- Use most recently modified file
- OR note "multiple calls" in output

**Running notes exist but empty:**
- Fall back to transcripts or context.md
- Flag for review: "Running notes file exists but is empty"

## Implementation Notes

**Always:**
- Read tracker FIRST to get baseline
- Use file modification times, not content parsing for activity detection
- Preserve exact SFDC note format
- Let user review before posting (never auto-post)
- Provide updated tracker content for manual copy-paste

**Never:**
- Modify client files during scanning (read-only operation)
- Auto-update the tracker (user confirms after posting)
- Generate notes without checking tracker first
- Mix multiple clients' updates in one note

## Questions to Ask User

Before generating:
1. "Generate notes for all clients or specific one(s)?" (if not specified)
2. "Include clients with no recent activity?" (if running --all)
3. "What date range for 'recent'?" (default: since last sync or 7 days)

After generating:
1. "Would you like me to update the tracker now?" (after user confirms posting)
2. "Any clients to exclude from future scans?" (if repeatedly stale)

## Success Criteria

A successful run produces:
- ✅ One SFDC-formatted note per client
- ✅ Activity indicators (✅ ⚠️ �️) 
- ✅ Stale clients get suggested notes
- ✅ Updated tracker content provided
- ✅ User can copy-paste directly to SFDC
- ✅ User can audit changes easily

## Maintenance

**User should:**
- Update tracker after each SFDC posting session
- Keep client running-notes.md current (most valuable source)
- Use descriptive transcript filenames with dates
- Archive/delete stale client directories if truly inactive

**Skill will:**
- Detect patterns in activity
- Surface clients needing attention
- Maintain consistent formatting
- Track sync history
