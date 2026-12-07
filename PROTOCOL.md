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
    // further fields (app_icon=6, target_type=12, h5_jump_type=13,
    // h5_jump_number=14, h5_jump_param=15, jump_type=16, button_desc=23)
    // exist in the real schema but aren't used by this project.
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
* A response should be treated as archival content only if: HTTP status
  200, `data` is present, AND `error.error_code == 0`. Any other outcome
  means there is nothing to record for that specific request -- not even
  a "not found" placeholder.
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
