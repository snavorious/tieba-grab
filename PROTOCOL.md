# tieba-grab protocol specification

A complete, field-by-field reference for the `tiebac.baidu.com` app-client
protobuf API this project uses, detailed enough to reimplement
`tieba.lua` from scratch without reading its source. Everything below was
either read directly out of the real binary responses (reverse-engineered
during this project's completeness audit) or taken from the aiotieba
reference client this protocol was originally cross-checked against.

## 1. Wire format primitives

Two protobuf wire types are used here, both standard:

**Varint** (field tag, and any integer value): 7 bits per byte,
least-significant group first; every byte except the last has its top bit
(`0x80`) set.

```
encode(n):
    while n >= 128:
        emit byte (n % 128) | 0x80
        n = n // 128
    emit byte n

decode(bytes, pos):
    val, shift = 0, 0
    loop:
        b = bytes[pos]; pos += 1
        val += (b & 0x7F) << shift
        if (b & 0x80) == 0: return val, pos
        shift += 7
```

**Field tag**: `tag = (field_number << 3) | wire_type`. Since `<<3` is
`*8`, a tag is just `field_number * 8 + wire_type`. Wire types used here:

* `0` (varint) — tag `field_number * 8`, immediately followed by a varint
  value.
* `2` (length-delimited) — tag `field_number * 8 + 2`, followed by a
  varint length, then exactly that many raw bytes (a string, opaque
  bytes, or an embedded sub-message, decoded the same generic way
  recursively).

Wire types `1` (fixed64) and `5` (fixed32) are skipped (8 / 4 bytes
discarded) if ever encountered -- no field used by this project has
either type.

**A zero-valued varint field is never written at all** (protobuf
implicit-presence) -- a decoder cannot distinguish "explicitly 0" from
"absent"; this project treats both as "not present" uniformly, which is
safe for every field it reads (none of them are meaningfully `0` on
success).

**Generic decoder**: scan the buffer from the start; for each tag, extract
`field_number`/`wire_type`, decode the value per its wire type, and
accumulate values into a **list keyed by field number** (supporting
protobuf's "repeated field" convention naturally: the same field number
appearing multiple times just means multiple list entries). Reading
"the" value of a field conventionally means its *first* occurrence.

## 2. HTTP transport

| | |
|---|---|
| Posts (page) endpoint | `POST https://tiebac.baidu.com/c/f/pb/page?cmd=302001` |
| Floor (sub-reply) endpoint | `POST https://tiebac.baidu.com/c/f/pb/floor?cmd=302002` |
| Body | `multipart/form-data`, boundary `-*endfield-`, one part: `name="data"`, `filename="file"`, `Content-Type: application/octet-stream`, raw protobuf bytes |
| Headers | `Content-Type: multipart/form-data; boundary=-*endfield-`, `x_bd_data_type: protobuf` |

### The required session cookie

Before any POST, issue a plain `GET
https://tiebac.baidu.com/c/f/pb/page?cmd=302001&_tid=<tid>`. Its response
sets `Set-Cookie: BAIDUID=...; domain=.baidu.com; max-age=31536000`.
**That cookie must be attached to the POST request(s) that follow, for
that same `tid`, or the server responds as if the thread were deleted**
-- confirmed live by direct A/B testing: the identical POST, to the
identical real, existing thread, succeeds with the cookie and fails
(error code nonzero, decoded text `贴子可能已被删除` / "post may have
been deleted") without it. There is no other signal distinguishing this
from a genuinely deleted thread in the response itself -- the cookie is
not optional. One cookie, once obtained, appears to remain valid for the
life of that session (a year-long expiry is advertised); this project
re-fetches it fresh per thread rather than relying on reuse across items.

## 3. Request messages

**`CommonReq`** (embedded in every request -- identifies the calling
client):

| field | wire | value |
|---|---|---|
| 1 | varint | `2` (a constant client-type code) |
| 2 | bytes | `"12.64.1.1"` (an app version string) |

**Posts request** (outer `PbPageReqIdl`): a single field 1 (bytes),
containing the entire `DataReq` message below as its payload.

`DataReq` (posts):

| field | wire | meaning |
|---|---|---|
| 4 | varint | `tid` |
| 13 | varint | `rn` -- requested page size (this project always sends `30`) |
| 18 | varint | `pn` -- page number, 1-based |
| 25 | bytes | embedded `CommonReq` |

**Floor/comments request** (outer `PbFloorReqIdl`): same single-field-1
wrapping pattern.

`DataReq` (floor) -- **different field numbers from the posts request**,
despite the conceptually identical role:

| field | wire | meaning |
|---|---|---|
| 1 | varint | `tid` |
| 2 | varint | `pid` -- the top-level post whose sub-replies are wanted |
| 4 | varint | `pn` -- floor page number |
| 9 | bytes | embedded `CommonReq` |

Note: no `rn`/page-size field exists for the floor request at all -- the
server unilaterally decides the sub-reply batch size per page.

## 4. Response messages

Both endpoints share the same outer envelope:

| field | wire | meaning |
|---|---|---|
| 1 | bytes | embedded `Error`: field 1 (varint) = `error_code` (`0` = success; see cookie note above for what a nonzero code can mean) |
| 2 | bytes | embedded `Data` (only meaningful when `error_code == 0`) |

### Posts response `Data`

| field | wire | meaning |
|---|---|---|
| 3 | bytes | embedded `Page`: field 3 (varint) = current page number; field 5 (varint) = `total_page` |
| 6 | bytes, repeated | one `Post` per top-level post on this page |
| 8 | bytes | embedded `Thread`: field 1 (varint) = the thread's own authoritative `tid`; field **79** (bytes, meaningful only when the current page is 1) = embedded `VideoInfo`: field 2 (string) = the real playable thread-level video URL |
| 13 | bytes, repeated | one `User` per participant visible on this page: field 5 (string) = `portrait` |

`Post`:

| field | wire | meaning |
|---|---|---|
| 1 | varint | `pid` |
| 5 | bytes, repeated | this post's content, as `Content` fragments (§5) |
| 13 | varint | `sub_post_number` -- if `> 0`, issue a floor request for this `pid` |

### Floor response `Data` -- a different message shape, same envelope

| field | wire | meaning |
|---|---|---|
| 1 | bytes | embedded `Page`: field 3 (varint) = current floor-page number |
| 3 | bytes | embedded `Post` (the **parent** post): field 1 (varint) = its `pid` |
| 4 | bytes, repeated | one `SubPost` per 楼中楼 reply |
| 5 | bytes | embedded `Thread`: field 1 (varint) = `tid` |

`SubPost`:

| field | wire | meaning |
|---|---|---|
| 2 | bytes, repeated | this reply's content, same `Content` structure as a top-level post (§5) |
| 7 | bytes | embedded `Author`: field 5 (string) = `portrait`. A subpost's own direct author-id-equivalent field is never populated by the real API (always reads as `0`) -- this nested `Author` message is the only reliable source of who wrote a sub-reply. |

## 5. `Content` fragment (shared by posts and sub-replies)

| field | wire | meaning |
|---|---|---|
| 1 | varint | fragment `type` code (table below) |
| 2 | string | generic text -- always scanned for outlink URLs regardless of type |
| 4 | string | also scanned for outlinks; also the lowest-priority fallback image URL |
| 8 | string | `cdn_src` -- medium-quality image URL (2nd fallback) |
| 9 | string | `big_cdn_src` -- higher-quality image URL (1st fallback) |
| 25 | string | `origin_src` -- full original resolution (preferred whenever present) |

For an image fragment (`type` 3 or 20), use whichever of
`origin_src → big_cdn_src → cdn_src → field 4` is present first.

### Fragment type codes

| type(s) | meaning | handling |
|---|---|---|
| 0/9/18/27/40 | text variants (plain/phone/topic/baike/meme) | recorded as text |
| 2/11 | emoji | recorded as a text label |
| 3/20 | image | fetched per the priority chain above |
| 1 | link | text + URL recorded; URL becomes an outlink candidate |
| 4 | @mention | recorded as text |
| 5 | video (per-fragment) | no playable URL found at this level; see thread-level `VideoInfo` (field 79) instead |
| 10 | voice message | only a `voice_md5` identifier exists in this API; no verified download URL pattern -- **known gap, audio bytes not fetched** |
| 35/36/37 | "Tieba+" card | title/description recorded; `jump_url` becomes an outlink |
| 34/52 | deprecated poll/tiebaplus | empty in practice, skipped |

## 6. Avatar URL construction

`AVATAR_BASE = "https://himg.bdimg.com/sys/portrait/item/"`. Strip any
trailing `?...` query string from a `portrait` value, then append it to
`AVATAR_BASE`. Fetched once per distinct `portrait` value per thread.

## 7. Pagination termination

* **Posts**: request `pn+1` while `tid > 0 AND len(posts) > 0 AND
  (total_page == 0 OR cur_pn < total_page) AND cur_pn < 2000` (hard
  safety cap against a response that never legitimately terminates).
* **Floor**: request `pn+1` while `len(subposts) > 0 AND tid > 0 AND
  pid > 0 AND cur_pn > 0 AND cur_pn < 2000`.

Confirmed live: a `pn` beyond the real last page for a post returns a
**valid, error-free, but empty** response (`Data` present with zero
length) -- not an error -- so "stop on empty" is the correct and only
termination signal needed; there is no separate explicit
has-more-pages flag to rely on instead.

## 8. Item identity, validation, retries

* Item name: exactly `thread:<tid>` (digits only).
* A response is written to the output WARC only if: HTTP status 200, the
  envelope's `Data` field (2) is present, AND `error_code == 0`. Any
  other outcome writes nothing for that specific request -- not even a
  "not found" placeholder record.
* Transient failures (`429`, `5xx`, connection error): exponential
  backoff (`2^tries` seconds, randomized), up to 5 attempts, then the
  whole item is abandoned for this run (marked bad, eligible for a later
  retry by a fresh run, not retried further within this one).
* Outlinks: any `http(s)://` URL found in `Content` fragment text (fields
  2/4) or a Tieba+ card's `jump_url`, excluding anything under
  `baidu.com`/`bdimg.com`/`tieba.com`, is collected as a candidate for
  ArchiveTeam's URLs project backfeed.

## 9. What this does not cover

* Voice message audio bytes (§5, type 10) -- no verified download URL.
* Forum-directory/listing metadata -- Tieba's own forum-browse API
  requires a logged-in session (`BDUSS`), unlike everything documented
  above, and is out of scope for this project.
* Genuine multi-page floor (sub-reply) content beyond page 1 was not
  independently confirmed with a real example large enough to need it
  (see `SUBMISSION.md` §5) -- the empty-response termination behavior in
  §7 is confirmed; whether anonymous access can reach real page-2+
  content on a sufficiently large post is reasoned to work via the same
  code path, not directly observed.
