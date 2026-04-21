---
name: next-call-prep
description: Prepare for upcoming customer calls by synthesizing all client context. Use when the user says "I have a call with [client]", "prep me for [client]", "prepare for [client] meeting", or "what should I know for [client] call".
version: 1.0.0
---

# Next Call Prep

Generate comprehensive call preparation documents by analyzing all available client context.

## How This Works

When invoked, this skill:

1. **Reads all client materials** (running-notes, transcripts, context, product_gaps)
2. **Synthesizes current state** (deal stage, health, last interaction)
3. **Surfaces critical items** (blockers, open action items, risks)
4. **Identifies knowledge gaps** (questions you need to research)
5. **Suggests talking points** (what to discuss, demos to show)
6. **Creates call prep doc** in `clients/{client}/docs/call-prep-YYYY-MM-DD.md`

## Usage

**Invoke with:**
- `/next-call-prep ClientName` - Prep for specific client
- `/next-call-prep ClientName "technical deep dive"` - Include call purpose/type

**When to use:**
- Before any customer call or meeting
- When picking up a deal after time away
- Before QBRs or executive briefings
- When transitioning deals between SEs

## Workflow

### Step 1: Load All Client Context

Read in priority order:
1. **docs/running-notes.md** - Most comprehensive source
   - Executive Summary (current state)
   - Latest Timeline entries (recent conversations)
   - Open Items & Action Items
   - Risks section
   - Deal Health Assessment

2. **docs/product_gaps.md** - Known blockers and challenges
   - Deal Breakers that need addressing
   - Deal Challenges that may come up
   - Solutions proposed

3. **transcripts/** - Recent conversation details
   - Read 2-3 most recent transcripts (by date)
   - Look for unresolved questions
   - Note topics that need follow-up
   - Identify tone/relationship dynamics

4. **context.md** - Background information
   - Key contacts and roles
   - Tech stack and requirements
   - Pain points
   - Next Steps section

### Step 2: Analyze Current State

Extract and synthesize:

**Deal Context:**
- What stage is this deal in?
- What's the deal health? (Green/Yellow/Red and why)
- When was last interaction? What happened?
- What's the next milestone or decision point?

**Relationship Dynamics:**
- Who are the key stakeholders?
- Who's your champion vs skeptic?
- Any political dynamics to be aware of?
- Is relationship strengthening or weakening?

**Technical Context:**
- What have you demo'd so far?
- What questions couldn't you answer last time?
- What POC/evaluation work is in progress?
- What technical concerns have they raised?

### Step 3: Identify What Needs to Happen

**Open Items You Own:**
- Action items from last call that you committed to
- Questions you said you'd research
- Documents or demos you promised
- Internal follow-ups needed

**Open Items They Own:**
- What are they supposed to provide?
- What decisions are pending on their side?
- Any blockers they need to resolve?

**Potential Blockers:**
- Product gaps that may prevent progress
- Budget/procurement concerns
- Competitive threats
- Technical limitations

**Opportunities:**
- Features/capabilities they don't know about yet
- Use cases they haven't considered
- Expansion opportunities
- Reference customers or case studies to mention

### Step 4: Identify Knowledge Gaps

What do you need to learn or research before the call?

**About Their Business:**
- Industry trends affecting them
- Recent company news or changes
- Competitive landscape they operate in
- Regulatory/compliance requirements

**About Their Use Case:**
- Technical requirements not fully understood
- Integration points that need clarity
- Scale/volume assumptions to validate
- Success criteria and metrics

**About Your Product:**
- Features you need to brush up on
- Roadmap items relevant to them
- Competitive positioning for their concerns
- Pricing/packaging options

### Step 5: Generate Call Prep Document

Create `clients/{client}/docs/call-prep-YYYY-MM-DD.md`:

```markdown
# Call Prep: {Client Name} - {Date}

**Call Type:** [Discovery / Technical Deep Dive / Demo / QBR / Check-in]  
**Attendees:** [Expected attendees from both sides]  
**Last Interaction:** {Date} - {Brief summary}  
**Deal Health:** {Green/Yellow/Red} - {Why}

---

## Current State

**Deal Stage:** {Stage}  
**Key Objective:** {What needs to happen to move deal forward}  
**Last Discussed:** {Main topics from last call}  
**Since Last Call:** {Any updates or changes}

---

## 🎯 Goals for This Call

1. {Primary objective - e.g., "Get technical approval from architecture team"}
2. {Secondary objective - e.g., "Understand budget timeline and procurement process"}
3. {Tertiary objective - e.g., "Identify expansion opportunities beyond initial use case"}

**Success Criteria:** What does a successful call look like?
- {Specific outcome 1}
- {Specific outcome 2}

---

## ✅ Your Action Items from Last Call

**Items you committed to:**
- [ ] {Action item 1 - status: DONE/IN PROGRESS/BLOCKED}
- [ ] {Action item 2}
- [ ] {Action item 3}

**What to say if incomplete:**
- "{Action item}" - {Brief explanation of status/blocker}

---

## ⏳ Their Action Items from Last Call

**Items they committed to:**
- [ ] {What they said they'd do}
- [ ] {What they were supposed to provide}

**How to follow up:**
- If complete: {What to ask about results}
- If incomplete: {How to gently check status without being pushy}

---

## 🔴 Critical Issues to Address

### Deal Breakers
{List any product gaps or requirements marked as Deal Breakers}

**For each:**
- **Issue:** {Description}
- **Their Position:** {What customer said}
- **Your Response:** {What you've proposed or need to research}
- **Status:** {Where this stands}

### Risks
{List key risks from running notes}

**For each:**
- **Risk:** {Description}
- **Impact:** {Why this matters}
- **Mitigation:** {Your plan to address}

---

## 💬 Suggested Talking Points

### Open with:
- {Recap of where we left off}
- {Acknowledge any action items you completed}
- {Set agenda for this call}

### Topics to Cover:

**1. {Topic name}**
- **Why important:** {Context}
- **Questions to ask:**
  - {Question 1}
  - {Question 2}
- **Points to make:**
  - {Key point 1}
  - {Key point 2}

**2. {Topic name}**
[Same structure]

### Demos/Walkthroughs to Show:
- {Feature/capability 1} - addresses {their pain point}
- {Feature/capability 2} - solves {their requirement}

### Don't Forget to Ask:
- {Critical question you need answered}
- {Decision timeline or next steps}
- {Who else needs to be involved}

---

## 🤔 Questions You May Get

### Based on Previous Conversations:

**Q: "{Question they asked before or might ask}"**  
**A:** {Your answer, or "Need to research: {what you need to find out}"}

**Q: "{Another likely question}"**  
**A:** {Your answer}

### Based on Product Gaps:

**Q: "How do you handle {gap from product_gaps.md}?"**  
**A:** {Workaround, roadmap status, or PS solution you can offer}

---

## 📚 Knowledge Gaps - Research Before Call

### Must Know:
- [ ] {Critical thing you need to research}
- [ ] {Another must-have answer}

### Nice to Know:
- [ ] {Helpful context that would strengthen conversation}
- [ ] {Additional information that might come up}

### Who to Ask Internally:
- **{Topic}:** Ask {internal person/team}
- **{Topic}:** Check {documentation/Slack channel}

---

## 🎁 Opportunities to Mention

### Features They Don't Know About:
- {Feature 1} - {Why it matters to them}
- {Feature 2} - {How it solves adjacent problem}

### Expansion Opportunities:
- {Additional use case}
- {Other teams/products that could benefit}

### Social Proof:
- {Relevant customer story or case study}
- {Industry trend or statistic that validates their approach}

---

## 🚧 Potential Landmines

### Topics to Avoid or Handle Carefully:
- **{Sensitive topic}:** {Why it's sensitive, how to navigate if it comes up}
- **{Another concern}:** {Context and approach}

### Competitive Mentions:
- If they mention {Competitor}: {Your positioning}
- If they ask about {Feature gap}: {Your response}

---

## 🔍 What to Listen For

### Signals of Progress:
- {Language or behaviors indicating deal momentum}
- {Questions that show deeper engagement}

### Warning Signs:
- {Language or behaviors indicating concern}
- {Topics that suggest blockers or hesitation}

### Unspoken Concerns:
- {What they might be worried about but not saying}
- {Political dynamics to be aware of}

---

## 📝 After the Call

### Capture:
- [ ] Update running-notes.md with timeline entry
- [ ] Add new action items to Open Items section
- [ ] Note any new risks or concerns
- [ ] Update deal health if it changed
- [ ] Create transcript file if recorded

### Follow-up Items:
- [ ] Send follow-up email with {what}
- [ ] Schedule next touchpoint
- [ ] Loop in {internal person} on {topic}

---

## Quick Reference

**Their Pain Points:**
{Bullet list of top 3-5 pain points from context.md}

**Your Differentiation:**
{Why your solution vs alternatives}

**Key Contacts:**
{Name - Role - How they influence decision}

**Next Milestones:**
{Timeline of upcoming decision points or events}
```

## Call Prep Best Practices

### Timing
- **Ideal:** Generate 24 hours before call (time to research gaps)
- **Minimum:** Generate 2 hours before call (time to review)
- **Emergency:** Generate 15 minutes before (better than nothing)

### Customization by Call Type

**Discovery Calls:**
- Focus on: Understanding their business, pain points, requirements
- Less on: Product details, pricing
- Goal: Learn more than you tell

**Technical Deep Dives:**
- Focus on: Architecture, integrations, technical requirements
- Include: Diagrams, technical docs to reference
- Goal: Validate technical fit

**Demos:**
- Focus on: Their specific use cases, not generic features
- Include: Success criteria, what "good" looks like
- Goal: Show how you solve their problems

**QBRs/Executive Briefings:**
- Focus on: Business value, ROI, strategic fit
- Less on: Technical implementation details
- Goal: Secure executive sponsorship

**Check-ins:**
- Focus on: Progress updates, blocker removal, relationship building
- Include: Wins to celebrate, concerns to address
- Goal: Maintain momentum

### What Makes Good Call Prep

✅ **DO:**
- Reference specific dates and quotes from transcripts
- Acknowledge what you don't know (research list)
- Anticipate objections and prepare responses
- Include both "what to say" and "what to listen for"
- Tailor to the specific call type and attendees

❌ **DON'T:**
- Generic preparation that could apply to any client
- Assume you remember details from last call (check notes)
- Over-prepare with too much content (overwhelming)
- Ignore red flags or pretend deal is healthier than it is

## Output After Running Skill

After generating, provide:

1. **File location:** `clients/{client}/docs/call-prep-YYYY-MM-DD.md`

2. **Summary:**
   - Deal health and stage
   - # of open action items (yours vs theirs)
   - # of critical issues to address
   - # of knowledge gaps to research

3. **Quick highlights:**
   - Top 3 things to accomplish in the call
   - Top 3 risks to be aware of
   - Key research items (if any are urgent)

4. **Reminder:**
   - "Review the full prep doc before the call"
   - "Update running-notes.md after the call"

## Integration with Other Skills

**Before the call:**
1. Run `/next-call-prep ClientName`
2. Research knowledge gaps identified
3. Prepare demos/materials mentioned

**After the call:**
1. Update running-notes.md with timeline entry
2. Re-run `/product-gaps ClientName` if new gaps emerged
3. Run `/sfdc-notes ClientName` for SFDC update

## Examples

### Example 1: Technical Deep Dive

```
User: "I have a technical deep dive with JPMC tomorrow"

Claude runs /next-call-prep jpmc

Output includes:
- Last call was April 8 demo of quiet hours & subscription lookup
- Open items: research throttling, SFTP ingestion example, archiving solution
- Critical issues: Archiving compliance (deal breaker), preference management performance
- Suggested demos: SFTP → S3 → Segment flow, throttling via function + queue
- Questions to expect: "How do we handle archiving?", "What's the performance impact at 50M emails/day?"
- Research needed: Parse webhook for archiving, performance benchmarks for Data Graph lookups
```

### Example 2: Executive QBR

```
User: "Prepping for IBM QBR with Hema next week"

Claude runs /next-call-prep ibm

Output includes:
- Deal health: Yellow/Red (roadmap expectations misalignment)
- Last call: April 14 roadmap readout, IBM frustrated with PS-led solutions
- Critical issues: "One slide after another pushing to PS" - relationship strain
- Goals: Reset expectations, identify one H2 roadmap commitment, pitch Stitch pilot
- What to avoid: More PS proposals without product commitment
- Opportunities: Stitch bot detection (Hema interested), RCS messaging pilot
- Listen for: Budget signals, churn risk indicators, who has power
```

## Success Criteria

A good call prep document:
- ✅ Takes 5-10 minutes to read and absorb
- ✅ Surfaces 2-3 "oh yeah, I forgot about that" items
- ✅ Includes specific talking points, not generic advice
- ✅ Anticipates likely questions with prepared answers
- ✅ Identifies gaps in your knowledge with time to research
- ✅ Provides clear success criteria for the call
- ✅ References specific dates, quotes, and previous commitments

## Advanced Features

### Call Type Detection

If user mentions call type, customize output:
- "demo" → focus on use cases to show
- "technical" → focus on architecture and integrations
- "executive" → focus on business value and ROI
- "check-in" → focus on progress and blockers

### Attendee Context

If user mentions specific attendees:
- Pull their role and influence from context.md
- Note previous interactions with them
- Tailor talking points to their concerns

### Urgency Indicators

Flag high-priority items:
- 🔥 **URGENT:** Deal breaker that must be addressed
- ⚠️ **WARNING:** Yellow/Red deal health issue
- 📅 **DEADLINE:** Time-sensitive commitment or milestone

## Maintenance

**After each call:**
- Archive the prep doc (keep for reference)
- Update running-notes.md so next prep is accurate
- Note what worked vs what you wish you'd prepared

**Monthly review:**
- Which prep docs were most helpful?
- What sections do you skip? (remove from template)
- What do you wish was included? (add to template)
