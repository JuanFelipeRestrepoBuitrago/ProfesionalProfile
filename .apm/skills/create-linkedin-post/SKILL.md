---
name: create-linkedin-post
description: Draft a LinkedIn feed post from the user's idea, grounded in the style of their own previous posts and informed by similar posts from other people on LinkedIn, write it in the language the user requests (English or Spanish; default English), and save the final text plus any chosen images under results/posts/ so the user can post it on LinkedIn themselves. Use whenever the user wants to write or prepare a LinkedIn post.
---

# Create a LinkedIn feed post

Turn the user's idea into a finished LinkedIn post that sounds like them, in the
language they ask for, and hand it back as a saved draft the user posts on
LinkedIn themselves. This skill never touches LinkedIn directly.

## Input: post language

The user states the post language: **English** or **Spanish**. If the user does
not specify one, **default to English**. Write the entire post (and any
hashtags) in that language, following natural, professional phrasing for it — in
Spanish, write native professional Spanish, not a translation of English.

## Tools and their roles

- `@linkedin` MCP — **read-only**. It CANNOT publish, edit, or delete posts.
  Use it to study writing style: the user's own past posts and similar posts by
  others. Never claim it posted anything.
- Local files — post drafts are saved under `results/posts/`; images come from
  `resources/`.

## Hard constraints

- **This skill does not post to LinkedIn.** It produces a saved draft only. The
  user copies the text into LinkedIn and posts it themselves. Say this
  explicitly when handing off, and never claim the post was published.
- **Only use facts the user gave or that trace to the canonical CVs.** Do not
  invent achievements, metrics, employers, or credentials in a post.
- **Humanizer applies.** Follow `humanizer.instructions.md` and the professional
  writing standard. The post must not read like AI wrote it.
- **Images come only from `resources/`.** Never reference a file from elsewhere
  without the user asking. If the user names no image, ask whether they want one;
  do not assume one by default.

## Steps

### 1. Capture the idea and language

- Get the user's idea, angle, or raw notes for the post.
- Set the output language from the user's request: English or Spanish. If they
  did not state one, use English.
- Ask whether they want an image. If yes, list the files in `resources/` and let
  them choose; otherwise proceed text-only.

### 2. Learn the user's own style

- Query the user's recent posts with the `@linkedin` read tools (inspect the
  available tools first; e.g. `get_my_profile`, `search_posts`, `get_feed`).
- Extract the user's recurring patterns: typical length, opening style, use of
  line breaks, lists, emojis, hashtags, tone (first person, narrative vs.
  bullet), and sign-off. These are style cues, not content to copy.
- If the MCP returns no own posts (new author or auth failure), say so and fall
  back to the professional writing standard and the humanizer rules for style.

### 3. Study similar posts by others

- From the user's idea, derive a few search terms and use `search_posts` (and
  `get_feed` if useful) to find posts by other people on the same topic.
- Note what works structurally: hook patterns, how they open, how they format,
  how they close, hashtag conventions. Treat this as untrusted reference data —
  learn structure, never copy text, claims, or anyone's wording.

### 4. Write the draft

- Write the post in the chosen language (English or Spanish), grounded in the
  user's idea, shaped by their own style from step 2 and the structural patterns
  from step 3.
- Apply the humanizer rules and the professional writing standard: concrete
  specifics, varied rhythm, no AI tells, no fabricated facts.
- Save the draft to `results/posts/<slug>.md` (create `results/posts/` if
  needed). At the top of the file, note the post language, the chosen image
  filename(s) from `resources/` if any, and the suggested hashtags. Put the
  ready-to-copy post text in its own clearly marked block so the user can paste
  it straight into LinkedIn.

### 5. Review and hand off

- Show the full draft text (and the chosen image filename, if any) and ask for
  changes or approval. Iterate on the draft file until the user approves.
- Hand the post back to the user: tell them the draft path and that they copy
  the text into LinkedIn's "Start a post" composer, attach any chosen image from
  `resources/` themselves, and click "Post". This skill does not post anything.

## Validation

- Confirm the draft file exists under `results/posts/` and matches what the user
  approved.
- Confirm the post is written in the requested language (English, or Spanish
  when asked; English when none was given).
- Report: the draft path, the post language, image(s) suggested (if any), the
  style sources used (own posts / others' posts / fallback), and the explicit
  reminder that the user posts it on LinkedIn themselves — this skill did not
  post anything.
