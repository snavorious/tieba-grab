# tieba-grab protocol specification

A complete reference for the `tiebac.baidu.com` app-client protobuf API
this project uses, detailed enough to reimplement from scratch -- in any
language, using any standard protobuf library/codegen toolchain -- without
reading `tieba.lua`'s source. (`tieba.lua` itself hand-rolls the wire
format instead of using a library, purely because no protobuf library was
available for its Lua environment; that's an implementation detail of
*this* project's Lua script, not part of the protocol, and is not
reproduced here.)

The envelope/page/floor message names and fields below are this project's
own descriptive reconstruction (field numbers confirmed by decoding real
live responses). The `Content` message (§1a) is different: it's
transcribed directly from
[aiotieba](https://github.com/lumina37/aiotieba)'s own real, authoritative
`PbContent.proto` -- the actively-maintained reference client for this
protocol -- not reconstructed from scratch. Its field numbers were
independently cross-validated: this project's own live-decoded `type`,
`text`, `cdn_src`, `big_cdn_src`, and `origin_src` fields (1, 2, 8, 9, 25)
match aiotieba's schema exactly. A `.proto` compiled from this file and
fed real response bytes from the live API will decode correctly.

## 1. Schema

```protobuf
syntax = "proto3";

message CommonReq {
  int32 client_type = 1;       // always literally 2
  string client_version = 2;   // a fake app version string, e.g. "12.64.1.1"
}

// = aiotieba's real PbContent.proto, verbatim field numbers (see §1
// header). Shared structure: used identically for a top-level post's
// content and for a floor sub-reply's content. Only the fields this
// project actually reads from are annotated below; every other field
// still exists in a real response, just isn't acted on (the raw bytes
// are preserved regardless, since the whole response is archived as-is
// -- these annotations describe what additionally triggers a fetch or
// an outlink, not what's preserved).
message Content {
  uint32 type = 1;            // fragment type -- see "Fragment types" below
  string text = 2;             // scanned for outlink URLs, every fragment type
  string link = 3;              // the REAL target of a type=1 hyperlink fragment -- scanned for outlinks
  string src = 4;                // a generic/plain image URL; scanned for outlinks AND the lowest-priority image fallback (type 3/20)
  string bsize = 5;               // image/video dimensions as a string, e.g. "560,1244" -- not read
  string cdn_src = 8;              // medium-quality image URL (2nd fallback, type 3/20)
  string big_cdn_src = 9;           // higher-quality image URL (1st fallback, type 3/20)
  string c = 11;                     // emoji identifier (type 2) -- not read
  string voice_md5 = 12;               // voice message identifier (type 10) -- recorded raw only; no known download URL (see "known gaps")
  uint32 during_time = 13;              // voice/video duration in seconds -- not read
  int64 uid = 15;                        // @-mention target user id (type 4) -- not read
  uint32 width = 18;                      // not read
  uint32 height = 19;                      // not read
  string origin_src = 25;                   // full original resolution (type 3/20) -- always preferred when present
  uint32 origin_size = 27;                   // not read
  int32 count = 28;                           // not read
  string portrait = 49;                        // an @-mention fragment's (type 4) own embedded avatar -- fetched directly, independent of the page/floor response's own User/Author lists

  message TiebaPlusInfo {
    string title = 1;        // not read (raw bytes preserved regardless)
    string desc = 2;          // not read
    string jump_url = 3;       // the card's real target link -- scanned for outlinks
    string app_icon = 6;       // not read
    int32 target_type = 12;    // not read
    int32 h5_jump_type = 13;   // not read
    string h5_jump_number = 14; // not read
    string h5_jump_param = 15;  // not read
    int32 jump_type = 16;      // not read
    string button_desc = 23;   // not read
  }
  TiebaPlusInfo tiebaplus_info = 40;   // a "Tieba+" card (type 35/36/37)

  message Item {
    string item_name = 2;
  }
  Item item = 41;   // exists in the real schema; not used by this project
}

message Error {
  int32 error_code = 1;         // 0 = success; see "The required session cookie" below
}

// ---- Posts (page) API ----
// POST https://tiebac.baidu.com/c/f/pb/page?cmd=302001

message PageReqIdl {
  message DataReq {
    int64 tid = 4;
    int32 rn = 13;               // requested page size -- this project always sends 30
    int32 pn = 18;                // page number, 1-based
    CommonReq common = 25;
  }
  DataReq data = 1;
}

message PageResIdl {
  message DataRes {
    message Page {
      int32 current_page = 3;
      int32 total_page = 5;
    }
    message Thread {
      int64 tid = 1;
      message VideoInfo {
        string video_url = 2;
      }
      VideoInfo video_info = 79;   // only meaningful when current_page == 1
    }
    message User {
      string portrait = 5;
    }
    message Post {
      int64 pid = 1;
      repeated Content content = 5;
      int32 sub_post_number = 13;  // if > 0, fetch this pid via the floor API
    }
    Page page = 3;
    repeated Post post_list = 6;
    Thread thread = 8;
    repeated User user_list = 13;
  }
  Error error = 1;
  DataRes data = 2;               // only meaningful when error.error_code == 0
}

// ---- Floor (sub-reply / "楼中楼") API ----
// POST https://tiebac.baidu.com/c/f/pb/floor?cmd=302002

message FloorReqIdl {
  message DataReq {
    int64 tid = 1;
    int64 pid = 2;                // the top-level post whose sub-replies are wanted
    int32 pn = 4;                  // floor page number
    CommonReq common = 9;
    // Note: no rn/page-size field exists here -- the server unilaterally
    // decides the sub-reply batch size per page.
  }
  DataReq data = 1;
}

message FloorResIdl {
  message DataRes {
    message Page {
      int32 current_page = 3;
    }
    message Post {
      int64 pid = 1;               // the PARENT post, echoed back
    }
    message Thread {
      int64 tid = 1;
    }
    message Author {
      string portrait = 5;
    }
    message SubPost {
      repeated Content content = 2;
      Author author = 7;
      // A subpost's own direct author-id-equivalent field is never
      // populated by the real API (always decodes as 0) -- this nested
      // Author message is the only reliable source of who wrote it.
    }
    Page page = 1;
    Post post = 3;
    repeated SubPost subpost_list = 4;
    Thread thread = 5;
  }
  Error error = 1;
  DataRes data = 2;
}
```

### Fragment types (`Content.type`)

Every fragment's raw bytes are archived regardless of type (the whole
response is written to the WARC verbatim) -- "handling" below means
*additionally*: what triggers another fetch, and what gets scanned for
outlink URLs.

| type(s) | meaning | handling |
|---|---|---|
| 0/9/18/27/40 | text variants (plain/phone/topic/baike/meme) | `text` (field 2) scanned for outlinks |
| 2/11 | emoji | `text`/`c` present but not specially read beyond the generic `text` outlink scan |
| 3/20 | image | fetched via `origin_src → big_cdn_src → cdn_src → src`, first present wins |
| 1 | link | the real target is `link` (field **3**, not `text`) -- scanned for outlinks |
| 4 | @mention | `uid` (the mentioned user) not read; a directly-embedded `portrait` (field 49), when present, is fetched as an avatar |
| 5 | video (per-fragment) | no playable URL read at this level even though the real schema has `src`/`link` fields here too (not independently confirmed populated in practice -- see §6); use the thread-level `VideoInfo` instead |
| 10 | voice message | only `voice_md5` exists; no verified download URL pattern -- **known gap, audio bytes not fetched** |
| 35/36/37 | "Tieba+" card | the real target is `tiebaplus_info.jump_url` (field 40 → field 3) -- scanned for outlinks |
| 34/52 | deprecated poll/tiebaplus | empty in practice, skipped |

Every `Content` fragment's `text` (2), `link` (3), and `src` (4) are
scanned for outlink URLs **regardless of type** -- not just the types
where that's the "real" field. This is a blunt-but-safe default (worst
case, scanning an irrelevant field for a type that doesn't use it finds
nothing) rather than a strict per-type dispatch.

## 1b. Request flow, step by step, every URL spelled out in full

No abbreviations below -- every URL is exactly what's sent, byte for
byte, confirmed against the real constants in `tieba.lua`
(`PAGE_URL = "https://tiebac.baidu.com/c/f/pb/page?cmd=302001"`,
`FLOOR_URL = "https://tiebac.baidu.com/c/f/pb/floor?cmd=302002"`) and
`pipeline.py` (`build_seed_specs`).

**Step 0 -- the seed request (one per item, always first):**

```
GET https://tiebac.baidu.com/c/f/pb/page?cmd=302001&_tid=<tid>
```

No request body. No special headers. This is the item's *only* seed URL
(`pipeline.py`'s `build_seed_specs` emits exactly this one URL per
`thread:<tid>` item; everything after this is discovered dynamically).
Its response body is never decoded as protobuf and is irrelevant --
`tieba.lua`'s `get_urls` callback recognizes this request purely by its
shape (`string.sub(url, 1, #PAGE_URL) == PAGE_URL` **and** the URL
contains a `&_tid=<digits>` substring) and, on seeing both, immediately
queues Step 1 below without inspecting the response at all. The only
thing that matters about this response is a side effect: it sets
`Set-Cookie: BAIDUID=...`, which `write_to_warc` will reject from the
WARC anyway (it tries to decode the body as a protobuf envelope with a
present, error-free `data` field, which a bare GET's response won't
satisfy) -- the cookie, not the content, is the entire point of Step 0.

**Step 1 -- page 1 of posts (queued by Step 0's response):**

```
POST https://tiebac.baidu.com/c/f/pb/page?cmd=302001
```

Note: **no `_tid=` query parameter this time** -- `cmd=302001` is the
only query string from here on; the thread id instead lives inside the
request body (`DataReq.tid`, field 4). Headers:

```
Content-Type: multipart/form-data; boundary=-*endfield-
x_bd_data_type: protobuf
Cookie: BAIDUID=<value from Step 0's Set-Cookie>
```

(That `Cookie` header is not set explicitly anywhere in `tieba.lua` --
it's `wget-at`'s own cookie jar automatically reattaching a
previously-received cookie whose domain matches this request's host.)
Body (`multipart/form-data`, one part):

```
---*endfield-
Content-Disposition: form-data; name="data"; filename="file"
Content-Type: application/octet-stream

<serialized PageReqIdl{ data: DataReq{
  tid: <tid>, rn: 30, pn: 1,
  common: CommonReq{ client_type: 2, client_version: "12.64.1.1" }
}}>
---*endfield---
```

**What you actually get back**, confirmed live (real thread `tid =
11263520189`, rn=30 so it spans 2 pages -- not a hypothetical): a
`PageResIdl` (§1) decoding to, among its other fields,

```
error.error_code = 0
data.page.current_page = 1
data.page.total_page   = 2
data.thread.tid         = 11263520189
data.post_list           = [ 30 Post messages ]
data.post_list[0].pid       = <some pid>
data.post_list[0].content   = [ Content{ type=0,
                                 text="<the post's actual Chinese text>" }, ... ]
data.user_list            = [ 4 User messages, each just a portrait id ]
```

In plain terms: up to 30 posts (the real top-level replies on this thread
page, each with its own text/image/etc. content fragments per §1's
`Content` schema), this page's position (`current_page`) and the thread's
total page count (`total_page`) so the caller knows whether to keep going,
the thread's own id echoed back, and a short flat list of the posters'
avatar ids (`user_list`) that's correlated to individual posts separately
(not positionally -- a `Post` doesn't carry an inline author id at all in
this response; see `tieba.lua` for how author attribution is actually
resolved). This is a real, successful, non-final page -- `current_page
(1) < total_page (2)` is exactly the condition that triggers Step 2 below.

**Step 2 -- page `pn+1` of posts (queued by the previous page's response,
if it had any posts and said there's more):**

Identical URL, headers, and body shape to Step 1, except `pn` in the
request body increments each time:

```
POST https://tiebac.baidu.com/c/f/pb/page?cmd=302001
(body: PageReqIdl{ data: DataReq{ tid: <tid>, rn: 30, pn: <previous+1>, common: ... }})
```

Triggered exactly when, on the previous response:
`DataRes.thread.tid > 0 AND len(DataRes.post_list) > 0 AND
(DataRes.page.total_page == 0 OR DataRes.page.current_page <
DataRes.page.total_page) AND DataRes.page.current_page < 2000`. Repeats
until that condition is false.

**What you actually get back**, confirmed live (same real thread, `pn=2`
this time): the same `PageResIdl` shape as Step 1, with the position
advanced and a shorter final page --

```
error.error_code = 0
data.page.current_page = 2
data.page.total_page   = 2
data.thread.tid         = 11263520189            -- identical to page 1
data.post_list           = [ 21 Post messages ]  -- 30 (page 1) + 21 (page 2) = 51 top-level posts total
data.post_list[0].pid       = 154220806062
data.post_list[0].content   = [ Content{ type=0,
                                 text="这不给路霸一个小呆呆皮肤说不过去吧" } ]
```

`current_page (2) == total_page (2)` here, so this is the response that
makes the Step 2 trigger condition false and ends pagination for this
thread -- confirmed by literally fetching one page past a real thread's
end (§4) and seeing this exact condition, not inferred from the schema
alone.

**Step 3 -- floor (sub-reply) page 1 for one post (queued inline while
processing *any* posts-page response, once per post that has sub-replies):**

```
POST https://tiebac.baidu.com/c/f/pb/floor?cmd=302002
(body: FloorReqIdl{ data: DataReq{ tid: <tid>, pid: <that post's pid>, pn: 1, common: ... }})
```

Same headers and multipart wrapping as Step 1/2. Triggered once per
`Post` in `DataRes.post_list` whose own `sub_post_number > 0` (and only
when `tid > 0 AND pid > 0`) -- so a single posts-page response can queue
*several* of these at once, one per reply-bearing post on that page.

**What you actually get back**, confirmed live (real thread `tid =
8991940240`, post `pid = 150170309057`, which has `sub_post_number = 6`):
a `FloorResIdl` (§1) decoding to

```
error.error_code = 0
data.page.current_page = 1
data.post.pid            = 150170309057   -- the PARENT post, echoed back
data.thread.tid            = 8991940240
data.subpost_list            = [ 6 SubPost messages ]
data.subpost_list[0].author     = Author{ portrait="tb.1.57c29875...6MceA?t=..." }
data.subpost_list[0].content     = [ Content{ type=0,
                                     text="有门可以进去吧？楼梯好像在地下，铁丝网下面。" } ]
```

In plain terms: the sub-replies ("楼中楼") attached to that one parent
post, each carrying its own author (the `SubPost.author` field -- not a
separate lookup against `user_list`, since a `FloorResIdl` has no
`user_list` at all, unlike `PageResIdl`) and its own `Content` fragments,
plus the parent post's id and the thread id both echoed back for
correlation. All 6 sub-replies came back on this single page (hence
nothing in this response signals "more pages" beyond the general empty-page
termination rule in §4 -- there is no `total_page` field on a `Floor`
response's `Page` message at all, unlike `PageResIdl`'s).

**Step 4 -- floor page `pn+1` (queued by the previous floor response, if
it had any sub-replies):**

```
POST https://tiebac.baidu.com/c/f/pb/floor?cmd=302002
(body: FloorReqIdl{ data: DataReq{ tid: <tid>, pid: <same pid as step 3>, pn: <previous+1>, common: ... }})
```

Triggered exactly when: `len(subpost_list) > 0 AND thread.tid > 0 AND
post.pid > 0 AND current_page > 0 AND current_page < 2000`.

**Step 5 -- media fetches (queued inline, plain GET, whenever found in
any Step 1-4 response):**

* An avatar: `GET https://himg.bdimg.com/sys/portrait/item/<portrait,
  with any trailing "?..." stripped>` -- once per distinct `portrait`
  value encountered (from a page response's `user_list`, a floor
  response's `subpost.author`, or a `Content` fragment's own `portrait`
  field 49).
* An image: `GET <origin_src, or big_cdn_src, or cdn_src, or src --
  first one present, verbatim, no rewriting>` for any `Content` fragment
  with `type == 3 or type == 20`.
* The thread's video (page 1 of posts only): `GET
  <Thread.video_info.video_url, verbatim>`.

None of these trigger any further requests of their own -- they're leaves
in the request graph.

### One subtlety worth being explicit about: what happens on a decode failure

`get_urls`'s posts-page branch has two paths after decoding the response:
`if top.data is present and non-empty then <handle it as described
above, including the case where error_code != 0, which just returns
early with no further requests> else <re-queue Step 1 again, exactly as
if this were Step 0's response>`. This second path is specifically for a
response that doesn't even have a `data` field at all -- which, in
practice, only really happens for Step 0's non-protobuf GET response
itself. A real "post deleted"-style error response **does** have a
(possibly near-empty) `data` field present alongside its nonzero error
code -- confirmed by inspecting a real such response's raw bytes
(`0a 36 ... 12 07 70 de da 02 c0 05 04`: field 1, the `Error`, is 0x36=54
bytes; field 2, `12 07 ...`, a present-but-tiny 7-byte `data` blob,
follows it) -- so a genuinely deleted/inaccessible thread correctly takes
the early-return path on its very first real page-1 response and never
loops back into re-sending Step 1 forever. (This is purely about whether
to keep *crawling* -- whether that same response gets *archived* is a
separate decision, see §5: yes, it does.)

## 2. HTTP transport

| | |
|---|---|
| Posts endpoint | `POST https://tiebac.baidu.com/c/f/pb/page?cmd=302001` |
| Floor endpoint | `POST https://tiebac.baidu.com/c/f/pb/floor?cmd=302002` |
| Body | `multipart/form-data`, boundary `-*endfield-`, one part: `name="data"`, `filename="file"`, `Content-Type: application/octet-stream`, the serialized request message's raw bytes |
| Headers | `Content-Type: multipart/form-data; boundary=-*endfield-`, `x_bd_data_type: protobuf` |

The multipart wrapping is the API's own requirement (confirmed live --
posting the raw protobuf bytes directly, without this wrapper, is not
how the real app client does it and was not tested as an alternative);
it applies regardless of implementation language.

### What the response actually looks like

Confirmed live against both endpoints, for both a successful (18,577-byte,
real post content) and an error (65-byte "post may have been deleted")
page response, and separately for a floor response -- all three share the
exact same transport shape:

```
HTTP/1.1 200 OK
Content-Type: application/octet-stream
Transfer-Encoding: chunked
X_bd_data_type: msgpack,nginx
```

* **The body is the raw serialized `PageResIdl`/`FloorResIdl` message,
  nothing else** -- no multipart wrapper, no JSON, no base64, no
  length-prefix framing in front of it. The whole chunked-transfer body,
  concatenated, decodes directly as one protobuf message per §1's schema.
* **`X_bd_data_type: msgpack,nginx` is misleading -- the body is protobuf,
  not msgpack**, despite what this response header claims. (The *request*
  header with a similar name, `x_bd_data_type: protobuf`, is accurate; only
  the *response* header says the wrong thing.) An implementation that
  branches on this header to pick a decoder would decode the body
  incorrectly; decode as protobuf unconditionally.
* HTTP status is always `200` for both a real success and a real
  `error.error_code != 0` response alike -- the distinction between them is
  only inside the decoded body (§5), never in the status code or any
  header.
* **Step 0's response is different from the rest**: `Content-Type:
  application/x-javascript;charset=utf-8`, and the body is a small, plain
  **JSON** object, not protobuf -- confirmed live:
  `{"time":1796697491,"error_msg":"未知错误","error_code":110001,"logid":"2291679194","ctime":"0","server_time":8}`
  ("未知错误" = "unknown error" -- this is Baidu's generic malformed/
  incomplete-request error envelope, returned because Step 0 is a bare GET
  with no actual data payload, not because anything is wrong). This JSON
  shape is specific to Step 0; it is never seen from Step 1 onward. This is
  exactly why §1b calls this response "irrelevant" -- its only real effect
  is the `Set-Cookie` header, not anything in this body.

### The required session cookie

Before any POST, issue a plain `GET
https://tiebac.baidu.com/c/f/pb/page?cmd=302001&_tid=<tid>`. Its response
sets `Set-Cookie: BAIDUID=...; domain=.baidu.com; max-age=31536000`.
**That cookie must be attached to the POST request(s) that follow, for
that same `tid`, or the server responds as if the thread were deleted**
-- confirmed live by direct A/B testing: the identical POST, to the
identical real, existing thread, succeeds with the cookie and fails
(`error.error_code` nonzero, decoding to `贴子可能已被删除` / "post may
have been deleted") without it. There is no other signal distinguishing
this from a genuinely deleted thread in the response itself -- the
cookie is not optional, for any implementation. This project re-fetches
it fresh per thread rather than relying on reuse across items.

## 3. Avatar URL construction

`AVATAR_BASE = "https://himg.bdimg.com/sys/portrait/item/"`. Strip any
trailing `?...` query string from a `portrait` value, then append it to
`AVATAR_BASE`. Fetch once per distinct `portrait` value per thread.

## 4. Pagination termination

* **Posts**: request `pn+1` while `thread.tid > 0 AND len(post_list) > 0
  AND (total_page == 0 OR current_page < total_page) AND current_page <
  2000` (hard safety cap against a response that never legitimately
  terminates).
* **Floor**: request `pn+1` while `len(subpost_list) > 0 AND thread.tid >
  0 AND post.pid > 0 AND current_page > 0 AND current_page < 2000`.

Confirmed live: a `pn` beyond the real last page for a post returns a
**valid, error-free, but empty** response (`data` present, `subpost_list`
empty) -- not an error -- so "stop on empty" is the correct and only
termination signal needed; there is no separate explicit has-more-pages
flag to rely on instead.

## 5. Item identity, validation, retries

* Item name: exactly `thread:<tid>` (digits only).
* A response should be archived whenever it's a genuine, well-formed
  protobuf envelope with `data` present -- **regardless of
  `error.error_code`**. A nonzero error code (confirmed live to include
  "post may have been deleted") is still real, positive evidence that
  this id was actually checked and what the server said about it --
  worth keeping, not discarding, the same way this warrior family's
  other projects keep a 404 rather than throw it away. The only case
  genuinely worth skipping is a response that isn't a well-formed
  protobuf envelope *at all* (no `data` field present, present only
  for the one plain, non-protobuf seed GET in this flow -- see §1b).
  A fix matching this exact reasoning was made during this project's
  own completeness audit: confirmed live, a genuinely deleted thread
  (id `335675392`) previously produced a WARC with **zero** response
  records at all, and this was never caught by integrity checking
  (`wget-at`'s own `warcinfo` record alone keeps a WARC file's byte size
  above zero) -- the item would silently "succeed" with no trace that
  anything was ever checked. Whether to keep *paginating* on a nonzero
  error code is a separate decision (no -- see §1b's early-return) from
  whether to *archive* the one response that said so (yes).
* Transient failures (`429`, `5xx`, connection error): exponential
  backoff, retried a bounded number of times before the whole item is
  abandoned for that run (eligible for a later retry, not retried
  further within the same run).
* Outlinks: any `http(s)://` URL found in a `Content` fragment's `text`
  (2), `link` (3), or `src` (4), or a Tieba+ card's `jump_url` (field 40
  → field 3), excluding anything under
  `baidu.com`/`bdimg.com`/`tieba.com`, is a candidate for ArchiveTeam's
  URLs project backfeed.

## 6. What this does not cover

* Voice message audio bytes (`Content.type == 10`) -- no verified
  download URL.
* Forum-directory/listing metadata -- Tieba's own forum-browse API
  requires a logged-in session (`BDUSS`), unlike everything documented
  above, and is out of scope for this project.
* Genuine multi-page floor (sub-reply) content beyond page 1 was not
  independently confirmed with a real example large enough to need it
  (see `SUBMISSION.md` §5) -- the empty-response termination behavior in
  §4 is confirmed; whether anonymous access can reach real page-2+
  content on a sufficiently large post is reasoned to work via the same
  schema and code path, not directly observed.
* A per-fragment video's own `src`/`link` fields (type 5, per aiotieba's
  real schema) are not read -- this project relies solely on the
  thread-level `VideoInfo.video_url` (§1, `Thread.video_info`, field 79)
  instead. Whether the per-fragment fields are ever actually populated in
  a real response (as opposed to existing in the schema but always empty
  in practice) was not directly tested.
