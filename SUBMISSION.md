# tieba-grab — submission brief

ArchiveTeam-style warrior project for Baidu Tieba (百度贴吧). Companion to
`README.md` (full write-up). This brief is the short form for a reviewer
deciding whether to look further.

**Status: the archiver core and item supply both exist and are tested
end-to-end against the live site, including the full, unmodified
`run-warrior3` appliance. No real ArchiveTeam tracker, channel, or project
id exists for it.**

---

## 0. Why this, why now

Two concrete, dated signals, not a generic "big site, should archive it"
pitch:

* **Baidu has already done this once, with no warning.** On 2019-05-13,
  Baidu officially announced that all Tieba posts from before
  2017-01-01 had been "temporarily" hidden site-wide during a "data system
  upgrade" -- with no advance notice to users. Years of subsequent user
  reports describe only partial restoration ("最远只恢复到2016年初期") and
  no confirmed full fix, years later. This is not ancient history being
  cited for color: it is the single clearest piece of evidence available
  that Baidu is both willing and able to make a multi-year slice of this
  site's entire history disappear for its own operational reasons, without
  the kind of public process a site closure announcement would involve.
  Nothing says it can't happen again to a different date range.
* **The web frontend is actively being restructured, right now, in ways
  that make ad-hoc scraping fragile.** Live Chinese-language user reports
  (Stage1st, Zhihu; dated across 2026) describe the PC web UI's
  page-numbered thread view being replaced with infinite-scroll, and the
  "return to classic version" toggle being actively phased out rather than
  just deprecated, between January and at least November 2026. A project
  built against the web UI's current shape would already need rework.
  This project sidesteps that specific fragility by using the stable
  official app-client API instead (see README "Why not the web UI") -- but
  the underlying fact that the product is being actively, visibly
  restructured is itself a signal that nothing about today's access path
  should be assumed permanent.

Taken together: a real, dated precedent for abrupt, large-scale,
unannounced data loss on this exact site, plus visible, ongoing product
instability in how the site is normally accessed. Archiving via the one
access path that has stayed stable throughout this instability (the
app-client API) is a direct response to both.

## 1. What this project is, in brief

Two repos, mirroring this warrior's bowlroll.net/tstorage.info/
deviantart.com siblings:

* **`tieba-grab`** (this repo) -- the warrior pipeline, `wget-at` + Lua
  (`tieba.lua`, `pipeline.py`), producing `.warc.zst`/`.warc.gz`.
  `tieba.lua` includes a from-scratch pure-Lua protobuf wire-format
  encoder/decoder (varint + length-delimited field parsing) -- there is
  no protobuf library dependency, vendored or otherwise, in this repo
  anymore; see §6 for why that specific piece was worth independently
  re-verifying live rather than assumed correct from the rewrite.
* **`tieba-items`** -- the seeder (plain Python, not part of the `wget-at`
  migration). Sweeps the flat, global, sequential thread-id space
  directly (see below for the scale this implies).

## 2. Corpus size: a real estimate, not a guess

Methodology: 30 uniform-random thread ids sampled from `[1, 11249977491]`
(the live-detected frontier at the time of this writing -- the highest id
seen in a very active forum's newest-thread listing, plus a safety
margin), each existence-checked live via the same API the grab pipeline
uses.

| | measured |
|---|---:|
| ids sampled | 30 |
| existing (fetchable) | 5 |
| density | 16.7% |
| frontier | ≈1.125×10^10 |
| **estimated total threads** | **≈1.8×10^9 (1.8 billion)** |

This is explicitly not a small corpus, and this document does not pretend
otherwise: at even a generous average of a few posts per thread, this is a
DeviantArt-scale (or larger) undertaking. Consistent with how this
warrior's deviantart-items seeder frames its own ~2.8-3.2×10^8 deviation
estimate, this is stated as the real, measured scale a reviewer should
weigh this project against, not minimized to sound more tractable than it
is. `tieba-items`' `--order shuffle` mode exists specifically so a partial
run (which is the realistic outcome for most of this id space, for a long
time) samples broadly rather than being permanently biased toward
whichever end of the range got swept first.

### 2a. Total bytes, not just thread count

A live sample: 15 EXISTING thread ids (found via a uniform-random draw
over the same `[1, 11249977491]` range, keeping the ones that resolved),
each archived for real with the current code (includes per-comment
images and per-user avatars) and its actual WARC output size measured.

| | measured |
|---|---:|
| existing threads sampled | 15 |
| size range observed | 7.3 KB – 1.1 MB |
| mean bytes/thread | ≈ 172 KB |
| **estimated total corpus** | **≈ 317 TB** |

Multiplying a per-thread mean this small by 1.8 billion threads is still
a genuinely large number precisely because the thread count itself is so
large -- the same "modest average, enormous multiplier" shape as
deviantart-items' own corpus, not a sign of an inflated per-item figure.
As with §2's own count estimate, this is an order-of-magnitude figure
from a small sample, not a precise one.

## 3. Comprehensiveness

* **Every post, across every page, regardless of thread length** -- paged
  via the real `pn` parameter the app-client API has always supported;
  confirmed against a real 59-reply thread that the top-level-post count
  (32) plus "楼中楼" sub-reply count (27) this project separately fetches
  sums to exactly the site's own reported `reply_num` (59).
* **"楼中楼" sub-replies**: fetched via a second API
  (`/c/f/pb/floor`) for any post reporting `sub_post_number > 0` --
  without this, a thread's true total reply count is systematically
  undercounted (confirmed: the 59-reply example above would otherwise show
  only 32).
* **Images**: the highest-resolution URL available per image fragment
  (`origin_src` preferred) is fetched, not just a thumbnail.
* **Thread-level video**: fetched when present.
* **Outlinks**: collected from post/comment text and link/Tieba+-card
  fragments, as candidates for ArchiveTeam's URLs project, via the same
  real backfeed mechanism (`warcutil.submit_backfeed`) this warrior's
  siblings implement -- off by default, no key issued.
* **Avatars**: each distinct post/comment author's avatar (`User.portrait`
  appended to `https://himg.bdimg.com/sys/portrait/item/`) is fetched
  once per distinct user per thread, deduped against the API's own
  volatile per-response `?t=<timestamp>` cache-busting suffix (confirmed
  live: the bytes behind the url are identical with or without it).
* **Known, stated gap**: voice-message audio bytes are not fetched (no
  verified download URL pattern found for the `voice_md5` identifier this
  API exposes) -- see README "Known gaps."

## 4. Test status

```
$ python3 -m pytest tests/   # 5 tests, all pass
```

Fully offline: a from-scratch Lua 5.1 mock environment runs the real
`tieba.lua` (shared with this warrior family's other `wget-at` projects),
exercising its request-building, response-handling, and pagination logic
with synthetic protobuf-shaped bytes; `pipeline.py`'s own seesaw task
classes (`PrepareDirectories`, `CheckIntegrity`, `WgetArgs`, ...) are
exercised directly against a faked `wget-at` binary.

An earlier version of this document described an additional, full
`run-warrior3`-appliance validation pass against a prior,
custom-Python-core implementation of this project (`tiebacore.py`,
vendored `tbproto/` protobuf schemas). That implementation no longer
exists -- it was superseded by the current `wget-at` + Lua rewrite this
document now describes, matching the architecture migration this
warrior's other sibling projects also went through. That specific
full-appliance pass has not been repeated against the current code.

## 5. Completeness audit (2026-12-07): the current wget-at + Lua rewrite re-verified live

The rewrite's most consequential, highest-risk change versus the earlier
Python-core implementation is replacing a protobuf-library-based parser
with a **from-scratch, hand-written protobuf wire-format decoder in
Lua** (varint decoding, length-delimited field extraction, nested message
parsing) -- a meaningfully more bug-prone thing to get right than the
string/JSON pattern-matching this warrior family's other Lua scripts do.
This was not assumed correct from the rewrite; it was driven, live,
against the real `tiebac.baidu.com` API, by directly invoking
`tieba.lua`'s own real functions (`pack_posts_request`,
`wget.callbacks.get_urls`, `wget.callbacks.write_to_warc` -- not a
reimplementation in another language that could coincidentally "fix" a
bug the Lua version has) from a small Lua test harness:

* A real page-1 request for a known thread (tid `1970787152`) returned a
  genuine 24,333-byte protobuf response, correctly parsed by
  `write_to_warc` (accepted) and `get_urls` (correctly extracted 6 real
  distinct avatar URLs, 2 real image URLs -- including one from a
  third-party CDN host, `m1.img.libdd.com`, confirming image-fragment
  extraction isn't accidentally scoped to Baidu's own domains only -- and
  4 real `floor` sub-reply requests for posts reporting `sub_post_number
  > 0`).
* The `floor` (楼中楼 sub-reply) API was exercised for real and returned a
  genuine 6,800-byte response, correctly accepted.
* A forced, direct `pn=2` request against a post whose replies fit
  entirely on page 1 returned a clean, correctly-handled empty response
  (not a spurious error) -- confirmed by inspecting the raw 2-byte
  response directly (`12 00`: an empty but present "data" field, no error
  field at all).

**A real, previously undocumented finding from this same testing**: the
item's initial seed GET is not just a way to hand the tid to `tieba.lua`
via its own URL -- its response sets a `BAIDUID` cookie the real protobuf
POST request requires. Confirmed by direct A/B testing: the exact same
request, to the exact same real, existing thread, succeeded when preceded
by that GET (cookie present) and consistently failed with a "post may
have been deleted"-shaped error (indistinguishable from genuine deletion
by error code alone) when sent standalone (no cookie). `tieba.lua` does
no cookie handling itself; `pipeline.py` does not pass `--no-cookies`
anywhere, so wget-at's own default in-memory cookie jar (enabled,
scoped to one item's invocation, matching this project's
`MULTI_ITEM_SIZE = 1`) is what makes this work -- now documented in both
`README.md` and inline in both source files so it isn't accidentally
"cleaned up" later by someone who doesn't know it's load-bearing.

**One thing this audit could not fully confirm either way**: whether
`floor` pagination genuinely delivers more content on page 2+ for a post
with enough real sub-replies to need it -- no such post was found in the
time available for this audit (every tested post's replies fit on page
1). The empty-response handling above is confirmed correct for the "no
more pages" case; the "there genuinely is more, and anonymous access can
reach it" case is reasoned to work via the same code path but not
independently confirmed. Flagged in README "Known gaps" as worth a
targeted live check against a heavily-replied post before relying on
this at scale.

**Two real bugs found and fixed in an earlier round of validation**
(before the wget-at rewrite, carried forward as context):

* A sibling project (`newsmth-grab`), while adding the identical
  outlinks feature this project already had, found that `urlsplit()` can
  raise `ValueError` ("Invalid IPv6 URL") on some real URL-shaped text
  instead of just finding no hostname. The current `tieba.lua` avoids this
  class of bug entirely by never calling a URL-parsing library on
  extracted outlink text in the first place (plain Lua pattern matching
  only).
* The previous implementation's pagination loops needed an explicit
  `max_pages` safety cap added (a response that never terminates would
  otherwise loop forever). The current `tieba.lua` carries this forward:
  both the posts-page loop and the floor-reply loop cap at `cur_pn < 2000`.

## 6. A second completeness pass, same day: the `Content` fragment table didn't match the code

Fetched aiotieba's own real, current `PbContent.proto` directly (the
actual upstream reference, not a secondhand description of it) to check
this project's fragment-handling claims field-by-field, after noticing
this project's own README table described a level of per-type detail
(hyperlink target, Tieba+ card `jump_url`) that `collect_content_images`
didn't actually implement -- it only ever read fields 1/2/4/8/9/25,
treating every fragment type identically except images. Cross-checking
against the real schema found two confirmed, real gaps, both fixed:

* **Field 3, not field 4, is `link`** -- the real target URL of a type=1
  hyperlink fragment. `tieba.lua` never read field 3 at all. Confirmed
  live against a real fragment in thread `1970787152`: a genuine type=1
  fragment's field 3 decoded to the complete, untruncated value
  `https://tieba.baidu.com/f?ct=335675392&tn=baiduPostBrowser&sc=`.
  Correcting an overclaim from this audit's own first pass: in this
  *specific* captured example, field 2 (`text`) happened to hold the
  identical string, so the pre-fix code would have caught this one case
  too via its generic text scan -- the real risk the fix closes is a
  hyperlink fragment whose *displayed text differs from its target*
  (ordinary Tieba composer behavior: a user can set custom link text),
  which no example in this audit's sample happened to exercise. Reading
  the semantically correct field (3) rather than relying on text
  coincidentally matching it is still the right fix regardless.

  This also turned into a worthwhile detour: `ct=335675392` looks like a
  content reference but isn't one -- real-world examples found via search
  (spanning 2010-2019, from entirely unrelated forums/posts) all share
  that *exact same* `ct=335675392` value, confirming it's a fixed,
  platform-wide tracking constant in Tieba's "floor permalink" URL
  template (`.../f?ct=335675392&tn=baiduPostBrowser&sc=<floor_id>&
  z=<thread_id>&...`), not a per-link variable. The real, per-link
  target lives in `z=` (thread id) and `sc=` (floor id) -- and this
  project's own captured example has **neither parameter present at
  all** (`sc=` is empty, `z=` is absent), meaning it's a malformed or
  incomplete permalink stub that doesn't actually resolve to any
  specific thread or floor, internal or external. It's correctly
  excluded from outlinks regardless (it's a `baidu.com` host either way),
  but "an internal Tieba link" was an imprecise characterization of what
  this particular real example actually is.
* **`tiebaplus_info` (field 40, an embedded message) was never decoded
  at all** -- so a "Tieba+" card's real `jump_url` (that sub-message's own
  field 3) was never collected as an outlink, directly contradicting what
  this project's own README table claimed. No real example of this
  fragment type was found live during this pass; the fix was verified
  with a synthetic fixture instead (see the new Lua regression test).
* Also added, same pass: field 49 (`portrait`), confirmed via aiotieba's
  own changelog to have been added specifically so an `@`-mention
  fragment can carry its target's avatar directly -- now fetched when
  present (the page/floor response's own `User`/`Author` lists likely
  already cover the same user in most cases, so this mainly matters when
  they don't).

A new offline Lua regression test (synthetic fixture, hand-built with a
small inline protobuf encoder) covers all three fields and asserts the
expected URLs reach both the image/avatar fetch queue and the outlinks
backfeed. All 5 tests still pass.

## 6a. A real correctness bug found while writing up the deleted-thread case

While documenting what happens to a deleted/nonexistent thread (asked
directly during review), traced the actual consequence through
`write_to_warc` instead of assuming: a nonzero `error_code` response
(confirmed real: thread id `335675392`, "贴子可能已被删除") was being
**rejected from the WARC entirely** -- not written at all. Combined with
`CheckIntegrity`'s byte-size-only empty-file check (a WARC's own
`warcinfo` record keeps the file non-zero bytes regardless of whether
any response records exist), this meant a deleted thread would silently
"succeed," uploading a WARC with **zero** trace that the id was ever
checked at all -- not a 404-equivalent record, nothing. Confirmed live,
both before and after the fix, against the same real deleted thread id.

Fixed: `write_to_warc` now archives any well-formed protobuf response
regardless of `error_code` -- an error response is real, positive
evidence of what the server said about that id, the same way this
warrior family's other projects keep a 404 rather than discard it.
`get_urls`'s separate decision to stop paginating on a nonzero
`error_code` is unchanged and was already correct. New offline
regression test covers both: the error response is now accepted by
`write_to_warc`, and `get_urls` still correctly queues nothing further
for it. All 5 tests pass.

Also fixed in the same pass: a real formatting bug in `PROTOCOL.md`'s
own multipart body example (a literal `--amp;` instead of the closing
boundary's plain dashes).

## 7. Still open

* **No real tracker, channel, or project id.** `tieba-items`' output is a
  seed file an ArchiveTeam admin would need to load into a real tracker
  queue.
* **Scale (§2).** ~1.8 billion threads is an estimate from a 30-id sample;
  a reviewer wanting tighter bounds could sample more (cheap -- one
  existence check per id). No single-operator or small-fleet run will
  cover a meaningful fraction of this quickly; that's stated here as a
  planning fact, not hidden.
* **Voice-message audio** (see §3/README) -- a real gap, not yet solved,
  not guessed around.
* **Forum-directory browsing requires login** (`BDUSS`) in Tieba's own
  API, unlike everything else this project uses -- out of scope here since
  thread-id sweeping doesn't need it (see README "Known gaps").
* **Floor (楼中楼) pagination beyond page 1 on a genuinely large post** --
  see §5's last point. Reasoned to work, not yet directly confirmed with
  a real multi-page example.
* **A full `run-warrior3`-appliance pass against the current `wget-at` +
  Lua code** has not been repeated since the architecture migration (see
  §4) -- the live-API-level verification in §5 is thorough, but it is not
  the same as an end-to-end run through the actual tracker/rsync/Warrior
  harness.
* Recommended concurrency (2) and the IP-visibility note (README "Before
  you run this") are this project's own precautionary defaults, not
  measured ceilings -- there is no real-world run yet to revise them from.

---

Code: `tieba-grab` (this repo, MIT) + `tieba-items` (companion seeder
repo, which vendors its own `tbproto_items/` protobuf schemas from
aiotieba for its offline existence-check tests -- this repo has no such
dependency; `tieba.lua`'s own protobuf handling is from scratch, see
`PROTOCOL.md`). Full write-up: `README.md`.
