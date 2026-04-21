# Building an SE Assistant with Claude Code

## What is This?

The SE Assistant is a personal AI system that helps Sales Engineers manage their work across multiple client opportunities. It uses Claude Code as the foundation to automate common workflows like:

- **Tracking client context** from call transcripts, documents, and notes
- **Managing tasks** across all opportunities with priorities
- **Generating Salesforce notes** automatically from your client activity
- **Identifying product gaps** by analyzing client conversations
- **Preparing for calls** by synthesizing relevant context

## The Core Idea

Instead of juggling information across Salesforce, Slack, email, and notebooks, you create a **centralized repository** where Claude can:
1. Read and understand all your client materials
2. Surface insights and patterns
3. Generate updates in the formats you need (SFDC notes, gap analysis, etc.)
4. Remember context across conversations

## Project Structure

```
sce-assistant/
├── CLAUDE.md                    # Instructions for Claude on how to help you
├── todos.md                     # Cross-client task list
├── sfdc-notes-tracker.md        # Tracks what you've posted to Salesforce
├── .claude/
│   └── skills/                  # Custom automation skills
│       ├── sfdc-notes/          # Auto-generate Salesforce notes
│       │   └── SKILL.md
│       └── product-gaps/        # Analyze product gaps across clients
│           └── SKILL.md
└── clients/
    └── {client-name}/
        ├── context.md           # Deal overview, contacts, tech stack
        ├── docs/
        │   ├── running-notes.md # Single source of truth for deal
        │   └── product_gaps.md  # Client-specific gap analysis
        └── transcripts/         # Call recordings transcripts
            └── YYYY-MM-DD-description.md
```

## How to Build It

### Step 1: Set Up the Foundation

1. **Create the project directory**
   ```bash
   mkdir sce-assistant
   cd sce-assistant
   ```

2. **Create CLAUDE.md** - This file tells Claude your role and how to help
   - Define your role (Sales Engineer)
   - Explain the project structure
   - Set guidelines for task management, client tracking, and insights

3. **Create initial structure**
   ```bash
   mkdir -p clients .claude/skills
   touch todos.md sfdc-notes-tracker.md
   ```

### Step 2: Add Your First Client

1. **Create client directory**
   ```bash
   mkdir -p clients/client-name/{docs,transcripts}
   ```

2. **Create context.md** with:
   - Deal stage and health
   - Key contacts
   - Tech stack and requirements
   - Pain points and timeline

3. **Create running-notes.md** with:
   - Executive summary
   - Timeline of calls/interactions
   - Open items and action items
   - Risks and opportunities
   - Deal health assessment

### Step 3: Build Custom Skills

Skills are reusable automations that Claude can invoke. They live in `.claude/skills/{skill-name}/SKILL.md`.

**Key requirement:** Skills must be in a **directory** with a file named `SKILL.md` (uppercase).

```
.claude/skills/
└── skill-name/
    └── SKILL.md
```

#### Example: SFDC Notes Skill

Create `.claude/skills/sfdc-notes/SKILL.md`:

```yaml
---
name: sfdc-notes
description: Generate SFDC notes by scanning client activity
version: 1.0.0
---

# SFDC Notes Generator

## How This Works
1. Scans client directories for recent activity
2. Compares against last sync using tracker
3. Extracts key updates from running-notes.md
4. Formats as SFDC notes: `YYYY-MM-DD: Your Name | [update]`

## Usage
- `/sfdc-notes` - Generate for all clients
- `/sfdc-notes ClientName` - Generate for specific client

[Include detailed workflow and guidelines]
```

#### Example: Product Gaps Skill

Create `.claude/skills/product-gaps/SKILL.md`:

```yaml
---
name: product-gaps
description: Analyze client materials to identify product gaps
version: 1.0.0
---

# Product Gap Analyzer

## How This Works
1. Scans running-notes.md and transcripts
2. Identifies gaps mentioned in conversations
3. Categorizes: Deal Breaker, Deal Challenge, Nice to Have
4. Creates product_gaps.md in client docs/

[Include gap classification framework and examples]
```

### Step 4: Create the Workflow

#### Daily Workflow

1. **After a client call:**
   ```
   - Upload transcript to clients/{client}/transcripts/
   - Ask Claude: "Process the IBM transcript from today"
   - Claude updates running-notes.md and extracts action items
   ```

2. **Before a client call:**
   ```
   - Ask Claude: "I have a call with JPMC tomorrow, what should I know?"
   - Claude reads context.md, running-notes.md, recent transcripts
   - Surfaces: deal stage, open issues, last discussion topics
   ```

3. **Weekly SFDC update:**
   ```
   - Run: `/sfdc-notes`
   - Claude scans all clients, generates formatted notes
   - Copy-paste to Salesforce
   - Update tracker with what you posted
   ```

4. **Monthly gap analysis:**
   ```
   - Run: `/product-gaps`
   - Claude analyzes all clients for product gaps
   - Generates individual gap files per client
   - Use for QBRs or product feedback
   ```

## Key Benefits

### 1. **Context Preservation**
- Never lose important details from client conversations
- Claude remembers what happened 3 months ago as easily as yesterday
- No more searching through Slack threads or old emails

### 2. **Pattern Recognition**
- Automatically spots product gaps across multiple clients
- Identifies common objections or feature requests
- Surfaces competitive intelligence

### 3. **Time Savings**
- SFDC notes: 5 minutes → 30 seconds
- Call prep: 20 minutes → 2 minutes
- Gap analysis: 2 hours → 5 minutes

### 4. **Consistency**
- Running notes follow the same structure for every client
- SFDC notes maintain professional tone
- Product gaps categorized uniformly

### 5. **Proactive Insights**
- "These 3 clients all mentioned the same gap"
- "This deal health is declining - here are the risks"
- "You haven't updated JPMC notes in 2 weeks"

### 6. **Scalability**
- Easily manage 10+ active opportunities
- Add new clients by copying structure
- Skills work across all clients automatically

## Advanced Features

### Memory System

Claude Code can remember things across conversations. Store:
- **User preferences:** How you like to work, communication style
- **Feedback:** Corrections to Claude's approach
- **Project context:** Ongoing initiatives, key dates

Memory lives in `~/.claude/projects/{project-path}/memory/`

### Skills to Consider Building

1. **Competitive Intelligence** - Track competitor mentions across all deals
2. **Deal Health Dashboard** - Aggregate health across portfolio
3. **Action Item Tracker** - Pull all open items across clients
4. **Call Prep Generator** - Auto-generate talking points from context
5. **Transcript Processor** - Automatically extract and categorize from transcripts

### Integration Ideas

- **Salesforce API:** Auto-post notes instead of copy-paste
- **Calendar:** Pull meeting info to prep context
- **Slack:** Archive important DMs to client directories
- **GitHub:** Track technical issues mentioned by clients

## Best Practices

### File Organization

✅ **DO:**
- Use descriptive filenames: `2026-04-14-roadmap-discussion.md`
- Keep running-notes.md as single source of truth
- Date transcripts: `YYYY-MM-DD-topic.md`

❌ **DON'T:**
- Generic names like `transcript_1.md`
- Duplicate info across multiple files
- Forget to timestamp important updates

### Running Notes

✅ **DO:**
- Update after every client interaction
- Track both stated AND unstated concerns
- Note relationship dynamics and politics
- Be honest about deal health (yellow/red when appropriate)

❌ **DON'T:**
- Summarize transcripts in isolation
- Ignore red flags to be optimistic
- Forget to track commitments made

### Skills

✅ **DO:**
- Follow the directory structure: `.claude/skills/{name}/SKILL.md`
- Include clear descriptions in frontmatter
- Provide examples of expected input/output
- Document edge cases

❌ **DON'T:**
- Create flat files (`.claude/skills/skill.md` won't work)
- Forget to test with different clients
- Make skills too complex (break into smaller skills)

## Getting Started Checklist

- [ ] Create project structure
- [ ] Write CLAUDE.md with your role and guidelines
- [ ] Set up first client directory (context.md, running-notes.md)
- [ ] Create sfdc-notes skill
- [ ] Create product-gaps skill
- [ ] Process one transcript to test workflow
- [ ] Generate first SFDC note
- [ ] Run first gap analysis

## Common Pitfalls

1. **Not updating running-notes.md regularly**
   - Set a reminder: update after every call
   - Makes everything else (SFDC notes, gap analysis) automatic

2. **Vague transcript filenames**
   - Use: `2026-04-14-technical-deep-dive-with-leadership.md`
   - Not: `call_notes.md`

3. **Forgetting skill directory structure**
   - Remember: `.claude/skills/{skill-name}/SKILL.md` (directory required)

4. **Not leveraging Claude between calls**
   - Ask: "What patterns do you see across my clients?"
   - Ask: "What should I prioritize this week?"

5. **Treating it like a static repository**
   - This is dynamic - ask Claude questions constantly
   - Let Claude surface insights you wouldn't spot manually

## Measuring Success

After 30 days, you should see:
- ✅ 50% less time on admin work (SFDC updates, call prep)
- ✅ Better visibility across your portfolio
- ✅ Faster response to urgent client issues
- ✅ More consistent documentation quality
- ✅ Clearer patterns in product feedback

## Resources

- **Claude Code Documentation:** [claude.ai/code](https://claude.ai/code)
- **Example CLAUDE.md files:** See this project's CLAUDE.md
- **Skills examples:** See `.claude/skills/` in this project

## Questions?

This system is a starting point - customize it to your workflow. Key principle: **let Claude do the pattern recognition and formatting, while you focus on client relationships and deal strategy**.
