# n8n SEO Content Pipeline

**Keyword in, WordPress draft out: a blog post briefed on what currently ranks, with a banner and
inline images already uploaded.** Built as an n8n workflow so a content team can see and edit
every step.

## The problem

- An LLM asked to "write a blog post about X" guesses the length and structure. What actually
  ranks for X is measurable.
- Images are the slow part of publishing a draft: writing prompts, generating them, uploading
  them, and placing them in the right spots.
- Copying a generated article into WordPress breaks tables and loses formatting.

## How it works

```mermaid
flowchart LR
    KW[/Keyword/] --> CA[competitor_analysis.py<br/>top results: word counts,<br/>H2 structure]
    CA --> BRIEF[Code: brief<br/>drop pages under 600 words,<br/>target = avg × 1.1]
    BRIEF --> WRITE{{Gemini 2.5 Flash<br/>writer prompt:<br/>superset outline,<br/>snippet answer, HTML tables,<br/>IMAGE placeholders}}
    WRITE --> MD[Markdown → HTML]
    MD --> BP{{Gemma 3<br/>banner image prompt}}
    BP --> IMG[Pollinations<br/>image generation]
    IMG --> UP[WordPress<br/>upload media]
    UP --> EX[Code: find<br/>IMAGE placeholders]
    EX --> LOOP[[Loop per placeholder:<br/>generate → upload]]
    LOOP --> SWAP[Code: swap placeholders<br/>for figure tags]
    SWAP --> WP[(WordPress REST<br/>save as draft +<br/>featured image)]
```

1. **Competitor brief.** A Python script, run on the n8n host, collects word counts and H2
   outlines for the pages ranking for the keyword. A Code node drops pages under 600 words
   (usually tools, not articles) and sets the target length at 10% above the average, with a
   2,000-word fallback.
2. **Writing.** Gemini 2.5 Flash gets the competitors' outlines and is asked for:
   - a superset outline;
   - a 40–50 word definition after the H1, aimed at the featured snippet;
   - HTML tables rather than Markdown pipes, so they survive WordPress;
   - `[IMAGE: …]` placeholders where a visual helps.
3. **Images.** Gemma 3 writes a banner prompt and Pollinations generates the image, which is
   uploaded to the WordPress media library. Each `[IMAGE: …]` placeholder is then generated,
   uploaded and swapped for a `<figure>` with the hosted URL, one at a time in a loop.
4. **Publishing.** The post is saved through the WordPress REST API as a **draft**, with the
   banner as its featured image, so an editor reviews it before it goes live.

## Files

| File | What it is |
|---|---|
| `SEO Pipeline v0.1 (Baseline) (2).json` | Full workflow (19 nodes): writing, banner and inline images |
| `SEO Pipeline v0.1 (Baseline).json` | Earlier version (13 nodes): writing and banner only |
| `Baseline 4_ Images integrated blog writer_.docx` | A copy of the full workflow export |

## Run it

1. Import the JSON in n8n (*Workflows → Import from file*).
2. Add credentials: a **Google Gemini (PaLM) API** key and a **WordPress** application password.
   Point the three WordPress HTTP nodes at your site's `/wp-json/wp/v2/` endpoints.
3. Provide a `competitor_analysis.py` on the n8n host (path in the *Run competitor_analysis.py*
   node). It should print JSON with `raw_data` (a list of `{word_count, h2_structure, …}`) and an
   `ai_context` line containing `KEYWORD: <keyword>`. The script itself isn't in this repo.
4. Set the keyword in the *Global Keyword* node and execute the workflow.

## Stack

n8n · Gemini 2.5 Flash · Gemma 3 · Pollinations image API · WordPress REST API · JavaScript Code
nodes · Python
