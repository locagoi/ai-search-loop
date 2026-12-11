---
name: geo-weekly
description: "Use when a workspace wants to measure and improve every week whether AI search names it (GEO): maintain target prompts, measure mentions, find gaps, draft one page per gap for approval. Not for classic Google rankings or other people's websites."
source: "gtm-goat-catalog/geo-woechentlich"
source_version: 1
owner: platform
main_kpi: "Share of target prompts that name your brand or domain"
efficiency_kpi: "Credits per measured prompt and pages per new mention"
expected_range: "EXPECTED_RANGE (set from your own baseline)"
min_n: MIN_N
stop_criterion: "no new mention after MAX_FLAT_WEEKS weeks of new pages; check the cited sources again"
evidence_level: hypothesis
params:
  - name: brand
    description: "Name of the workspace as an answer would mention it (company name, product name)"
    default: null
  - name: domain
    description: "Your own website domain; an answer linking to this domain counts as a mention"
    default: null
  - name: prompt_count
    description: "How many target prompts are measured per week"
    default: TARGET_PROMPT_COUNT
  - name: pages_per_week
    description: "How many page drafts per week are created for the largest gaps"
    default: TARGET_PAGES_PER_WEEK
  - name: audience
    description: "Who the target prompts are phrased for (ICP)"
    default: null
    source: "wissen:icp"
  - name: offer
    description: "What the workspace offers; the questions it should be named for come from it"
    default: null
    source: "wissen:offer"
  - name: evidence
    description: "Evidence (numbers, cases, quotes) every page rests on"
    default: []
    source: "wissen:proof"
tools: [wissen_asset_list, wissen_asset_get, list_memories, save_memory, research_web, read_page, find_tools, call_tool]
cost: "Every measured target prompt is a research_web call through the connected research provider and is booked there at the provider's price in credits (prompt_count calls per run); page drafts and approval cost nothing."
kpi: "Share of target prompts whose answer names brand or domain (named / measured), per week against the previous week"
steps:
  - id: orient
    title: "Read audience, offer, evidence and the target prompts of previous weeks"
    tools: [wissen_asset_list, wissen_asset_get, list_memories]
    gate: "An ICP or offer asset exists; the note 'GEO target prompts' from list_memories is read or provably missing"
    check: "Read audience and offer back in one sentence each and name them in the result"
    on_error: "No knowledge: warning evidence_gap in the result, derive target prompts only from brand and domain"
  - id: target_prompts
    title: "Set target prompts: the questions in which the audience should find the workspace"
    tools: [save_memory]
    gate: "Exactly prompt_count prompts, phrased the way a person from the audience asks, none names brand or domain; the same list as last week unless one prompt is replaced on purpose (reason in the result)"
    check: "save_memory only on the first run or when a prompt is replaced; then update with memory_id instead of creating a new note"
  - id: measure
    title: "Ask every target prompt in AI search and count mentions"
    tools: [research_web]
    gate: "One research_web call per prompt with the prompt verbatim, all in parallel; per prompt named yes or no, the position of the first mention and the competitors named with their sources"
    check: "Named only counts when brand or domain appears in the answer text or in the sources; a prompt without an answer counts as not measured, not as not named"
    on_error: "No research provider connected: the run ends with warning provider_missing, no estimate"
  - id: gaps
    title: "Gaps: prompts without a mention, ordered by closeness to the offer"
    tools: [read_page]
    gate: "Per gap: the prompt, who was named instead of the workspace, and which source carried the answer"
    check: "For the top gap read the most cited source with read_page: what does it answer that your own website does not"
  - id: pages
    title: "Write one page draft per gap (pages_per_week)"
    tools: []
    gate: "Every draft answers its prompt in the first paragraph, names the brand, rests on evidence from the knowledge (asset name) and has title, URL path, meta description and an FAQ with the prompt as a question"
    check: "Reuse evidence and sources from orient and gaps, no second call; no number, customer or quote without evidence in the knowledge; no draft duplicating a draft of previous weeks"
  - id: approval
    title: "Put drafts up for approval; publishing only after the owner's click"
    tools: [find_tools, call_tool]
    gate: "Every draft is in the result for the approval card of the workflow template; only after approval does the workspace's website tool (find_tools 'cms', 'webflow' or 'wordpress') create the page, as a draft if the tool can"
    check: "No page is published without approval"
    on_error: "No website tool connected: the draft stays in the result, warning cms_missing"
  - id: lesson
    title: "Store the KPI and the lesson"
    tools: [save_memory]
    gate: "Note 'GEO measurement': week, named / measured, list of prompts with a mention; continue it with memory_id"
    check: "KPI in the result with the previous week; one lesson (which page or source brought a new mention) stored"
---

# /geo-weekly: measure AI search mentions every week

Runs natively in GTM GOAT; with any agent via the GTM GOAT MCP. Start: [create a workspace](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=ai-search-skills&utm_content=geo-weekly), then connect your agent as described in the [repo README](../README.md).

## Uses

It uses these GTM GOAT modules:

- [01-knowledge-from-customer-data](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/modules/01-knowledge-from-customer-data.md)
- [10-measure-and-scale-winners](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/modules/10-measure-and-scale-winners.md)

## Purpose

Once a week it is measured in how many target prompts an AI search names the workspace, and for the largest gaps one page each is drafted that answers the question better than the source cited so far. Publishing only after the owner's approval; measuring is automatic. The skill is the process behind the workflow template "GEO weekly". Without GTM GOAT, the local skills [scan](scan.md), [ai-visibility](ai-visibility.md) and [geo](geo.md) cover the same loop.

## Steps

1. **orient**: `wissen_asset_list` (icp, offer, proof), details via `wissen_asset_get`; `list_memories` for the notes "GEO target prompts" and "GEO measurement".
2. **target_prompts**: questions of the audience about the problem the offer solves ("Which providers help with ...", "How do I solve ...", "Alternative to ..."). The list stays the same across weeks, otherwise the KPI is not comparable.
3. **measure**: `research_web({query: <prompt>})` per prompt, all in parallel. Named when brand or domain appears in the text or the sources; note competitors and sources.
4. **gaps**: prompts without a mention, closest to the offer first. Read the most cited source with `read_page`.
5. **pages**: a page draft per gap from the evidence and sources already read: answer in the first paragraph, evidence, FAQ, meta.
6. **approval**: drafts go into the approval card; after approval the connected website tool (`find_tools`, then `call_tool`) creates the page.
7. **lesson**: continue KPI and lesson with `save_memory`.

## Never

- Never publish a page without the owner's approval.
- Never count a mention that is not in the answer text or the sources.
- Never invent a number, customer or quote that is not evidence in the knowledge.
- Never swap the target prompts from week to week without a reason.

## Example

Workspace "Acme" (domain acme.example.com), prompt_count and pages_per_week set.

1. Target prompts from ICP and offer, for example "Which suppliers deliver roofing material straight to the job site?".
2. Measurement: named in some answers this week, fewer last week.
3. Top gap: "alternative to picking up material at the wholesaler"; a comparison article is cited.
4. One page draft "Job site delivery for roofers: comparison and process" with a proof asset as evidence.
5. The owner approves, the website tool creates the page as a draft; lesson stored.

## Done when

- All target prompts are measured, the KPI is in the result with the previous week.
- pages_per_week drafts with evidence are up for approval.
- The notes "GEO target prompts" and "GEO measurement" are continued.

## Evidence

Evidence level: hypothesis. What works for your site is measured by the KPI above.
