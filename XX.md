NIP-XX
======

Blogs
-----

`draft` `optional`

This NIP defines `kind:30026`, an _addressable event_ that describes a blog: a named collection of [NIP-23](23.md) long-form articles, written by one owner and optionally a set of co-authors.

A blog gives readers and clients something NIP-23 alone does not have: a headline and sub-headline to show above the articles, and an author-controlled answer to "which articles belong here?".

## Blog definition

```jsonc
{
  "kind": 30026,
  "pubkey": "<owner pubkey>",
  "created_at": 1795850960,
  "tags": [
    ["d", "testblog"],
    ["title", "A small testblog"],
    ["summary", "Notes from the n23 lab"],
    ["image", "https://example.com/banner.jpg"],
    ["p", "<co-author pubkey>", "<optional relay URL>", "author"]
  ],
  "content": "<optional Markdown: about this blog>",
  // other fields...
}
```

- `d` (required): the blog identifier, unique per owner.
- `title`: the blog's headline. Clients SHOULD show it in place of a site name when presenting the blog or one of its articles.
- `summary`: a sub-headline, shown under the title in smaller type.
- `image`: a banner or logo URL.
- `p` with the marker `author` (zero or more): a co-author who may publish articles into this blog. The owner is always an author and does not need a `p` tag. Other markers MAY be defined later; clients MUST ignore `p` tags whose marker they do not understand.
- `.content`: optional Markdown describing the blog, with the same formatting rules as NIP-23.

`title`, `summary` and `image` have the same meaning as the NIP-23 tags with these names.

Since the event is addressable, the owner updates the blog (new headline, added or removed co-authors) by publishing a new event with the same `d`. Links to the blog SHOULD use an `naddr` ([NIP-19](19.md)), so they keep pointing at the current version.

## Publishing an article into a blog

An article (`kind:30023`) joins a blog by including an `a` tag with the blog's coordinate:

```jsonc
{
  "kind": 30023,
  "pubkey": "<author pubkey>",
  "tags": [
    ["d", "hello-world"],
    ["title", "Hello, World"],
    ["a", "30026:<owner pubkey>:testblog", "<optional relay URL>"]
  ],
  "content": "...",
  // other fields...
}
```

An article MAY tag more than one blog.

## Membership

An article belongs to a blog only when **both** of these hold:

1. the article has an `a` tag with the blog's coordinate, and
2. the article's `pubkey` is the blog owner, or is listed in the blog's `p` tags with the marker `author`.

Both the owner and the author have to agree. A third party cannot add posts to a blog by tagging it. The owner removes a co-author by publishing the blog without their `p` tag, and an author removes an article from a blog by publishing it without the `a` tag.

Clients MUST apply this rule before showing an article as part of a blog. That includes listing it, counting it, or showing the blog's title above it. An article that tags a blog but fails the rule is shown as a standalone article.

## Querying

To list a blog's articles, fetch the blog definition, then query the articles that tag it:

```jsonc
["REQ", "blog", {"kinds": [30026], "authors": ["<owner pubkey>"], "#d": ["testblog"]}]
["REQ", "posts", {"kinds": [30023], "#a": ["30026:<owner pubkey>:testblog"]}]
```

and drop any article whose `pubkey` is not the owner or a `p … author` of the blog. Articles are de-duplicated by `pubkey` + `d`, keeping the newest `created_at`.

To find the blogs an article claims to belong to, read its `a` tags that start with `30026:`, fetch those blog definitions, and apply the membership rule.

## Prior art

- [NIP-51](51.md) curation sets (`kind:30004`) are lists of articles a user finds interesting, often written by others. They have no authorship model.
- [NIP-72](72.md) communities (`kind:34550`) use a similar definition-plus-`a`-tag shape, but anyone may post and moderators approve each post afterwards.
- NKBIP-01 curated publications (`kind:30040`) are ordered, book-like indexes with fixed contents.

A blog is open-ended like a community, but membership is decided up front by the owner's author list rather than by moderating each post.
