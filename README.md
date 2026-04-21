# SE Assistant

A personal AI assistant built with Claude Code to help Sales Engineers manage client work across multiple opportunities.

## What It Does

- **Auto-generate Salesforce notes** from client activity
- **Analyze product gaps** across clients with categorization
- **Prepare for calls** by synthesizing all context
- **Track action items** and never lose what you promised

## Quick Start

### Prerequisites

- [Claude Code](https://claude.ai/code) installed
- Basic familiarity with Markdown

### Setup

1. **Clone this repository**
   ```bash
   git clone <your-repo-url>
   cd se-assistant
   ```

2. **Copy template files**
   ```bash
   cp todos.template.md todos.md
   cp sfdc-notes-tracker.template.md sfdc-notes-tracker.md
   ```

3. **Create your first client**
   ```bash
   cp -r clients/example-client clients/your-client-name
   ```
   
   Then edit `clients/your-client-name/context.md` with real information.

4. **Open in Claude Code**
   ```bash
   claude code .
   ```

### Skills Available

- **`/sfdc-notes`** - Generate Salesforce notes for all clients or specific client
- **`/product-gaps`** - Analyze product gaps from transcripts and notes
- **`/next-call-prep`** - Create comprehensive call preparation document

## Project Structure

```
sce-assistant/
├── CLAUDE.md                    # Instructions for Claude
├── todos.md                     # Your cross-client task list
├── sfdc-notes-tracker.md        # Tracks SFDC sync status
├── .claude/
│   └── skills/                  # Custom automation skills
│       ├── sfdc-notes/
│       ├── product-gaps/
│       └── next-call-prep/
└── clients/
    └── {client-name}/
        ├── context.md           # Deal overview, contacts, tech stack
        ├── docs/
        │   ├── running-notes.md # Single source of truth
        │   └── product_gaps.md  # Auto-generated gap analysis
        └── transcripts/         # Call transcripts
```

## Workflow

### Daily

**After a client call:**
1. Upload transcript to `clients/{client}/transcripts/YYYY-MM-DD-description.md`
2. Ask Claude: "Process the [client] transcript from today"
3. Claude updates `running-notes.md` and extracts action items

**Before a client call:**
1. Run: `/next-call-prep {client}`
2. Review the generated prep document
3. Research any identified knowledge gaps

### Weekly

**Update Salesforce:**
1. Run: `/sfdc-notes`
2. Review generated notes
3. Copy-paste to Salesforce
4. Update `sfdc-notes-tracker.md`

### Monthly

**Gap analysis:**
1. Run: `/product-gaps`
2. Review product gaps across all clients
3. Share patterns with product team
4. Use for QBRs or pipeline reviews

## Key Files to Maintain

### `context.md`
- Keep contacts and tech stack current
- Update deal stage as it progresses
- Track competition and next steps

### `running-notes.md`
- Update after EVERY client interaction
- Be honest about deal health
- Track both stated and unstated concerns
- Note relationship dynamics

### Transcripts
- Use descriptive filenames: `YYYY-MM-DD-technical-deep-dive.md`
- Process into running-notes regularly
- Don't let transcripts pile up unprocessed

## Customization

### Adding New Skills

1. Create directory: `.claude/skills/{skill-name}/`
2. Create file: `.claude/skills/{skill-name}/SKILL.md`
3. Add frontmatter:
   ```yaml
   ---
   name: skill-name
   description: What this skill does
   version: 1.0.0
   ---
   ```
4. Document the skill's workflow and output

See existing skills for examples.

### Modifying CLAUDE.md

Edit `CLAUDE.md` to customize:
- Task management approach
- Client tracking guidelines
- Your specific workflows
- Communication style preferences

## Privacy & Security

⚠️ **Important:** This system stores client information locally.

- All client data stays on your machine (not synced to cloud)
- Use `.gitignore` to prevent committing sensitive data
- Real client directories are excluded from version control
- Only template/example files are in the repository

## Documentation

- **[BUILD-GUIDE.md](BUILD-GUIDE.md)** - Comprehensive guide to building this system
- **[SLACK-SHARE.md](SLACK-SHARE.md)** - Quick overview for sharing with team

## Tips

✅ **DO:**
- Update running-notes.md after every call
- Use descriptive transcript filenames with dates
- Run `/sfdc-notes` weekly to stay current
- Process transcripts within 24 hours

❌ **DON'T:**
- Let transcripts pile up unprocessed
- Forget to track action items
- Ignore yellow/red deal health signals
- Commit real client data to version control

## Contributing

Ideas for new skills or improvements? Open an issue or PR!

**Potential skills to build:**
- Competitive intelligence tracker
- Deal health dashboard
- Action item rollup across all clients
- Call prep reminder system
- Integration with Salesforce API

## License

MIT License - feel free to adapt for your own workflow!

## Questions?

See the [BUILD-GUIDE.md](BUILD-GUIDE.md) for detailed setup instructions and best practices.
