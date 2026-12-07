# Ranks Hawk

Ranks Hawk watches your competitors' search rankings, scores every keyword by how beatable it
actually is, and hands you a prioritized list to act on instead of a raw data dump you have to
triage yourself. It reads your own Search Console data alongside competitor rankings, new pages,
backlinks, and AI-answer citations. The `ranks-hawk` MCP server exposes 15 tools; all are
read-only and scoped to the signed-in user's own account — nothing is ever written back, and no
other user's data is reachable.

Use the workflows below when the user's request matches one. Each one chains specific tools in a
specific order — don't skip steps or call tools out of order, since later tools in a chain often
depend on fields returned by earlier ones.

## Weekly SEO check-in

**When to use**: user asks something like "what happened this week", "anything I should know
about my competitors", "give me my SEO digest", or opens a session with no specific ask.

**Tools, in order**:
1. `get_account_summary` — confirm domain/plan and when data last refreshed, so the digest is
   dated correctly.
2. `get_rank_change` — pull `competitorChanges`, `rankDrops`, and `ownChanges` since last cycle.
3. `find_new_page` — new competitor pages detected since the last daily check.
4. `find_ai_mention` — any new questions where AI assistants cite a competitor instead of the user.

**What to show the user**: a short digest, newest/most-actionable first:
- Competitor rank jumps/drops worth a content-meeting mention (skip noise — small moves).
- New competitor pages, especially 2+ on the same topic in one week (signals a bet on a keyword
  cluster — call this out explicitly).
- Any own-site rank changes from `ownChanges` (only if Search Console is connected).
- AI-mention gaps, if any are new this cycle.
If all four calls come back empty/quiet, say so plainly rather than padding the digest.

## Find next content target

**When to use**: "what should I write next", "give me a content brief", "what's my best keyword
opportunity" — the core "Monday morning, what does my writer work on" job.

**Tools, in order**:
1. `find_keyword_opportunity` — optionally scoped to one `competitor_domain` or
   `min_search_volume` if the user named one. Results already carry `clusterId`/`clusterLabel`
   (topic-pod grouping) and a `decisionCard` (create/improve/fix-title/consolidate/monitor).
2. Pick the best candidate: prefer results tagged both `gap` and `beatable`, highest volume,
   and — when several keywords share a `clusterId` — pitch the whole pod as one piece, not one
   keyword at a time.
3. `get_content_brief` — pass the chosen result's own fields straight through (`keyword`,
   `search_volume`, `keyword_difficulty`, `intent`, `page_format`, `top_result_signals`,
   `people_also_ask_questions`). This does no new lookup — it only synthesizes from what
   `find_keyword_opportunity` already returned, so never skip step 1 to call this directly.
4. If the brief comes back `null`, say the SERP data isn't backfilled yet (weekly cycle) — that's
   not a failure, just not ready — and offer the next-best candidate instead.

**What to show the user**: the recommended keyword/pod with its reasoning (why this one, not a
longer list), then the brief's outline, entities, and PAA questions ready to hand to a writer.

## Backlink outreach prep

**When to use**: "find me backlink opportunities", "who should I reach out to for links", "any
dead competitor pages worth targeting".

**Tools, in order**:
1. `find_backlink_opportunity` — omit `type` to get both: `broken` (dead competitor pages still
   worth reclaiming) and `link_gap` (sites linking to a competitor but not the user yet).
2. For the most promising `broken` results, call `find_page_backlinks` with that result's exact
   competitor page `url` and the matching `competitor_id` — this returns referring domains,
   anchor text, dofollow status, and a best-effort contact for outreach. Only do this for pages
   worth pursuing; it's a paid lookup on first call for a URL (cached 7 days after).
3. If `find_page_backlinks` returns the "not a tracked broken-backlink opportunity" error, it
   means the url/competitor_id pairing was wrong — re-check against the exact
   `competitorUrl`/`competitorId` from the opportunity result rather than guessing a domain.

**What to show the user**: a short outreach list — page to reference, who to contact (if found),
and why this link is winnable (dead page still linked, or a gap where multiple competitors are
already linked but the user isn't). Flag `link_gap` rows where several competitors are linked
from the same site — those sites are more likely to add a comparable link.

## Content decay audit

**When to use**: "what's losing traffic", "anything on my site I should refresh", "content
audit".

**Tools, in order**:
1. `find_content_decay` — own pages whose weekly clicks have genuinely fallen (sustained, not a
   noisy week). Needs Search Console connected and at least 3 weekly sync cycles of history;
   treat an empty result as "not enough data yet", not "nothing is decaying".
2. `find_own_opportunity` — low-hanging fruit on page 1-3 the user already ranks for, independent
   of decay. Run alongside decay so the audit covers both "losing ground" and "almost there".
3. For any decaying page with an obvious competitor angle, cross-check `find_keyword_opportunity`
   scoped to the page's topic to see if a competitor has since outranked it — that reframes a
   refresh as competitive, not just routine maintenance.

**What to show the user**: two short lists — pages actively decaying (with the `cycles` series so
the actual trajectory is visible, not just peak-vs-latest) and near-miss opportunities worth a
quick push. Prioritize decay pages that also show up as a competitor gap.

## Competitor deep dive

**When to use**: user names a specific competitor ("what is Semrush doing that I'm not",
"compare me to ahrefs.com") or asks how market-wide vs. one-off a keyword trend is.

**Tools, in order**:
1. `list_competitors` — confirm the exact tracked domain matching what the user named (don't
   guess a domain spelling).
2. `get_keyword_overlap` — see whether the keywords this competitor ranks for are an `ALL`/market
   -wide pattern or mostly unique to them (`1 OF N`) — frames whether a gap is worth chasing
   broadly or is this competitor's specific bet.
3. `find_content_opportunity` scoped to that `competitor_domain` — their Money Pages: which pages
   earn the most from the fewest articles. Prioritize results with high `buyerIntentShare`
   (BOFU/MOFU) over high-traffic TOFU pages that don't convert.
4. For their single best page, `scan_url` on it for the full keyword-level breakdown — this is a
   live, rate-limited call, so use it on the one page worth the detail, not every candidate.

**What to show the user**: a short profile — their overlap pattern, their best-performing content
strategy (which page, why it works, buyer-intent angle), and the one keyword/page worth a direct
response.
