---
name: figma-to-notion
description: >-
  End-to-end design review: read Figma designs, generate structured feedback,
  post consolidated comments to Notion, and pin per-element comments in Figma.
  Supports review templates, bidirectional sync, resolution tracking, Slack
  digests, and multi-reviewer consolidation. Use when the user asks to review a
  Figma design, consolidate feedback, sync Figma comments to a brief, check
  review status, or run a design review that should be documented in Notion.
---

# Figma-to-Notion Design Review Consolidation (v2)

Full-lifecycle design review workflow: read Figma → generate structured feedback → post to Notion → pin in Figma → track resolution → notify via Slack.

## Prerequisites

- **Notion MCP** connected (tools: `notion-fetch`, `notion-create-comment`, `notion-create-pages`, `notion-get-users`)
- **Figma MCP** connected (tool: `get_design_context` or `get_metadata`)
- **Slack MCP** connected (optional, for digest notifications)
- **figma-comment skill** installed at `~/.cursor/skills/figma-comment/`
- **Team roster** filled in at `~/.cursor/skills/figma-comment/team-roster.json`
- Figma Personal Access Token saved to `~/.env.figma`

## Review Templates

When the user requests a review, select the appropriate template based on the design type. Templates define the comment structure, required checks, and tag categories.

### `email-review`

Use for transactional, lifecycle, or marketing email designs.

| Section | What to check |
|---|---|
| Subject line & preheader | Transactional vs promotional framing, personalization tokens |
| Hero (headline + body) | 80/20 content balance (account/educational vs marketing) |
| CTAs | Action-oriented but not commerce-pushing for transactional |
| Value props / body modules | Educational framing, dynamic copy by user state |
| Closing module | App download positioning, imagery appropriateness |
| Cross-segment | Consistent principles across all audience variants |

**Auto-applied guardrails:**
- 80/20 rule: 80% account/educational, 20% marketing nudge (for transactional classification)
- Dynamic copy callouts where content should vary by user state
- CAN-SPAM / transactional classification compliance
- Tag all copy feedback with `[COPY]`, data references with `[DATA]`

**Audience segmentation:** Review each variant separately (e.g., Has PP, No PP, Unknown PP, Active Loan). Post one Notion comment per segment plus one cross-segment guardrails comment.

### `landing-page`

Use for web landing pages, product pages, or campaign destinations.

| Section | What to check |
|---|---|
| Above the fold | Value prop clarity, CTA visibility, load time impact |
| Social proof / trust | Placement, relevance, authenticity |
| Conversion hierarchy | Primary → secondary → tertiary CTA flow |
| Mobile responsive | Touch targets, content reflow, image sizing |
| Footer | Legal, navigation, accessibility |

**Auto-applied guardrails:**
- Conversion hierarchy: one clear primary CTA per viewport
- Mobile-first callouts for any desktop-only patterns
- Performance: flag heavy imagery or complex animations
- Tag with `[UX]` for flow issues, `[A11Y]` for accessibility

### `app-screen`

Use for mobile app or web app UI screens.

| Section | What to check |
|---|---|
| Navigation + header | Consistency with app-wide patterns |
| Primary content area | Information hierarchy, scannability |
| Interactive elements | Touch targets (44px min), feedback states |
| Error / empty states | Graceful degradation, helpful messaging |
| Loading states | Skeleton screens, perceived performance |

**Auto-applied guardrails:**
- Check all interaction states (default, hover, pressed, disabled, error, loading)
- Accessibility: contrast ratios, screen reader flow, focus order
- Consistency with design system tokens
- Tag with `[UX]`, `[A11Y]`, `[BRAND]` as appropriate

### `a11y-audit`

Use when specifically auditing for accessibility compliance.

| Check | Criteria |
|---|---|
| Color contrast | WCAG AA (4.5:1 body, 3:1 large text) |
| Touch targets | Minimum 44x44px interactive areas |
| Alt text | All meaningful images need descriptions |
| Focus order | Logical tab sequence |
| Motion | Reduced motion alternatives |
| Text scaling | Content readable at 200% zoom |

**All feedback tagged `[A11Y]`.** Post a single structured Notion comment with pass/fail per criterion.

## Mention routing

Every comment should @mention the right person so they get notified. The team roster at `~/.cursor/skills/figma-comment/team-roster.json` defines the mapping.

### Tag → role routing

| Tag | Who gets @mentioned |
|---|---|
| `COPY` | copywriter |
| `DATA` | pm |
| `A11Y` | designer |
| `BRAND` | designer + copywriter |
| `UX` | designer |
| `LEGAL` | legal |

### In Figma comments

The `figma_comment.py` script auto-appends `cc @handle` based on the tag. No extra work needed — just set the `--tag` and the script handles it.

### In Notion — page comments (rich_text @mentions)

When the Notion target is a **page** with a consolidated comments section, use the `mention` rich_text type to create proper @mentions. Append a mention block at the end of each comment's `rich_text` array:

```json
[
  { "type": "text", "text": { "content": "[COPY] Headline feedback\n\n" }, "annotations": { "bold": true } },
  { "type": "text", "text": { "content": "Change the headline to emphasize educational value..." } },
  { "type": "text", "text": { "content": "\n\ncc " } },
  { "type": "mention", "mention": { "type": "user", "user": { "id": "COPYWRITER_NOTION_USER_ID" } } }
]
```

### In Notion — database rows (person properties)

When the Notion target is a **database** with structured columns (e.g., `Round`, `Designer/Copywriter`, `Commenter`, `Status`), tag people via the person property fields. Pass Notion user IDs as JSON arrays:

```json
{
  "Comment": "[Round 1 · Email] Headline buries the incentive...",
  "Round ": "Round 1",
  "Designer/Copywriter": "[\"copywriter-notion-uuid\"]",
  "Commenter": "[\"pm-notion-uuid\"]",
  "Status": "Not Started"
}
```

For comments that tag multiple people (e.g., `[BRAND]` → designer + copywriter), include both IDs in the array:

```json
"Designer/Copywriter": "[\"designer-notion-uuid\", \"copywriter-notion-uuid\"]"
```

Look up Notion user IDs from the roster's `notion_user_id` field. If any ID is `FILL_IN`, use `notion-get-users` to search for the person by name and update the roster.

### How to look up Notion user IDs

If the roster has `FILL_IN` for any `notion_user_id`:

```
CallMcpTool → user-notion → notion-get-users
  { "query": "Jane" }
```

This returns user objects with `id` fields. Copy the UUID into the roster file so future reviews auto-tag correctly.

## Workflow

### Step 1: Preflight

Before starting any review, verify access and the team roster:

```bash
python3 ~/.cursor/skills/figma-comment/scripts/figma_comment.py preflight --file-key FILE_KEY
```

If this fails, stop and help the user fix their token before proceeding.

**Roster check:** Read `~/.cursor/skills/figma-comment/team-roster.json`. If any role relevant to this review still has `"FILL_IN"` values:
1. Ask the user for the designer's and copywriter's names.
2. Use `notion-get-users` with `{ "query": "Name" }` to look up their Notion user IDs.
3. Update the roster file before proceeding.

### Step 2: Gather inputs

The user provides:
- A **Figma URL** (design to review)
- A **Notion URL** (brief or doc where consolidated feedback should live)
- Optional: review template name, data context, Slack channel for digest

**Determine round number and asset name:**

- **Asset name** — the human-readable name of the design being reviewed (e.g., "PP Activation Email", "Checkout Landing Page v2"). Extract from the Figma file/frame name or ask the user if ambiguous. This stays consistent across rounds for the same asset.
- **Round number** — starts at 1 for the first review. Increment by reading existing Notion comments in the consolidated section: count how many prior "Round N" headers exist for this asset, then use N+1. If the user says "review v2" or "second pass", that's Round 2.

Parse the Figma URL into `fileKey` and `nodeId`:

| URL pattern | fileKey | nodeId |
|---|---|---|
| `figma.com/design/:fileKey/:fileName?node-id=1-2` | `:fileKey` | `1:2` (convert `-` to `:`) |
| `figma.com/design/:fileKey/branch/:branchKey/:fileName` | `:branchKey` | from `node-id` param |

### Step 3: Read the Figma design

Use the Figma MCP to understand the design:

```
CallMcpTool → user-figma → get_design_context
  { fileKey, nodeId }
```

### Step 4: Fetch the Notion target and detect mode

Use the Notion MCP to read the target:

```
CallMcpTool → user-notion → notion-fetch
  { id: "<notion-url>", include_discussions: true }
```

**Auto-detect the Notion target type** from the response's `metadata.type` field:

| `metadata.type` | Mode | What it means |
|---|---|---|
| `"database"` | **Database mode** | Feedback goes into structured rows with properties like `Round`, `Designer/Copywriter`, `Commenter`, `Status`, `Module`. Use `notion-create-pages` to add rows. |
| `"page"` (or anything else) | **Page mode** | Feedback goes into a consolidated comments section on the page. Use `notion-create-comment` with rich_text @mentions. |

#### Database mode

Read the database schema from the fetch response. Identify:
- The **data source ID** (looks like `collection://UUID`) — needed for `notion-create-pages`
- Which properties map to: round (`Round`, `Round `, etc.), asset/email (often a multi_select), module, designer/copywriter (person field), commenter (person field), status
- Any existing rows to determine the current round number
- Property option values (e.g., `Round 1`, `Round 2`; `Email 1`, `Email 2`)

#### Page mode

Identify:
- The target section for posting (e.g., "9. Consolidated Comments")
- The brief's stated goals, audience, and key messages
- Any existing comments from prior reviews (to avoid duplicating)
- **Prior round numbers** for this asset — scan existing comments for headers like `[Round 1 · Asset Name]` to determine the current round number

**Bidirectional sync (both modes):** Read the brief's goals, audience definition, and success metrics. Use these as review criteria. If the brief says "Goal: educate users on PP" but the design reads as a shopping push, flag the misalignment.

### Step 5: Check existing Figma comments

Before posting new feedback, check what's already there:

```bash
python3 ~/.cursor/skills/figma-comment/scripts/figma_comment.py status --file-key FILE_KEY
```

If there's an active prior review, run `diff` to understand what was addressed:

```bash
python3 ~/.cursor/skills/figma-comment/scripts/figma_comment.py diff --file-key FILE_KEY
```

**Diff mode:** If this is a follow-up review on an iterated design:
- Acknowledge what was addressed from the previous round
- Only post *new* or *still-open* feedback
- Reference the prior comment by ID when re-raising an unresolved issue

### Step 6: Generate structured feedback

Detect the input mode from the user's prompt and generate feedback accordingly.

#### Mode A: Auto-review

**Trigger:** User says "review this design", "run a review", or provides only URLs with no specific feedback.

The agent reads the design (Step 3) and generates feedback from the selected review template. Organize comments by the template's section structure.

#### Mode B: User-provided feedback

**Trigger:** User provides specific comments, a bullet list, raw notes, or pastes feedback they've already written. Examples:
- "Post these comments: hero image doesn't work, CTA is too aggressive, need dynamic copy"
- "Here's my feedback: [list of items]"
- User pastes a Slack message, email, or meeting notes with feedback

The agent takes the user's raw input and structures each item:
1. Assign the appropriate `[TAG]` prefix (`[COPY]`, `[UX]`, `[BRAND]`, etc.) based on content
2. Resolve the target Figma node ID by matching the feedback to design elements from Step 3
3. Add the `[Round N · Asset]` header
4. Route to the correct designer/copywriter based on the assigned tag
5. Tighten the wording to be concise and actionable if needed, but preserve the user's intent exactly

#### Mode C: Theme-based feedback

**Trigger:** User provides high-level themes or topics rather than specific comments. Examples:
- "Feedback themes: transactional framing, imagery, dynamic copy"
- "I have concerns about the CTA hierarchy and brand consistency"
- "Focus on accessibility and mobile responsiveness"

The agent expands each theme into 1-3 specific, actionable comments:
1. Map each theme to relevant design elements from Step 3
2. Generate concrete feedback tied to specific nodes (e.g., "transactional framing" → specific headline and CTA wording suggestions)
3. Assign tags, round/asset headers, and person routing as usual

#### Quality rules (all modes)

**Comment count guardrail:** Aim for 8-12 Notion entries and no more than 15 Figma comments per review. If feedback exceeds 15 items:
1. Consolidate related points into theme-level comments
2. Post a summary comment to Figma linking to the full Notion breakdown
3. Reserve element-pinned Figma comments for the highest-priority items only

Each comment should be:
- **Concise** — 1-3 paragraphs max
- **Actionable** — specific copy/design changes, not vague direction
- **Tagged** — appropriate `[COPY]`, `[DATA]`, `[A11Y]`, `[BRAND]`, `[UX]` prefix
- **Attributable** — reference node IDs or element names

### Step 6.5: Preview and approve

**Do not post anything until the user approves.** Present the generated feedback for review before proceeding to Steps 7-8.

Display a numbered summary table of all comments:

```
# | Tag       | Section              | Target Node | Tagged To            | Comment
--|-----------|----------------------|-------------|----------------------|---------
1 | [COPY]    | Subject Line         | 2:917       | Jomar Delos Santos   | Subject line 'Finish at {merchant}' is vague — consider...
2 | [COPY]    | Hero Headline        | 2:917       | Jomar Delos Santos   | Hero headline buries the incentive. Lead with...
3 | [UX]      | CTA                  | 2:917       | Conner Palomba       | CTA 'Claim it now' feels promotional — consider...
4 | [BRAND]   | Hero Imagery         | 2:917       | Conner + Jomar       | Abstract J graphic doesn't reinforce checkout context...
5 | [UX]      | NBA Card CTA         | 4:15756     | Conner Palomba       | 'Plan a purchase' is too generic — should be...
```

Then ask the user to choose:

- **"Post all"** — proceed to Step 7 and Step 8
- **"Edit #3"** — user provides revised text for a specific comment; re-display updated table
- **"Remove #4"** — drop that comment from the batch; re-display updated table
- **"Add"** — user provides additional feedback to append; agent structures it (Mode B), adds to the table, re-displays
- **"Change tag on #2 to UX"** — reassign the tag and re-route the person tagging
- **"Looks good but also add something about..."** — agent adds it (Mode B/C), re-displays

Loop until the user says to post. Then proceed to Step 7.

### Step 7: Post to Notion (with round, asset, and @mentions)

Use the mode detected in Step 4. **Every entry must include the round number, asset name, and tag the correct person** — the mechanism differs by mode.

---

#### Step 7A: Database mode — create rows via `notion-create-pages`

When the Notion target is a database with structured columns, create one row per comment using `notion-create-pages`. The database schema tells you which properties to populate.

**Map feedback to database properties:**

| Feedback field | Typical database property | Value |
|---|---|---|
| Round | `Round` or `Round ` (select) | `"Round 1"` |
| Asset / email | unnamed multi_select or asset column | `'["Email 1"]'` |
| Module | `Module` (multi_select) | `'["Header"]'` or `'["Module"]'` |
| Comment text | title property (e.g., `Comment`) | `"[Round 1 · Email] Your feedback..."` |
| Designer/Copywriter | person property | JSON array of Notion user IDs from roster |
| Commenter | person property | JSON array with your own Notion user ID |
| Status | `Status` (select) | `"Not Started"` |
| Notes / tag | text property | `"[COPY] Section name"` |

**Comment text format:** Even in database mode, prefix the title/comment field with `[Round N · Asset]` so the rows are scannable:

```
[Round 1 · Email] Hero headline buries the incentive. Lead with the benefit...
```

**Tag → person routing:** Use the tag routing table from `team-roster.json` to determine which user IDs go in the `Designer/Copywriter` field:
- `[COPY]` comment → copywriter's Notion user ID
- `[UX]` comment → designer's Notion user ID
- `[BRAND]` comment → both designer + copywriter IDs

**Example — batch of rows:**

```
CallMcpTool → user-notion → notion-create-pages
  {
    parent: { data_source_id: "<collection-uuid>" },
    pages: [
      {
        properties: {
          "Comment": "[Round 1 · Email] Subject line 'Finish at {merchant}' is vague — consider 'Complete your purchase at {merchant}'",
          "Round ": "Round 1",
          "": "[\"Email 1\"]",
          "Module": "[\"Header\"]",
          "Designer/Copywriter": "[\"<copywriter-notion-uuid>\"]",
          "Commenter": "[\"<pm-notion-uuid>\"]",
          "Status": "Not Started",
          "Notes": "[COPY] Subject Line & Preheader"
        }
      },
      {
        properties: {
          "Comment": "[Round 1 · Email] Hero imagery doesn't reinforce checkout context. Consider merchant-category imagery.",
          "Round ": "Round 1",
          "": "[\"Email 1\"]",
          "Module": "[\"Module\"]",
          "Designer/Copywriter": "[\"<designer-notion-uuid>\", \"<creative-director-notion-uuid>\"]",
          "Commenter": "[\"<pm-notion-uuid>\"]",
          "Status": "Not Started",
          "Notes": "[BRAND] Hero imagery"
        }
      }
    ]
  }
```

All rows can be created in a single `notion-create-pages` call (up to 100 per batch).

---

#### Step 7B: Page mode — post comments via `notion-create-comment`

When the Notion target is a **page** with a consolidated comments section, post each comment using `notion-create-comment` with rich_text @mentions.

**Comment header format:** Every Notion comment starts with a bold header line:

```
[Round N · Asset Name] [TAG] Section Title
```

For example: `[Round 2 · PP Activation Email] [COPY] Hero Headline`

**Determine who to mention:** Read `team-roster.json` and use the tag routing table. For each comment, append a `mention` rich_text block at the end.

##### First comment: Round overview

Always post a round overview comment first:

```
CallMcpTool → user-notion → notion-create-comment
  {
    page_id: "<page-uuid>",
    selection_with_ellipsis: "9. Consolida...Comments",
    rich_text: [
      { type: "text", text: { content: "[Round 1 · PP Activation Email] Review Overview\n\n" }, annotations: { bold: true } },
      { type: "text", text: { content: "Template: email-review\nDate: May 8, 2026\nFigma: <figma-url>\n\n" } },
      { type: "text", text: { content: "Key themes: transactional framing, dynamic copy for PP states, imagery swap in closing module.\n\n" } },
      { type: "text", text: { content: "cc " } },
      { type: "mention", mention: { type: "user", user: { id: "<designer-notion-uuid>" } } },
      { type: "text", text: { content: " " } },
      { type: "mention", mention: { type: "user", user: { id: "<copywriter-notion-uuid>" } } }
    ]
  }
```

##### Per-section comments with round and asset

Example for a `[COPY]`-tagged comment:

```
CallMcpTool → user-notion → notion-create-comment
  {
    page_id: "<page-uuid>",
    selection_with_ellipsis: "9. Consolida...Comments",
    rich_text: [
      { type: "text", text: { content: "[Round 1 · PP Activation Email] [COPY] Hero Headline\n\n" }, annotations: { bold: true } },
      { type: "text", text: { content: "Reframe to emphasize educational value over promotional claims." } },
      { type: "text", text: { content: "\n\ncc " } },
      { type: "mention", mention: { type: "user", user: { id: "<copywriter-notion-uuid>" } } }
    ]
  }
```

Example for a `[BRAND]`-tagged comment that @mentions both designer and copywriter:

```
CallMcpTool → user-notion → notion-create-comment
  {
    page_id: "<page-uuid>",
    selection_with_ellipsis: "9. Consolida...Comments",
    rich_text: [
      { type: "text", text: { content: "[Round 2 · PP Activation Email] [BRAND] Closing Module Imagery\n\n" }, annotations: { bold: true } },
      { type: "text", text: { content: "Swap product merchandising for account UI screenshot." } },
      { type: "text", text: { content: "\n\ncc " } },
      { type: "mention", mention: { type: "user", user: { id: "<designer-notion-uuid>" } } },
      { type: "text", text: { content: " " } },
      { type: "mention", mention: { type: "user", user: { id: "<copywriter-notion-uuid>" } } }
    ]
  }
```

---

**Posting order (both modes):**
1. **Round overview** (page mode) or first row with overview context (database mode) — round number, asset, date, Figma link, template used, key themes. Tag both designer and copywriter.
2. **Per-segment/section entries** — one per logical grouping, each with `[Round N · Asset]`. Tag the role(s) from the tag routing.
3. **Cross-cutting guardrails** — shared principles with `[Round N · Asset]`. Tag the designer.
4. **Status link** — if this is a follow-up round, note what was resolved since the prior round (e.g., "5 of 8 comments from Round 1 have been resolved").

### Step 8: Post to Figma (batch mode)

Generate a JSON array and use batch mode for reliability:

```bash
python3 ~/.cursor/skills/figma-comment/scripts/figma_comment.py batch \
  --file-key FILE_KEY \
  --json '[{"node_id":"6850:803","message":"Change headline to...","tag":"COPY"}, ...]'
```

### Step 9: Slack digest (optional)

If the user specified a Slack channel or if the team has a standard `#design-reviews` channel, post a summary:

```
CallMcpTool → user-slack → send_message
  {
    channel: "#design-reviews",
    message: "Round 2 review posted: PP Activation Email\n• 8 comments on Notion brief: [link]\n• 12 comments pinned in Figma: [link]\n• Template: email-review\n• Key themes: transactional framing, dynamic copy, imagery swap\n• 5/8 Round 1 comments resolved\ncc @Designer @Copywriter"
  }
```

**Slack message format:**
- Round number and asset name in the first line
- Links to both Notion and Figma
- 2-3 key themes (not the full feedback)
- If follow-up round, how many prior-round comments were resolved
- Tag both the designer and copywriter by name from the roster: `cc @Designer @Copywriter`

### Step 10: Report results

Summarize what was posted:
- **Mode used** — database (rows created) or page (comments posted)
- **Round and asset** — e.g., "Round 2 · PP Activation Email"
- Number of Notion entries (rows or comments) and where they live
- Number of Figma comments, which nodes, and batch success/failure count
- Who was tagged (designer, copywriter) — via person property (database) or @mention (page)
- If follow-up round: how many prior-round entries were resolved vs still open
- Links to both the Notion page/database and Figma file for verification
- Whether Slack was notified

## Follow-up workflows

### "What's still open from my last review?"

```bash
python3 ~/.cursor/skills/figma-comment/scripts/figma_comment.py diff \
  --file-key FILE_KEY --author "Reviewer Name"
```

Then update Notion with the status:

**Database mode** — update existing rows' `Status` property from `"Not Started"` to `"Complete"` for resolved items using `notion-update-page`. For still-open items, leave as-is.

**Page mode** — post a status comment referencing the round and asset:

```
CallMcpTool → user-notion → notion-create-comment
  {
    page_id: "<page-uuid>",
    selection_with_ellipsis: "9. Consolida...Comments",
    rich_text: [
      { type: "text", text: { content: "[Round 1 · PP Activation Email] Status Update (May 8)\n\n" }, annotations: { bold: true } },
      { type: "text", text: { content: "7/11 comments from Round 1 resolved. 4 still open:\n• [COPY] Hero headline framing\n• [UX] CTA hierarchy in closing module\n• ..." } },
      { type: "text", text: { content: "\n\ncc " } },
      { type: "mention", mention: { type: "user", user: { id: "<designer-notion-uuid>" } } }
    ]
  }
```

### "Consolidate all reviewers' feedback"

```bash
python3 ~/.cursor/skills/figma-comment/scripts/figma_comment.py consolidate \
  --file-key FILE_KEY
```

Then post the consolidated view to Notion, grouping by node and deduplicating.

**Database mode** — the database already groups by Round, asset, and Module. Create summary rows or update `Notes` on existing rows to flag duplicates/conflicts.

**Page mode** — post a consolidated comment:

```
CallMcpTool → user-notion → notion-create-comment
  {
    page_id: "<page-uuid>",
    selection_with_ellipsis: "9. Consolida...Comments",
    rich_text: [
      { type: "text", text: { content: "[PP Activation Email] Consolidated Feedback (Rounds 1-2)\n\n" }, annotations: { bold: true } },
      { type: "text", text: { content: "3 reviewers across 2 rounds. Grouped by element:\n\n..." } }
    ]
  }
```

**Both modes:**
- If multiple reviewers flagged the same issue → "Multiple reviewers identified X (Rounds 1, 2)"
- If reviewers conflict → surface both positions and ask for a decision
- Attribute unique perspectives to specific reviewers with their round number

### "Weekly design review sync"

For recurring syncs, run `status` across all active files:

```bash
python3 ~/.cursor/skills/figma-comment/scripts/figma_comment.py status --file-key FK1
python3 ~/.cursor/skills/figma-comment/scripts/figma_comment.py status --file-key FK2
```

Post a digest to Slack with open comment counts per file.

### "Summarize action items for [person]"

**Trigger:** User asks who owns what, or for a per-person action-item list from a consolidated comments section — e.g. "summarize the action items for George (copywriter) and Rawa (designer)", "what's on the designer's plate?", "give me a bulleted to-do list per owner".

Produce an owner-grouped, bulleted summary of action items pulled from the consolidated comments — **don't post anything**, this is a read-only reporting workflow.

1. **Fetch the consolidated comments.** Use `notion-fetch` on the page/database URL. If the consolidated section is an inline database (look for a `<database url=... data-source-url="collection://...">` tag), fetch the data source to get its schema, then `notion-query-data-sources` to pull every row:

```
CallMcpTool → user-notion → notion-query-data-sources
  {
    data: {
      data_source_urls: ["collection://<uuid>"],
      query: "SELECT \"Comment\", \"Category\", \"Asset\", \"Owner\", \"Status\", \"Round\", \"Notes\", \"Commenter\" FROM \"collection://<uuid>\""
    }
  }
```

   In **page mode** (no database), read the comments via `include_discussions: true` and treat the @mentioned person on each comment as its owner.

2. **Resolve people to Notion user IDs.** The `Owner`/`Commenter` fields hold user IDs (e.g. `user://<uuid>`). Map the names the user gave (e.g. "George", "Rawa") to IDs using the page's `Copywriter`/`Designer` properties or `team-roster.json`; fall back to `notion-get-users` by name. A comment can be co-owned — include it under every owner listed.

3. **Group and classify.** For each requested person, list their items grouped by status:
   - **Open / needs action** — `Status` is `Open` (or not `Addressed`/`Approved`).
   - **Shared with [other person]** — co-owned items, called out so it's clear it's a joint task.
   - **Already addressed** — `Addressed`/`Approved`/`Answered`, listed briefly so they know it's done unless reopened.

   For each item give a one-line actionable summary (pull the concrete ask from `Comment` + `Notes`), and tag the asset (e.g. Email A) and category (Copy, Legal, etc.) where useful.

4. **Surface blocking dependencies.** Note any open items owned by *other* people that gate the requested person's work (e.g. a PM still owes merchant recs or legal disclosure language), so the summary is actionable rather than siloed.

5. **Offer next steps** — e.g. write the per-person to-dos back to the database (`Status`/`Owner` via `notion-update-page`) or post the summary to Slack — but only on request.

## Example prompts

| User says | Input mode | Agent does |
|---|---|---|
| "Review this email design and post to the brief" | Auto-review | Generate feedback from template → preview → post |
| "Review this design and add to the tracking database" | Auto-review | Same, but detect database mode for Notion |
| "Post these comments: hero needs work, CTA too aggressive" | User-provided | Structure the raw feedback → preview → post |
| "Here's my feedback: [bullet list]" | User-provided | Tag, route, format each item → preview → post |
| "Feedback themes: transactional framing, imagery, dynamic copy" | Theme-based | Expand themes into specific comments → preview → post |
| "I have concerns about accessibility and CTA hierarchy" | Theme-based | Expand into actionable a11y + UX comments → preview → post |
| "Run an a11y audit on this screen" | Auto-review | Template: a11y-audit → preview → post |
| "What's still open from my review?" | — | `diff --author` → status update |
| "Consolidate everyone's feedback on this file" | — | `consolidate` → grouped entries |
| "Review v2 — what changed since my last feedback?" | — | `diff` → delta-only review |
| "Summarize the action items for George and Rawa" | — | Query consolidated comments → group by owner → bulleted per-person to-do list (read-only) |

## Comment quality guidelines

- **Round and asset in every comment** — every Notion comment header must start with `[Round N · Asset Name]` so the thread is scannable across review cycles
- **Tag everything** — use `[COPY]`, `[DATA]`, `[A11Y]`, `[BRAND]`, `[UX]`, `[LEGAL]`
- **Mention the right person** — every Notion comment must @mention the role owner via the `mention` rich_text type; every Figma comment auto-tags via `team-roster.json`
- **Be specific** — "Change headline to X" not "consider updating the headline"
- **Reference data** — cite performance metrics in the overview comment
- **Element-level precision** — pin to specific nodes, not general areas
- **Dynamic copy** — call out where content should vary by user state
- **Respect the guardrail** — max 15 Figma comments; consolidate beyond that
- **Diff on iteration** — acknowledge addressed feedback; reference prior round number explicitly
