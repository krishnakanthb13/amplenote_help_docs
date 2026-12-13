# All about searching, lookup and filtering for notes and tasks

> [← Help Index](../00-index.md) · Category: [Search, Lookup & Navigation](./index.md) · [Source ↗](https://www.amplenote.com/help/all_about_search_lookup_filtering)

## Searching inside a note (find in note)

### Web and PWA: built-in browser search

Modern browsers provide built-in search functionality (typically `Ctrl-F` or `Cmd-F`) that works well for locating text within long notes in the web client.

### Mobile and native desktop clients

Mobile apps and native desktop clients (Windows/macOS/Linux) offer a "Search note..." feature accessible through: triple dot menu → "More options…" → "Search note..."

This enhanced version searches Rich Footnotes in addition to regular note content.

![Open triple dot for a note, then 'More Options...' -> 'Search Note'](https://images.amplenote.com/6505a3de-cd28-11ee-8ec2-66615dfa637a/bd9f7401-fe29-42e2-ba1b-ecbec197fcf6.png)

## Searching for notes, PDFs

Amplenote offers oh so many paths to finding the notes you're after.

Maximizing the ease of finding PDFs (which can be uploaded to any note, **or** any Rich Footnote link) from the content inside the PDF is a top priority of Amplenote across platforms.

### Searching for notes from content in a PDF or image

Amplenote automatically runs OCR on every image and PDF uploaded to your notebook and adds it to your client's search index. If you like, you can [click the overlaid icon on an image](https://images.amplenote.com/c0cee21c-24a2-11ef-8ea9-9e00649d95f8/ee12adbe-b8e3-4cb6-aa84-e6674ca91a03.png) to output the text to be visible in the note.

**The normal input you use for "Search notes" will automatically index every word from every PDF you upload**. ✨

![If you have a confirmation number, or any known words in a PDF, you can use full text search to find it](https://images.amplenote.com/c0cee21c-24a2-11ef-8ea9-9e00649d95f8/a5a53563-248b-469b-9239-c5516462f54e.png)

When searching for text in a PDF, it doesn't matter if the PDF in the note is already opened. Your search match will show up either way. Once the note is opened, click to view the PDF (and download to your device file system if desired) if it's not already open:

![A note with a PDF, opened from a search query](https://images.amplenote.com/c0cee21c-24a2-11ef-8ea9-9e00649d95f8/65e3e4f3-fc9a-43a0-a3f3-e13da9f6d3c7.png)

As you can see in the search screenshot, the context surrounding the text match is also shown in the search result.

When you use an agent to search your notes, it will be able to access PDF content to the extent that it retrieves the note or has access to the full search index. Read more about searching via LLMs in the "Best for agent-based note search" section below.

## Searching for notes

Amplenote provides two primary search methods:

### Quick Open (recommended for everyday use)

Quick Open is accessed via `CMD-O` (macOS) or `Ctrl-O` (Linux/Windows). It searches note titles and supports multiple filtering options. The feature displays recently visited notes and modes when first opened, before typing.

[Full documentation available](./organizing_notes_quick_search.md)

![Quick Open can look up notes by title, it supports multiple filtering options and also user to jump between view modes (e.g., jots, notes, tasks, calendar)](https://images.amplenote.com/692a1aa2-b81e-11eb-99b8-eaa3c46a2c1d/a2632d98-c634-483c-a197-ec00dc7bf525.gif)

![Quick Open menu](https://images.amplenote.com/692a1aa2-b81e-11eb-99b8-eaa3c46a2c1d/80bb70f8-a1b4-4b1f-9f60-530886cc80dd.png)

### Full text search

Full text search examines complete note contents, including OCR-recognized text from images. Accessed via the "Search notes" input field in navigation, it searches auto-archived notes and uses fuzzy matching (which may produce noisier results than Quick Open).

**Mobile access:** Tap the magnifying glass, then select "Full search"

![Tap the magnifying glass, then choose 'Full search'](https://images.amplenote.com/692a1aa2-b81e-11eb-99b8-eaa3c46a2c1d/d04c147b-8494-4c71-9ba4-bf331e72327b.gif)

#### Excluding note content from search results

A toggle allows searching based solely on note titles rather than matching against full content.

![Excluding note content from search results](https://images.amplenote.com/c0cee21c-24a2-11ef-8ea9-9e00649d95f8/88043638-1c4b-4164-b395-6bc9e7445a14.png)

#### Saved searches in Notes Mode

Tag, group, and keyword combinations can be saved to shortcuts for quick access later. Check out [Saved Searches, Tag Shortcuts, and the Default Shortcut](../05-organize/tag_shortcuts_default_tag_shortcut.md) for more info.

#### Best for agent-based note search

If you can only barely remember the detail you're looking for, LLM agents will figure out the finer details for you. How long it takes them will depend on how you call them.

The fastest option to search through thousands (or tens of thousands) of notes within a few seconds is the [Amplenote Desktop MCP server (available to Unlimited+ subscribers)](https://www.amplenote.com/help/ai_mcp_server_connect_amplenote_claude_codex), which can access your notes and tasks through a streamlined set of methods, **including** the same full text search that is used by the client to index the content from PDFs and images.

The [Amplenote ChatGPT Plugin or Claude Connector (available to Pro+ subscribers)](https://www.amplenote.com/help/openai_plugin_anthropic_connector_integration_setup) is another capable option to locate past content that you might only remember hazily. Its disadvantage is that, in order to maximize the security of your notes, Amplenote encrypts them at rest and does not allow its server to read the note content, outside of individual note content lookups. Since the server is (intentionally) bereft of a full text index of all the content in all your notes. That means that the plugins can't look up content from within a PDF, the way that the MCP can. It needs to first locate plausible note titles (and tags) for your PDF, then check the attachments in turn to find the one that contains your exact phrase.

If we receive interest on our [Suggested Feature board](https://amplenote.com/suggested_features), we could potentially build a server-located index of text from PDF attachments, to expedite the speed that a cloud agent would be able to find specific content in PDFs that you've uploaded.

There is also a [search agent built into Agent Pro](https://www.amplenote.com/plugins/ample_agent_pro), but it's hard for that implementation to keep pace with the quality of the agentic loop offered when you interact with the tools directly.

#### Searching from Graph Mode

Quick Open and full text search are available in Graph Mode with an options menu toggle to switch between them.

![Searching from Graph Mode](https://images.amplenote.com/c0cee21c-24a2-11ef-8ea9-9e00649d95f8/d3147d4e-ab8f-4a86-af34-aa2f2d2f2978.jpg)

### Filtering notes

Multiple filtering options exist for both search methods. [See filtering documentation](./search_filter_tags_groups.md)

![Filtering notes](https://images.amplenote.com/4cf4e692-e58a-11ec-a6de-f2e2bc5c6b4b/eb97bb7c-b126-440e-b286-d0188d1e3047.png)

### iOS Spotlight search

iOS users can swipe down from the home screen to search notes by title using Spotlight integration.

![iOS Spotlight search for notes](https://images.amplenote.com/c0cee21c-24a2-11ef-8ea9-9e00649d95f8/230343db-d639-462f-9a95-611fef1b439a.png)

## Searching for tasks

Two methods exist for task searching:

- Look up tasks by description using Quick Open
- Filter by tags and note references (backlinks/projects)

![Filtering tasks by Note References](https://images.amplenote.com/62ccdd04-76da-11ec-b1d8-1eca04f4fc71/b23491ac-7f4a-4013-b69c-80166240044e.gif)

### Saved task searches

Task filters applied in Tasks Mode and Calendar Mode can be saved to shortcuts for easy access.

## Searching for backlinks/note references

The Backlinks panel at the bottom of notes displays all linking notes. Filtering options are available when the list grows lengthy. See the [backlinked note references filtering documentation](./locate_backlink_note_content.md).

![Enter a tag to filter the list of backlinks that are shown](https://images.amplenote.com/e7a0a100-1e02-11eb-a21d-769e40351abc/c284fccc-1730-4d71-9317-b1107233957b.gif)
