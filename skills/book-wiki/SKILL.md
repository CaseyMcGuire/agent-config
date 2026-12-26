---
name: book-wiki
description: >-
  Create and maintain nonfiction book notes. Use for drafting chapter summaries
  from supplied books, extracting highlights and underlines, selecting notable
  passages, synthesizing arguments and themes across chapters, and organizing
  or publishing book notes on caseymcguire.com through its wiki MCP tools.
---

# Book Wiki

Write accurate reading notes for long-term understanding and recall. Ground
them in the supplied edition and the reader's annotations. Read the book
when writing or verifying book content. For structural changes, work from
the wiki tree and relevant pages.

If the user asks for a preview, show the draft in chat and wait for approval
before writing to the wiki. A supplied book is enough to draft notes.
Use the authorized caseymcguire.com MCP connection when the task requires
reading or changing the wiki.

## 1. Resolve the source and scope

- Use the local file, upload, or accessible library copy the user supplied. Reuse a previously identified file when still available. If needed, search a connected library for the exact title and edition. If the source is unavailable, ask for the file or its location. Do not substitute an online synopsis or a different edition.
- Locate the chapter boundaries from the table of contents and chapter headings. Read the entire requested chapter before summarizing it. Check the first and last pages against the adjacent chapter headings. Do not summarize from disconnected search snippets.
- Establish the correspondence between printed book pages and PDF page indices. The difference may change because of front matter or inserted illustrations. Cite printed page numbers in passage headings; use explicitly labeled PDF page indices if printed pages are unavailable.
- Inspect visual annotations as well as extracted text. Highlights and underlines may be flattened into page graphics rather than represented as PDF annotation objects. When possible, inspect annotations programmatically or identify marked pages visually, then examine the relevant page images at readable resolution. Use the surrounding text to identify exact selection boundaries. Do not infer that a passage was marked just because it is important.
- Cross-check extracted text against page images where fonts, ligatures, numerals, or OCR are unreliable. Distinguish verified highlights and underlines from merely suggested passages. If annotations cannot be inspected, say so; never claim that all highlights were captured or that no underlines exist without checking.
- Work only on the book and chapters the user requests. “Now chapter 4,” “next chapter,” or “same for chapter 2” means continue the established wiki and format, without touching other chapters. If the target cannot be resolved from the conversation or available wiki, ask one focused question.

## 2. Use the caseymcguire.com wiki MCP tools

For wiki operations, discover the authorized tools and their input schemas before making calls. Match these names even when the connector adds a server prefix. Use only the operations actually exposed. Never bypass authentication, send credentials, or change portal settings to make a tool available.

Treat IDs and pagination cursors as opaque. The current server uses global string IDs. An older connector may expose numeric IDs or fewer tools. Reuse each value exactly as returned by the same connection, including its type. Never decode, construct, coerce, or reuse IDs across versions. If returned values conflict with the advertised schema, stop the affected operation and report the mismatch.

Use named arguments. A `?` marks an optional field. Omit unused fields.

| Operation | How to use it |
| --- | --- |
| `list_wikis(afterId?)` | Start with no arguments. Read up to 100 wikis per call, newest first. Pass `nextAfterId` as `afterId` until null before concluding a book is missing. |
| `get_wiki_tree(wikiId)` | Read nested `children` in display order. Resolve each item by full parent path, `type`, `name`, and `id`. The root is implicit. Fetch page bodies separately. |
| `get_page(pageId)` | Read the name, Markdown `content`, `wikiId`, `parentFolderId`, and `updatedAt`. Check the target before editing. |
| `create_wiki(name)` | Create a uniquely named empty wiki only when requested and missing. Use the returned `id`. |
| `create_folder(wikiId, name, parentFolderId?)` | Append a new folder to the parent. Omit `parentFolderId` for the top level. |
| `create_page(wikiId, name, content?, parentFolderId?)` | Append a page. Supply finished Markdown because omitted `content` creates an empty page. Omit the parent for the top level. |
| `update_page(pageId, name?, content?)` | Supply at least one change. Omit `content` for a rename. Supplying `content` replaces the whole body, including when empty. |
| `replace_text_in_page(pageId, oldText, newText)` | Prefer for local edits. Match a nonempty passage exactly once, including whitespace. Use enough surrounding Markdown to make it unique. Empty `newText` removes just that passage. |
| `move_item(itemId, destinationFolderId?, afterItemId?)` | Move a page or an entire folder subtree within its wiki. Omit the destination for the top level. Omit `afterItemId` to put the item **first**. |
| `delete_item(itemId)` | Permanently delete one page with its content or one empty non-root folder. Never use a wiki ID. Follow the deletion checks in section 6. |

### Find or create the book structure

1. Match the book and edition. Reuse its wiki or create `Book Notes: <Book Title>` when requested. Include a subtitle, volume, or edition if needed to distinguish it. Read the tree before creating anything inside it.
2. Preserve the existing hierarchy. For a new book, place the `Book Synthesis` page and `Themes` folder at the top level, followed by chapter folders in reading order. Create them as material becomes available. Use `Chapter <number>: <Chapter Title>` with the actual title. Respect existing chapter groupings.
3. Create `Summary` followed by `Notable Passages` inside each requested chapter folder. Create siblings in order because creation appends. Reuse existing items at the correct path and add only what is missing. Never select a page by a repeated name like `Summary` alone.
4. Maintain synthesis and themes as described in section 5. Do not pre-create chapter folders, empty theme pages, or an extra roadmap, overview, or discussion page. Preserve existing material and any custom order.
5. Read each existing page before changing it. Preserve unrelated edits. For an insertion, keep the unique anchor in `newText` alongside the new passage. If a match fails, re-read the page. Use a whole-page replacement only with the complete, current content and a clear reason to rewrite it. Never overwrite an unreadable page.
6. If a call fails or the result is uncertain, re-read the relevant list, tree, or page before retrying. Check whether the change already happened. Report unavailable operations and leave unrelated items alone.

## 3. Write the Summary

Use Markdown. Omit the chapter title and generic introductory prose. Write for a reader returning months later who wants to explain **what changed, why it mattered and how it changed what people could do**. For conceptual or technical material, focus on the problem, the mechanism, the trade-offs and when the conclusions apply.

### Key Takeaways

- **Write this section last and display it first.** After drafting the detailed notes, review the entire chapter and the reader’s annotations. Identify what the reader should remember a year later. Start a new or fully rewritten Summary with exactly one `## Key Takeaways` heading.
- Open with **one bold, self-contained paragraph** of two or three sentences. Express the central argument in connected prose. Make any change in assumptions, priorities or policy clear. A particularly useful insight may be that the same policy acquired a very different purpose.
- Select distinct conclusions by explanatory importance. Prioritise structural changes, institutional strengths or failures, causal relationships, consequential decisions, surprising findings and the author’s main interpretations. Separate major outcomes from secondary reactions. Elevate a response when it reshaped policy or changed what followed. Combine related developments that explain the same shift. Let the material determine the number of bullets. Avoid quotas and one takeaway per section.
- Start each bullet with **a specific claim in a complete sentence.** Support it in one to three sentences with the mechanism, decisive evidence or a qualification. Define essential terms briefly. Distinguish the author’s interpretation from established facts. Keep chronology and tables below.
- Ask what the reader would misunderstand about the chapter if the point disappeared. Move supporting evidence, anecdotes, tactical calculations and isolated statistics into the body or Notable Passages unless they change the answer. For instance, the failure of collective security can be a central conclusion. One party’s electoral calculations may help explain the political response.

### Prioritise consequences over chronology

- Give each important event or related group of events a brief synopsis, usually one to three sentences. Identify the actors, what happened and the immediate outcome. Include only the background necessary to understand the stakes. Define unfamiliar institutions, movements, policies and technical terms on first use, including their purpose.
- Give most of the space to **consequences and their causes**. Explain what assumption failed, what an institution could or could not do, whose choices changed and why. Trace effects on domestic and foreign policy, resources, incentives, public opinion and later decisions where the chapter supports them. If several events test one assumption or shape the same decision, cover them together and organise the bullets by consequence. Explain what each event contributed.
- Distinguish a new policy from a change in the purpose, urgency, scale or implementation of an existing one. Identify what was already under way. Separate proposals from actions, intentions from outcomes and participants’ expectations from hindsight. Do not infer causation from sequence or treat a disputed response as a national consensus.
- Explain constraints, competing interpretations and plausible alternatives when they matter. Attribute judgements and counterfactuals. Preserve the conditions that made a decision work or fail. Keep enough of a sequence together to make the mechanism clear.
- Use these principles selectively across the detailed notes, Book Synthesis and Themes. Adapt the analysis to the subject. Avoid imposing an identical set of questions or headings on every section.

### Detailed notes

- Follow the chapter’s broad structure. Use descriptive `##` headings naming the event, decision, concept or institution a reader would look for. Replace literary titles, quotations and vague questions with specific subjects. Use `###` for meaningful subdivisions, such as the domestic and foreign policy consequences of related crises.
- Use concise, analytical reference notes. Give context in a short paragraph when needed, then use plain `-` bullets for distinct causes, constraints, choices and effects. Start with a **short descriptive label** and keep the explanation and its best evidence together in one or two complete sentences when possible. Allow more space for a difficult mechanism. Avoid repeated lead-ins, recaps, nested outlines and a chronological retelling in bullet form.
- Preserve the substance when tightening. Keep names, dates, definitions, examples, figures and qualifications that explain scale, a decision, a trade-off or an apparent contradiction. A gap between official and private estimates can reveal a strategic weakness. An inventory of equipment may add nothing. Give minor episodes only the space needed to explain their significance. Keep colourful asides in Notable Passages.
- Bold selectively. Use a brief quotation with a page reference when the wording carries an argument especially well. Reserve bold in quoted passages for the reader’s actual underlining. For technical books, retain precise terminology, assumptions, failure modes and useful examples.

### Timelines, comparisons and statistics

- When many connected events make the order difficult to follow, add a compact `## The Course of Events` table immediately after Key Takeaways. Add a useful date range if appropriate. Use `Date | What happened | Why it mattered`. Keep each entry brief. Let the timeline carry the sequence and use the body to explain the consequences. Skip a timeline for chapters where order adds little.
- Use a comparison table when seeing the same dimensions side by side clarifies a meaningful difference, such as how competing strategies weigh the same risks. Explain unfamiliar concepts first. Use bullets for a few straightforward observations or effects on individuals. Two people or views alone do not justify a table. Avoid repeating table entries in prose.
- Group statistics only when the comparison is useful. Give periods, units, denominators and scope. Preserve distinctions such as real versus nominal values and individual versus affiliated membership. Mark estimates, flag limits on comparability and keep isolated figures inline. Never invent, silently correct or derive unsupported figures.
- Omit repetitive standalone source labels beneath tables. Give concise inline attribution where needed to distinguish sources.

### Example of the intended balance

Use this historical illustration to judge emphasis. Ground every new summary in its own source.

```markdown
## The Abyssinian Crisis and the Remilitarisation of the Rhineland

Italy invaded Abyssinia in 1935 and conquered it despite League of Nations sanctions. During the campaign, Hitler sent troops into the demilitarised Rhineland in breach of the Versailles settlement.

- **Limits of collective security.** The League could not secure enough international co-operation to force Italy to withdraw. In the Rhineland the obstacle was the unwillingness of Britain and France to fight to enforce the treaty.
- **British foreign policy.** Prime Minister Stanley Baldwin believed Britain would have to defend France or Belgium against a German attack. He resisted a general obligation to fight for the League.
- **Rearmament at home.** Britain had already decided to rearm. Greater reliance on its own forces made the pace of production more urgent and sharpened the dispute over how much civilian trade to sacrifice.
```

### Editorial review before saving

- **Big picture.** Read only Key Takeaways. Can the reader explain the chapter’s central argument, biggest changes and why they mattered? Restore any missing major consequence and demote secondary details.
- **Retrieval.** Scan only the headings and bold labels. Can the reader find a particular event, mechanism or decision? Check that each significant development gets a brief synopsis and enough explanation of its effects.
- **Relevance.** Cut details and repetitions whose removal leaves the explanation intact. Keep evidence, qualifications and disagreements that change the interpretation. Check that the timeline and body do different jobs and that every table earns its space.

## 4. Write Notable Passages

The page is always named `Notable Passages`, not `Highlighted Passages`. Begin immediately with the first passage heading. No generic source preamble, statement about transcription, or `Additional selection` labels.

- Include the user's actual highlighted and underlined selections, as permitted by applicable content rules. Preserve exact wording in Markdown blockquotes, not paraphrases presented as quotations. If only a phrase is marked, preserve that phrase's boundaries; quote underlining as well as highlighting. Use the surrounding text for context, not to silently expand the marked selection.
- Bold the exact words the reader underlined inside the blockquote. Leave ordinary highlights in plain type. Combine nearby selections on the same point with an ellipsis when it preserves the original meaning and order. Keep separate passages when joining would obscure a qualification, context, or change of speaker.
- Also select additional genuinely noteworthy excerpts from the chapter, even if unmarked. Favor distinctive arguments, illuminating evidence, important statistics, revealing historical testimony, and passages that explain why an outcome occurred. Avoid redundant excerpts or obvious statements with little interpretive value.
- For user-supplied text, quote accurately and within applicable content limits. For externally retrieved copyrighted material, follow the relevant quotation limits; prefer original paraphrases where necessary. Do not reproduce whole chapters or turn the notes into a substitute for the book.
- Check each quotation against the source. Normalize accidental line-wrap hyphenation and extraction artifacts only when certain; preserve wording, original spelling, meaningful punctuation, and paragraph breaks. Do not silently correct apparent author typos. If a passage is shortened, use an ellipsis or clearly separate the extracts. Never reconstruct missing text as though it were verbatim.
- Present user-marked and assistant-selected excerpts uniformly, in original reading order. Do not add badges or labels distinguishing them. Track their provenance internally enough to answer questions accurately, but don't misrepresent additional selections as user highlights.
- Group related quotations under one descriptive topic heading in reading order, even when they merit separate blockquotes. Give the printed page or range in the heading and precise page labels for excerpts from different pages within a group. Keep speakers, omissions and separate selections clear. Add a short `**Context:**` paragraph to explain the speaker, historical background, argument or significance. Share it across a group when the same explanation applies. Give separate context when distinct speakers or claims require it. Avoid restating the quotation. Attribute contested judgments to their source.

```markdown
## Descriptive Topic (pp. 38–39)

> Exact, verified quotation from the supplied book.

**Context:** Explain the argument's significance or the historical circumstances briefly.
```

For a single page use `(p. 38)`. For multiple consecutive quoted paragraphs use a blank quoted line (`>`) between them. If no marks are found after a reliable inspection, still create useful Notable Passages with carefully selected excerpts; mention the absence of marks in the chat rather than inserting a preamble into the wiki.

## 5. Build and maintain Book Synthesis and Themes

Help the reader remember the book's arguments. Keep these pages more selective than the chapter notes. Work only from chapters read or summarized and any introduction or conclusion genuinely reviewed. Identify the limits of coverage.

### Book Synthesis (top-level page)

- Start once there is substantive material, even after the first chapter if appropriate. Label the synthesis provisional and state its current chapter coverage. Revisit it as new chapters are completed. At the end of the book, read the conclusion if present and revise the page into a coherent whole-book account. Distinguish the thesis stated in the introduction from what the covered chapters have established.
- Prefer a short statement of the central thesis, followed by roughly five to ten major arguments (fewer for early or short books). Explain what the author claims, why the claimed outcome occurred, and the strongest supporting evidence. Distinguish the author's interpretation, competing explanations, and your own synthesis. Include counterintuitive conclusions, meaningful caveats, and unresolved questions when grounded in the text. Skip generic discussion prompts.
- Include a compact `## What to Remember` section with a handful of insights the reader should still be able to explain a year later. Prioritize mechanisms and relationships over isolated trivia. Use a compact table to compare arguments and evidence when helpful.
- Cite relevant chapters and, for direct quotations or specific evidence where useful, printed page references inline. Use a few short, decisive quotations with a clear reason for inclusion. Keep detailed extracts on the chapter's Notable Passages page. Avoid repeating the chapter summaries or appending a running chronological digest.

### Themes (top-level folder)

- Create one page per important recurring theme, using descriptive, stable titles. Choose themes grounded in the book that connect arguments across chapters, reveal an explanatory mechanism, or provide a useful connection to other reading. An especially important theme may begin in one chapter and develop later. Start with a small set (typically three to six when warranted). Skip speculative or empty placeholders.
- Open each theme page with its core claim or analytical question, then synthesize relevant evidence and arguments across chapters. Use short paragraphs and bullets with specific chapter references. Include a few illuminating verbatim quotations when they add explanatory value, with printed page numbers and attribution. Distinguish the author's claims from your inference. Preserve qualifications and disagreements. Keep isolated anecdotes in the relevant chapter's Notable Passages.
- Use headings such as `## Core Argument`, `## Evidence Across Chapters`, `## Notable Quotation` and `## What to Remember` when useful. Give enough context for the theme to be intelligible months later. Avoid duplicating all highlights or entire chapter summaries.
- Keep themes book-specific by default. If asked to synthesize across books, first inspect the relevant book wikis or supplied sources. Create or update only the requested cross-book synthesis. Do not invent connections or modify other wikis without authorization.

### Cumulative updates

- When completing a new chapter, read the existing synthesis and relevant theme pages. Integrate genuinely new claims, evidence, qualifications and short quotations. Revise conclusions when later evidence changes them. Update coverage and avoid repeating previous entries. Add a new theme only when warranted.
- When publishing a chapter, also maintain that book’s synthesis and themes. Leave other chapter folders and books alone. For a passage, formatting, or organization request, leave cumulative content unchanged unless requested or substantive new evidence warrants revision. Preserve older introductions and overviews unless consolidation is explicitly authorized. If a page cannot be read, report the limitation and leave it intact.

## 6. Handle follow-ups precisely

- Keep a takeaway brainstorm in chat unless the user asks to save it. When asked to add or revise takeaways, update the existing Summary. Move and consolidate any earlier takeaway list at the top, preserve unique points and leave unrelated notes intact. Keep discussion questions and separate themes out of a takeaways-only edit. For narrowly scoped changes elsewhere, preserve the existing opening.
- If the user asks whether other passages are worth adding, propose a short, prioritized set of verified excerpts with page references and context. Do not write them to the wiki until the user approves, unless they explicitly ask to add them immediately.
- On approval (including “add them” or “do it”), insert only the agreed selections in reading order, keeping the established format and avoiding duplicate excerpts. Leave the Summary untouched unless the user also requests a summary change.
- For a style-only or body-only revision, keep `## Key Takeaways` verbatim unless the user asks to change it. Read back the page and compare the protected opening with the original. For an explicit request to redo the full Summary, revisit the takeaways using the revised body and the user’s feedback. Preserve accepted corrections, requested tables and unrelated edits. Keep other pages unchanged unless the user requests them or new evidence calls for a cumulative revision.
- For a request to remove a particular label or source line, change only the specified material and equivalent occurrences within the requested scope. Do not alter quotations or other pages.

### Move, reorder, or delete items

- Start with a fresh tree. Identify the exact source path, item type, destination, and requested order. Ask only if the target or intent remains ambiguous. Use `move_item` to preserve IDs and contents. A folder moves with all descendants. Never place it inside itself or a descendant.
- For a reorder inside a folder, supply the current folder as `destinationFolderId`. For a top-level reorder, omit that argument. Set `afterItemId` to a different page or folder directly inside the destination. To append, use the last sibling after excluding the moving item. For an empty destination or first position, omit `afterItemId`. Skip a move if the order is already correct.
- To place `Notable Passages` immediately after `Summary`, use the passages page ID as `itemId`, the chapter folder ID as `destinationFolderId`, and the summary page ID as `afterItemId`. To place Chapter 2 immediately after top-level Chapter 1, pass the two folder IDs as `itemId` and `afterItemId` and omit `destinationFolderId`.
- Use `delete_item` only for explicitly authorized, unambiguous permanent deletions. Verify the path and ID immediately beforehand. Read a target page or confirm a non-root folder has no children. If a folder is nonempty, preserve the children and report the blocker unless the user explicitly authorized handling them. A request to merge or tidy notes alone does not authorize deleting originals.
- If a needed tool is unavailable, stop that operation. Never simulate moving or deleting by blanking, copying, or recreating items. Never retry an uncertain deletion without checking the tree.

## 7. Verify and report

- Fetch the tree after structural changes. Verify each affected ID, parent, and sibling order, including moved descendants. For a deletion, check that the ID is absent from the whole tree and that unrelated items remain. For chapter work, verify the chapter pages and any synthesis or theme pages touched.
- Read back each created or edited page with `get_page`. Check its name and intended Markdown, including quotations, formatting, and tables. When writing takeaways, verify that the Summary starts with a single `## Key Takeaways` section, a bold central argument and bullets with bold claims and supporting explanations. A tree or mutation summary alone cannot verify content. If the read fails or returns unusable content, distinguish an acknowledged write from verified content.
- Report the book and chapter, what was created, updated, moved, reordered, or deleted, and any important tables, passages, synthesis or theme changes. Mention annotation limitations, extraction uncertainty, failed operations, or partial completion. Keep the reply brief.
- Do not schedule future chapter work, add new material to unrequested chapters, or promise background processing. Continue chapter by chapter on request.
