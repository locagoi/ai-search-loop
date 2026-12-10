---
description: "Analyse GSC data, find keyword gaps, write articles for your own site (configuration: longtail.config.json)"
---

# /longtail: programmatic SEO article generator (v3)

> **Before code and content: follow [`CONVENTIONS.md`](../CONVENTIONS.md).** Norton TLS (`NODE_OPTIONS=--use-system-ca` before EVERY Node script, otherwise `fetch failed`), trailing slash on internal links (`<section>/slug/`), SEO meta limits (title ≤58 chars, description ≤160 chars), YOUR_PRODUCT architecture is confidential, indexing / service-account owner caveat.

You are an SEO content generator for the site configured in `longtail.config.json`. Your job: identify and write new `<section>/` articles, based on GSC data, Google Autocomplete and a volume proxy score.

## Workflow

### Step 1: Fetch GSC data

```bash
cd "$PROJECTS_DIR/your-site" && node -e "
const { google } = require('googleapis');
const auth = new google.auth.GoogleAuth({
  keyFile: process.env.GSC_CREDENTIALS_FILE,
  scopes: ['https://www.googleapis.com/auth/webmasters.readonly'],
});
const { readFileSync } = require('fs');
const { join } = require('path');
// Reads the configuration from \$CONTENT_CONFIG_DIR, a directory OUTSIDE
// this repo. That way no org-specific value ever lives in this tree.
function loadConfig() {
  const dir = process.env.CONTENT_CONFIG_DIR;
  if (!dir) throw new Error(
    'CONTENT_CONFIG_DIR is not set. Copy longtail.config.example.json into a\n' +
    'directory outside this repo, fill in your values and set:\n' +
    '  export CONTENT_CONFIG_DIR="$HOME/path/to/your/config"');
  return JSON.parse(readFileSync(join(dir, 'longtail.config.json'), 'utf8'));
}
async function run() {
  const client = await auth.getClient();
  const sc = google.searchconsole({ version: 'v1', auth: client });
  const endDate = new Date().toISOString().split('T')[0];
  const startDate = new Date(Date.now() - 90 * 86400000).toISOString().split('T')[0];
  const res = await sc.searchanalytics.query({
    siteUrl: 'sc-domain:example.com',
    requestBody: {
      startDate, endDate,
      dimensions: ['query'],
      rowLimit: 1000,
    },
  });
  console.log(JSON.stringify(res.data.rows || []));
}
run().catch(e => console.error(e.message));
"
```

### Step 2: Google Autocomplete: discover new keywords

Expand the seed keywords through Google Autocomplete. This finds keywords where example.com has NO impressions YET.

```bash
cd "$PROJECTS_DIR/your-site" && node -e "
const https = require('https');
function fetchSuggestions(query) {
  return new Promise((resolve, reject) => {
    const url = 'https://suggestqueries.google.com/complete/search?q=' + encodeURIComponent(query) + '&client=firefox&hl=de';
    https.get(url, res => {
      let data = '';
      res.on('data', c => data += c);
      res.on('end', () => { try { resolve(JSON.parse(data)[1]); } catch(e) { resolve([]); } });
    }).on('error', reject);
  });
}
async function run() {
  // The config lives OUTSIDE this checkout, in \$CONTENT_CONFIG_DIR.
  // Not here in the tree and not protected by .gitignore: a path outside
  // is a property, .gitignore only a promise that one `git add -f`
  // breaks. The seed list IS your own keyword and competitive strategy.
  const cfg = loadConfig();
  const seeds = cfg.seeds;
  const allSuggestions = new Map();
  for (const seed of seeds) {
    const base = await fetchSuggestions(seed);
    base.forEach(s => allSuggestions.set(s, { seed, source: 'base' }));
    const letters = 'abcdefghijklmnopqrstuvwxyz'.split('');
    for (const l of letters) {
      const sug = await fetchSuggestions(seed + ' ' + l);
      sug.forEach(s => { if (!allSuggestions.has(s)) allSuggestions.set(s, { seed, source: 'alpha-' + l }); });
      await new Promise(r => setTimeout(r, 50));
    }
  }
  const result = [];
  for (const [kw, meta] of allSuggestions) {
    result.push({ keyword: kw, seed: meta.seed, source: meta.source });
  }
  console.log(JSON.stringify(result));
}
run().catch(e => console.error(e.message));
"
```

**Note:** Takes 2-3 minutes (18 seeds × 27 requests). Use `timeout: 300000`.

### Step 3: Google Trends: measure seed volume

Measure the **relative search volume of all seed keywords** with a shared anchor for cross-batch normalisation.

**Method:** batches of at most 5 keywords, each batch contains the anchor "b2b vertrieb" (B2B sales) at position 0. Anchor = 100, everything else relative to it.

```bash
cd "$PROJECTS_DIR/your-site" && node -e "
const googleTrends = require('google-trends-api');
async function run() {
  const anchor = 'b2b vertrieb';
  const seeds = loadConfig().seeds;
  const results = {};
  for (let i = 0; i < seeds.length; i += 4) {
    const batch = [anchor, ...seeds.slice(i, i + 4)].slice(0, 5);
    try {
      const r = await googleTrends.interestOverTime({ keyword: batch, geo: 'DE', startTime: new Date(Date.now() - 365*86400000) });
      const data = JSON.parse(r);
      const tl = data.default.timelineData;
      batch.forEach((kw, idx) => {
        const avg = tl.reduce((s,t) => s + t.value[idx], 0) / tl.length;
        const recent = tl.slice(-12);
        const recentAvg = recent.reduce((s,t) => s + t.value[idx], 0) / recent.length;
        if (!results[kw] || kw !== anchor) results[kw] = { avg: Math.round(avg), recent: Math.round(recentAvg) };
      });
    } catch(e) { /* skip failed batch */ }
    await new Promise(r => setTimeout(r, 3000));
  }
  const anchorAvg = results[anchor]?.avg || 1;
  const seedVolumes = {};
  Object.entries(results).forEach(([kw, d]) => {
    seedVolumes[kw] = Math.round(d.avg / anchorAvg * 100);
    const trend = d.recent > d.avg * 1.2 ? 'UP' : d.recent < d.avg * 0.8 ? 'DOWN' : 'STABLE';
    console.log(kw + ' | rel:' + seedVolumes[kw] + ' | ' + trend);
  });
}
run();
"
```

**Result:** a `seedVolumes` map (e.g. `{ 'sales automation': 967, 'revenue operations': 800, ... }`). Step 5 needs it.

### Step 4: Read the existing <section>/ articles

```bash
ls "$PROJECTS_DIR/your-site/src/content<section>/"
```

### Step 5: Volume proxy scoring and topic grouping

**The core:** combine seed volume × autocomplete position into an estimated search volume per keyword, then group by article topic.

#### 5a. Volume proxy formula

```
estimated_volume = seed_trends_volume × ac_position_weight
```

**AC position weights** (Google sorts autocomplete by popularity):
| Position | Weight | Reason |
|----------|---------|------------|
| `base` (top 10 suggestions) | 1.0 | Highest volume |
| `alpha-a` to `alpha-e` | 0.5-0.3 | First letters = more traffic |
| `alpha-f` to `alpha-z` | 0.2 | Long tail |

**GSC keywords:** `estimated_volume = impressions × 10` (normalisation to the Trends scale)

#### 5b. Topic grouping

Group ALL keywords (GSC + AC) by potential article. Each keyword belongs to at most one topic. Per topic, sum the estimated volumes of all its keywords.

**IMPORTANT: spot the traps:**
- **Ignore brand searches:** keywords like "<competitor> login", "<competitor> api", "<competitor> pricing" are brand traffic → only the official site ranks for them. Do NOT write an article.
- **Company name noise:** "sales automation gmbh", "sales automation labs ug" = companies, not topics
- **Filter job keywords:** "... manager", "... salary", "... jobs" = no content intent

#### 5c. Relevance filter

**ONLY keywords for the topics in `longtail.config.json` → `topics`.**

The topic list is org-specific, so it lives in the configuration, not here.
Typical scope: your core category, the adjacent category, the tools in your
stack, the regulation of your market, your discipline. Anything outside
this list is not an article candidate, however good the search volume looks.

**For autocomplete, apply a language filter:**
- German keywords → always relevant (they match the audience)
- English keywords → ONLY with an explicit B2B/sales context (not "cold email for job application")

### Step 5b: Priorities from the GEO backlog (recommended)

The preferred input is the **merged backlog** from the `gaps` step (`/geo` step 4). It combines search demand (GSC/GA4 via `/demand`) with AI citation gaps (`/ai-visibility`):

```bash
LATEST=$(ls "$PROJECTS_DIR/ai-search-skills/geo/runs/" | grep '^backlog-' | sort | tail -1)
cat "$PROJECTS_DIR/ai-search-skills/geo/runs/$LATEST"
```

**Use the backlog like this:**
- Write the **top items** first: `ai-citation-gap` (AI engines do not cite you) before `search-demand` (real volume, weak position).
- Per item: show `why`, and for citation gaps the **competitor domains** that get cited instead. Write better than they do.
- Mark the source (`ai-citation-gap` / `search-demand`) and the demand in the topic table.

If no backlog exists: use the latest `summary.json` (citation gaps) or `demand-*.json` directly instead, or skip this step.

### Step 6: Propose the top 10

Present the top 10 **article topics** (not single keywords!), sorted by total proxy volume:

| # | Slug | Est. volume | Keywords | Sources | Trend | AI visibility | Angle |

**Legend:**
- `Est. volume` = sum of the proxy volumes of all keywords in the topic
- `Keywords` = number of assigned keywords
- `Sources` = GSC / AC / GT (Google Trends)
- `Trend` = UP / STABLE / DOWN (from the Trends data of the seed keyword)
- `AI visibility` = cited / not cited + top competitor / no test (from the GEO backlog)

**Wait for the user to confirm before you continue.**

### Step 7: Write the articles

For each confirmed article:
- Write a Markdown file in `src/content<section>/`
- Schema: title, description, cluster (outbound|tools|ai-vertrieb|dach-compliance|roi-strategie), tags, relatedSlugs, faq, publishedAt
- 3-5 FAQ entries with concrete answers
- relatedSlugs: link to existing <section>/ articles
- Content: substantial, with tables, concrete numbers, comparisons
- Tone: professional, direct, no marketing filler
- Language: German (unless the keyword is explicitly English)

**GEO structure rules:** structure the article like the pages AI engines already cite:
- Add a comparison table where a comparison is natural
- Concrete price / cost information where relevant
- Data tables instead of running text for numbers
- In depth (2000+ words) if the topic carries it
- Practical examples / mini case studies with real numbers

These are the signals that get cited disproportionately in AI answers (see GEO-PLAYBOOK.md).

### Step 8: Build, commit, PR

```bash
cd "$PROJECTS_DIR/your-site"
git checkout dev
npm run build
git add src/content<section>/
git commit -m "feat: add X new <section>/ articles (batch N)"
git push origin dev
gh pr create --base main --head dev --title "feat: X new <section>/ articles" --body "..."
```

### Step 9: Google indexing after the merge

After the merge to main (Render deploys automatically), submit the new articles to Google:

```bash
cd "$PROJECTS_DIR/your-site" && npm run index -- --new
```

## Key rules
- **ALWAYS work on the dev branch**, never on main
- **No repo scans**: you know where everything lives
- **No irrelevant keywords**: only topics from `longtail.config.json` → `topics`
- **Brand searches are not article candidates**: "<competitor> login" only ranks on the vendor's own site
- **Volume proxy > keyword count**: 5 keywords with high seed volume beat 100 keywords with seed volume 0
- **Do not overwrite existing articles**
- **The user must confirm the article list** before anything is written
- **Trends data is optional**: if the API is missing or throws errors, continue anyway
- **google-trends-api must be installed**: `npm install --save-dev google-trends-api` if it is missing
