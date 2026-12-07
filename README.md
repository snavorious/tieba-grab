# tieba-grab

ArchiveTeam-style warrior pipeline for [Baidu Tieba](https://tieba.baidu.com/)
(百度贴吧), one of the largest Chinese-language web forums. Companion
seeder: `tieba-items`.

## Scope

Every thread's full post history -- title, forum, author, every top-level
post across every page regardless of length, every post's "楼中楼"
(floor-within-floor) sub-replies, embedded images, thread-level video, and
each distinct post/comment author's avatar -- archived via the site's
real, anonymous, page-numbered **app-client API**, not the web frontend.
See "Why not the web UI" below for why that distinction matters and isn't
a shortcut.

## Why not the web UI

At some point in early-to-mid 2026, `tieba.baidu.com`'s own PC web
frontend replaced page-numbered pagination with infinite-scroll
("瀑布流") even for individual threads. Live Chinese-language user reports
(Stage1st forum, Zhihu, dated April-November 2026) describe the
old-version toggle being *actively removed*, not just deprecated, by that
point. Independently, as of this writing, the main `tieba.baidu.com` web
domain returns a hard WAF/CAPTCHA wall ("百度安全验证", HTTP 403) to every
plain request from this project's own development network, regardless of
path or User-Agent -- confirmed live, the same category of obstacle this
warrior's deviantart.com sibling documents for deviantart.com's own HTML.

Neither of those actually matters here, though: Tieba's official app-client
API (`https://tiebac.baidu.com/c/f/pb/page`) was **never** an
infinite-scroll interface. It has always been a clean, page-numbered
(`pn`) binary protobuf endpoint used by the real Android/iOS apps, and it
is still live, working, and anonymous (no login, no signing) as of this
writing -- confirmed by direct testing, not assumed. This project uses that
API directly, which makes the web frontend's pagination choice irrelevant:
a 1-reply thread and a million-reply thread are both just
`pn=1, 2, 3, ...` until an empty page.

`tieba.lua` includes its own from-scratch, pure-Lua protobuf wire-format
encoder/decoder (no library, vendored or otherwise) -- see
[`PROTOCOL.md`](PROTOCOL.md) for a complete, field-by-field specification
of every request/response message this project depends on, detailed
enough to reimplement from scratch without reading the Lua source.

## Content fragment types

A post's content is a list of typed fragments. See
[`PROTOCOL.md`](PROTOCOL.md) §1a for the complete, field-number-exact
schema (transcribed directly from aiotieba's own real `PbContent.proto`,
cross-validated against this project's independently live-decoded
fields) and §1a's fragment-type table for precisely what each type does
and doesn't trigger. Short version:

| type(s) | meaning | handling |
|---|---|---|
| 0/9/18/27/40 | text (plain / phone / topic / baike / meme variants) | recorded as text |
| 2/11 | emoji | recorded as a text label |
| 3/20 | image | `origin_src` (full resolution) preferred, falling back to `big_cdn_src`/`cdn_src`/`src`; fetched |
| 1 | link | the real target URL (field `link`, distinct from `text`) collected as an outlink |
| 4 | @mention | a directly-embedded avatar (`portrait`), when present, is fetched |
| 5 | video (per-fragment) | no playable URL read at this level; thread-level `video_info.video_url` IS fetched when present |
| 10 | voice message | only a `voice_md5` identifier is exposed by this API; **no verified download URL pattern was found**, so the md5 is recorded but the audio is not fetched -- see "Known gaps" |
| 35/36/37 | "Tieba+" card | the card's real target (`jump_url`, nested inside `tiebaplus_info`) collected as an outlink |
| 34/52 | deprecated poll/tiebaplus | skipped (empty in practice) |

A real, previously-present gap here (found during a 2026-12-07
completeness audit, fixed the same day): the `link` field was being
confused with the fragment's `text` field (wrong field number), and the
`tiebaplus_info` sub-message was never decoded at all, so a card's real
`jump_url` was never actually collected despite this table having always
claimed it was. See `SUBMISSION.md` §5 for the full account.

## Pre-2017 posts

Baidu officially announced on 2019-05-13 that posts from before
2017-01-01 were "temporarily" hidden site-wide during a "data system
upgrade." Years of user reports (2019-2020) describe at most a partial
restoration ("最远只恢复到2016年初期", "at most recovered back to early
2016") and no confirmed full fix. **This is not the same as "permanently
unreachable"**, though: live testing for this project found a real,
ordinary 2012-11-07 post (thread id `1970787152`) fully retrievable via
this exact API today. The honest, tested conclusion: some pre-2017 content
is reachable and some genuinely isn't (consistent with other old ids
returning "贴子可能已被删除"), with no reliable way to predict which from
the id alone -- so this project attempts every thread id it is given,
old or new, and records whatever the API actually says, rather than
skipping a range on an unverified assumption.

## Discovery: thread ids are one flat, global, sequential space

Confirmed live: three consecutive thread ids can belong to three
completely unrelated forums, and a very active forum's newest-thread id
matches the literal current date. `tieba-items` sweeps this id space
directly -- see that repo's README for the scale this implies (short
version: on the order of 1.8 billion real threads, estimated from a live
density sample -- not a corpus any single operator finishes quickly,
stated plainly rather than hidden).

## Corpus size: total bytes, not just thread count

A live sample of 15 real existing threads (actual WARC output size
measured, current code -- includes per-comment images and per-user
avatars) averaged ≈172 KB/thread (range: 7.3 KB – 1.1 MB). Times the
≈1.8 billion thread estimate above: **≈317 TB total** -- an
order-of-magnitude figure from a small sample, same as the count estimate
it's built on. See `SUBMISSION.md` §2a for the full methodology.

## What's archived per thread

Every top-level post and "楼中楼" (floor-within-floor) sub-reply, across
every page; every embedded image and external link in both posts and
comments; and each distinct post/comment author's avatar (`User.portrait`
appended to `https://himg.bdimg.com/sys/portrait/item/`), fetched once
per distinct user per thread and deduped against the API's own volatile
per-response `?t=<timestamp>` cache-busting suffix. A comment's own
top-level `author_id` field is never populated by the real API (always
`0`); the real id lives in the nested `author.id` field instead, which is
what this project reads.

The main pagination loop stops on the API's own authoritative
`page.total_page` field (with an empty-post-list backstop), not on any
content-comparison heuristic.

**A deleted or nonexistent thread id still produces real evidence in the
WARC.** The real API response confirming this (e.g. a decoded
`error_code` that renders as "贴子可能已被删除" / "post may have been
deleted") is archived, the same way this warrior family's other projects
keep a 404 rather than discard it -- fixed during this project's own
completeness audit after confirming live that an earlier version
silently produced a WARC with zero response records at all for a
genuinely deleted thread, with nothing catching this (a WARC's own
`warcinfo` record keeps the file non-zero bytes regardless, so integrity
checking never noticed). See `PROTOCOL.md` §5 and `SUBMISSION.md` §6a.

## The initial seed GET is not just a tid-carrier -- it sets a required cookie

Confirmed live during a completeness audit: the item's one seed URL
(`.../pb/page?cmd=302001&_tid=<tid>`, a plain GET) does more than hand the
thread id to `tieba.lua` via its own URL -- its response sets a `BAIDUID`
cookie that the real protobuf POST request **requires**. Without it, the
POST comes back with a "post may have been deleted"-shaped error --
confirmed live, indistinguishable from a genuinely deleted thread by its
error code alone, even for a thread just confirmed to exist and archive
correctly moments earlier with the cookie present. `tieba.lua` itself does
no cookie handling at all; this relies entirely on `wget-at`'s own default
(enabled) in-memory cookie jar carrying it forward for the lifetime of one
item's invocation. **Do not add `--no-cookies` to this pipeline** -- it
would silently turn every thread into a false "not found."

## Known gaps

* **Voice messages**: metadata (md5, duration) recorded; audio bytes not
  fetched (no verified download URL pattern -- see table above).
* **Forum-level metadata** (member count, category) beyond what's embedded
  in a thread's own response is out of scope for this project; Tieba's
  `get_square_forums`-equivalent forum-directory browse API requires a
  logged-in session (`BDUSS`), unlike everything else this project uses.
* **"楼中楼" (floor) pagination beyond page 1 was only partially live-
  tested**: confirmed live that requesting a second page for a post whose
  replies fit entirely on page 1 correctly returns an empty, no-error
  response (not a spurious failure) -- but no real post with enough
  sub-replies to need a genuine, non-empty second page was found during
  this audit, so that specific case (a post large enough to need real
  pagination here) has not been directly confirmed working, only
  reasoned to work by the same code path. Worth a specific live check
  against a very heavily-replied post before relying on this at scale.
* No account/login is used or needed anywhere in this pipeline.

## Before you run this: concurrency and IP visibility

ArchiveTeam project channels conventionally state a recommended
concurrency and flag anything an operator should know; this project has no
channel to have stated them in, so: **recommended concurrency: 2** per
warrior instance, pending real-world reports -- not a measured ceiling.
Running this exposes your public IP to `tiebac.baidu.com` and to
ArchiveTeam's tracker/rsync target when reporting progress and uploading --
ordinary server-side connection logging, not something this project adds.

## Setup instructions

### Docker (recommended)

```
docker build -t tieba-grab .
docker run -d --name tieba-grab tieba-grab YOURNICKHERE
```

### Without Docker

```
pip install -r requirements.txt
run-pipeline3 pipeline.py YOURNICKHERE
```

seesaw-kit's own pinned `tornado` dependency and Python 3.10+ hit a real
compatibility wall (`collections.MutableMapping` was removed in 3.10,
moved to `collections.abc`) -- `pipeline.py` patches this itself at the
top of the file before importing `seesaw`, so no separate workaround
install step is needed.

## Tests

```
pip install -r requirements.txt pytest
python3 -m pytest tests/
```

Fully offline (a from-scratch Lua 5.1 mock environment runs the real
`tieba.lua`, shared with this warrior family's other `wget-at` projects;
seesaw's own task classes are exercised directly for the Python side).
Run `tieba.lua`'s real protobuf request/response functions directly
against the live site, exactly as done for this audit, to exercise the
real network path end to end -- see `SUBMISSION.md` for how.

See `SUBMISSION.md` for the full reviewer brief: a corpus-size estimate,
why this project exists now, and end-to-end validation results.

## Other problems

This hasn't gone through ArchiveTeam's review process yet -- there is no
official channel for it. Open an issue here in the meantime.
