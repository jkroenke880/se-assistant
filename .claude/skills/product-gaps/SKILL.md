---
name: product-gaps
description: Analyze client transcripts and notes to identify product gaps. Use when the user wants to "find product gaps", "analyze gaps", "what are the product issues", "identify blockers", or "update product gaps".
version: 1.0.0
---

# Product Gap Analyzer

Scan client transcripts, running notes, and context to identify product gaps across your client portfolio.

## How This Works

When invoked, this skill:

1. **Scans client materials** (running-notes.md, transcripts, context.md)
2. **Identifies product gaps** mentioned in conversations, concerns, or open items
3. **Categorizes gaps** by type: Deal Breaker, Deal Challenge, Nice to Have
4. **Creates/updates** `product_gaps.md` in each client's `docs/` directory
5. **Each client gets their own dedicated product gaps file**
6. **Summary stats** provided after analysis showing what was updated

## Usage

**Invoke with:**
- `/product-gaps` - Analyze all clients and update product_gaps.md
- `/product-gaps ClientName` - Analyze specific client only
- `/product-gaps ClientName1 ClientName2` - Analyze multiple specific clients
- `/product-gaps --fresh` - Regenerate from scratch (ignore existing file)

## Gap Classification

### Deal Breaker 🔴
**Definition:** Missing capability that will prevent deal closure if not addressed
**Indicators:**
- Customer explicitly says "must have" or "requirement"
- Blocker to moving forward in evaluation
- Compliance/regulatory requirement
- Customer considering other vendors due to this gap
- "If you can't do X, we can't move forward"

**Examples:**
- Email archiving for compliance (JPMC)
- GDPR data residency requirements
- SSO/SAML authentication requirement
- API rate limits below customer volume needs

### Deal Challenge 🟡
**Definition:** Gap that creates friction, requires workarounds, or impacts deal velocity but doesn't kill the deal
**Indicators:**
- Requires custom development or PS engagement
- Workaround exists but customer isn't thrilled
- Impacts timeline (delays POC or implementation)
- Customer pushback on approach ("one slide after another pushing to PS")
- Feature exists in competitor but not in our product

**Examples:**
- Journey orchestration maturity gaps requiring Functions (JPMC)
- No native SFTP ingestion (requires S3 intermediary)
- Self-service replay UI not available
- PS-led solutions vs product-native features (IBM)

### Nice to Have 🟢
**Definition:** Enhancement request that would improve experience but doesn't impact deal progress
**Indicators:**
- Customer says "it would be nice if..."
- Future roadmap interest (not current blocker)
- UX improvement or convenience feature
- Better reporting/dashboards
- "Love to see this someday"

**Examples:**
- AI-powered coding assistants for faster instrumentation
- Better observability dashboards
- Automated schema migration tools
- Enhanced role-based access controls

## Workflow

### Step 1: Scan Client Materials

For each client (or specified clients):

**Priority order:**
1. **docs/running-notes.md** - Check these sections:
   - Risks section (usually has gaps and blockers)
   - Open Items & Action Items
   - Concerns Raised
   - Executive Summary (deal health indicators)
   - Timeline of Calls (recent pain points discussed)

2. **transcripts/*.md** - Look for:
   - Questions customer asked that we couldn't answer well
   - Features they asked about that we don't have
   - Comparisons to other vendors
   - "How do you handle X?" followed by workaround explanations
   - Concerns or pushback language

3. **context.md** - Check:
   - Pain Points section
   - Technical Requirements
   - Blockers section
   - Notes on competitive positioning

### Step 2: Extract Gap Information

For each identified gap, capture:
- **Gap Name:** Short title (e.g., "Email Archiving Compliance")
- **Description:** 1-3 sentences explaining the gap and customer need
- **Type:** Deal Breaker | Deal Challenge | Nice to Have
- **Affected Clients:** List of client names experiencing this gap
- **Context:** Brief note on how it impacts each client
- **Competitive Context:** If customer comparing to another vendor
- **Potential Solution:** Known workarounds or roadmap status (if mentioned)
- **First Mentioned:** Date first identified
- **Last Updated:** Date of most recent mention

### Step 3: Identify Cross-Client Patterns

- If same/similar gap appears across multiple clients → higher priority
- Note if it's vertical-specific (e.g., "Financial services compliance")
- Track if gap is getting worse over time (more clients hitting it)

### Step 4: Categorize by Type

Use language cues to classify:

**Deal Breaker indicators:**
- "must have", "requirement", "can't proceed without"
- "compliance", "regulatory", "legal requirement"
- "evaluating competitors because of this"
- "blocker", "showstopper", "deal-killer"

**Deal Challenge indicators:**
- "would need custom development"
- "requires Professional Services"
- "workaround exists but not ideal"
- "maturity gap", "feature parity issue"
- "this is slowing us down"
- Customer frustration or pushback

**Nice to Have indicators:**
- "would be nice if", "love to see"
- "future consideration"
- "enhancement request"
- "not a blocker but..."

### Step 5: Format Output Files

Create/update `clients/{client-name}/docs/product_gaps.md` for each analyzed client:

```markdown
# Product Gaps - {Client Name}

**Last Updated:** YYYY-MM-DD  
**Deal Stage:** [from running notes]  
**Deal Health:** [Green/Yellow/Red from running notes]  
**Total Gaps:** X (🔴 X Deal Breakers, 🟡 X Challenges, 🟢 X Nice to Have)

---

## 🔴 Deal Breakers

### Gap Name
**Type:** Deal Breaker  
**Description:** [1-3 sentences describing the gap and customer need]  
**Impact:** [Why this matters to this client specifically, deal stage impact]  
**Competitive Context:** [If comparing to competitor]  
**Potential Solution:** [Workaround, roadmap status, or "None currently"]  
**First Identified:** YYYY-MM-DD | **Last Updated:** YYYY-MM-DD

---

## 🟡 Deal Challenges

### Gap Name
**Type:** Deal Challenge  
**Description:** [1-3 sentences describing the gap and customer need]  
**Impact:** [Why this matters to this client specifically, deal stage impact]  
**Competitive Context:** [If comparing to competitor]  
**Potential Solution:** [Workaround, roadmap status, or "None currently"]  
**First Identified:** YYYY-MM-DD | **Last Updated:** YYYY-MM-DD

---

## 🟢 Nice to Have

### Gap Name
**Type:** Nice to Have  
**Description:** [1-3 sentences describing the gap and customer need]  
**Impact:** [Why this matters to this client specifically]  
**Competitive Context:** [If comparing to competitor]  
**Potential Solution:** [Workaround, roadmap status, or "None currently"]  
**First Identified:** YYYY-MM-DD | **Last Updated:** YYYY-MM-DD

---

## Summary

**Priority Ranking:**
1. [Highest priority gap and why]
2. [Next priority gap and why]

**Recommended Actions:**
- [Immediate actions needed for Deal Breakers]
- [Next steps for Deal Challenges]
```

**File Location:** `clients/{client-name}/docs/product_gaps.md`

## Gap Analysis Guidelines

### What to Look For

**Direct statements:**
- "We need X but you don't have it"
- "How do you handle X?" → "You'd need to build that"
- "Competitor Y has this feature"

**Indirect signals:**
- Custom Functions being written (signals product gap)
- PS engagement required (may indicate missing native feature)
- Workarounds being discussed
- Customer frustration or pushback

**Pattern recognition:**
- Multiple clients asking similar questions
- Same objection across different deals
- Consistent competitive positioning challenges

### What NOT to Include

- User error or misunderstanding (not a gap, needs education)
- Feature exists but customer doesn't know about it
- Integration with customer's proprietary systems (not product gap)
- Industry-standard limitations (e.g., email deliverability challenges)

### Determining Type: Decision Framework

Ask these questions:

1. **Will this prevent deal closure?** → Deal Breaker
2. **Is this slowing deal progress or requiring significant workarounds?** → Deal Challenge  
3. **Would this improve experience but deal moves forward anyway?** → Nice to Have

**When in doubt:**
- Check customer's own language (do THEY say it's a blocker?)
- Check deal health in running notes (yellow/red often indicates gaps)
- Consider: is PS/custom work the ONLY solution? (usually Deal Challenge)

## Examples from Real Clients

### Deal Breaker Example (JPMC)
```markdown
### Email Archiving for Compliance
**Affected Clients:** JPMC (1 client)
**Description:** Financial services requirement to store exact copy of every sent email for regulatory compliance. SFMC provides this via SFTP export. SendGrid has no out-of-box solution; would require custom Parse webhook + storage implementation.

**Impact by Client:**
- **JPMC:** Compliance blocker for 50M emails/day volume. Regulatory requirement for CCB division. Current SFMC solution handles this natively.

**Competitive Context:** SFMC has native archiving, making this a regression for migration.
**Potential Solution:** Custom Parse webhook solution proposed; would double credit usage.
**First Identified:** 2026-04-08 | **Last Updated:** 2026-04-08
```

### Deal Challenge Example (IBM)
```markdown
### Product Roadmap Investment vs PS-Led Solutions
**Affected Clients:** IBM (1 client)
**Description:** IBM requesting 6 AI-powered features for M&A integration and developer instrumentation. All requests directed to PS/partner solutions rather than product roadmap investment. Customer views themselves as "20 customers" and expects proportional product investment.

**Impact by Client:**
- **IBM:** Expectations misalignment causing relationship strain. Hema: "One slide after another pushing to PS." May impact renewal/expansion. Deal health: yellow/red.

**Competitive Context:** None specific, but customer able to build themselves or use IBM Consulting.
**Potential Solution:** Two-week prioritization exercise to identify potential H2 roadmap commitments.
**First Identified:** 2026-04-14 | **Last Updated:** 2026-04-15
```

### Nice to Have Example (IBM)
```markdown
### AI-Powered Instrumentation Coding Assistant
**Affected Clients:** IBM (1 client)
**Description:** "IBM Bob" - AI assistant to help developers auto-generate Segment tracking calls. Would teach new developers, embed best practices, provide iterative learning. Twilio team called it "Typewriter 3.0."

**Impact by Client:**
- **IBM:** Would improve developer velocity across 20 products. Not blocking current implementation, just efficiency gain.

**Competitive Context:** None - greenfield innovation idea.
**Potential Solution:** MCP server wrapping tracking plan API. IBM could build themselves.
**First Identified:** 2026-04-09 | **Last Updated:** 2026-04-14
```

## Output After Running Skill

After analysis, provide:

1. **Summary stats:**
   - Clients analyzed: [count]
   - Files created/updated: [list of client product_gaps.md files]
   - Total gaps per client: [breakdown]

2. **Per-client summary:**
   - **ClientName:** X gaps (🔴 X Deal Breakers, 🟡 X Challenges, 🟢 X Nice to Have) → `clients/client-name/docs/product_gaps.md`

3. **Top priority gaps across all analyzed clients:**
   - Deal Breakers needing immediate attention
   - Deal Challenges appearing in multiple clients

4. **File locations:** 
   - `clients/{client-name}/docs/product_gaps.md` for each analyzed client

## Maintenance & Best Practices

**When to run:**
- After processing new transcripts
- Before QBRs or pipeline reviews
- When updating running notes for a client
- Monthly to track trends

**Keep it current:**
- Update gap status when solutions are found
- Mark gaps as "Resolved" when feature ships
- Track if gaps get reclassified (e.g., Nice to Have → Deal Breaker)

**Cross-reference:**
- Link gaps to specific sections in running notes
- Reference transcript dates for evidence
- Track which gaps appear in multiple deals

## Success Criteria

A good product gaps analysis:
- ✅ Accurately categorizes gaps by severity
- ✅ Provides context for each affected client
- ✅ Identifies cross-client patterns
- ✅ Includes competitive intelligence
- ✅ Suggests potential solutions or workarounds
- ✅ Helps prioritize product/PS resources
- ✅ Tracks trends over time
