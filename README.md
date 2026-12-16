# Library of Alexandria for developers
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-ltvspot-library-of-alexandria-mcp-62657fc4/badge.svg)](https://www.tensorblock.co/mcp/servers/github-ltvspot-library-of-alexandria-mcp-62657fc4)


**Library of Alexandria: 200,000+ classic books to read and listen to, in 25 languages, with a free preview of every book and a free trial.** This repository holds the library's read-only [MCP server](https://registry.modelcontextprotocol.io/v0/servers/io.github.ltvspot%2Flibrary-of-alexandria/versions/latest) (`io.github.ltvspot/library-of-alexandria` in the official MCP Registry), REST API, SDKs and command line, and points to its open OPDS 1.2 feed.

The library's catalogue, its free shelf and its print editions, as one small set of **read-only tools** that any program, assistant or model can call. There is no key and nothing to sign up for. The tools never sign anyone in, take a payment or change anything; every title they return carries the address of its page on libraryofalexandria.com, where a person reads, listens, prints or starts.

Three doors lead to the same eight tools:

| Door | Address | For |
|---|---|---|
| **MCP** (Streamable HTTP) | `https://mcp.libraryofalexandria.com/mcp` | Claude, ChatGPT, Gemini, Grok, Copilot, Perplexity, Le Chat, LM Studio, Open WebUI, Cursor, VS Code, Goose and every other MCP client |
| **REST + OpenAPI 3.1** | `POST https://api.libraryofalexandria.com/v1/<tool>` and `GET .../v1/openapi.json` | scripts, automation tools (n8n, Zapier, Make, Dify, Flowise), Open WebUI tool servers, Copilot Studio |
| **Tool files** for model makers | `GET .../v1/tools?format=openai|openai-chat|anthropic|gemini|ollama|mcp` | any program that passes tool definitions to a model |

## The eight tools

| Tool | What it does |
|---|---|
| `search_books` | find titles by words from a title, an author or a topic, in any language of the catalogue |
| `get_book` | the facts of one title: author, original title, cover, print editions, its page in each language |
| `get_summary` | the first key idea of the 15-minute summary of one title in full, and the headings of the others (`part` chooses one) |
| `get_sample` | the free opening of one title, in pages of at most 400 words (`page` chooses one) |
| `list_free_shelf` | the titles on the free shelf, by language and subject |
| `read_free_chapter` | one chapter of a free-shelf title, in pages of at most 400 words |
| `get_print_options` | the print editions of one title (standard and large print; paperback or hardcover) with the list price in US dollars |
| `get_publisher_info` | who publishes the library, the languages, the terms and privacy pages |

A summary, a sample page or a free-shelf chapter that is not open yet (a title, a language, or all texts before they go online) answers plainly that it "opens here soon"; the tools then fill in without any change on your side. The text tools count the words they hand out for each client (72,000 a day and 48,000 an hour) and show what is left in `budget`.

## Live MCP server

- Endpoint (Streamable HTTP, no key): `https://mcp.libraryofalexandria.com/mcp`
- Official MCP Registry entry: `io.github.ltvspot/library-of-alexandria` ([registry record](https://registry.modelcontextprotocol.io/v0/servers/io.github.ltvspot%2Flibrary-of-alexandria/versions/latest))
- Glama listing: [glama.ai/mcp/servers/ltvspot/library-of-alexandria-mcp](https://glama.ai/mcp/servers/ltvspot/library-of-alexandria-mcp)

The eight tools below are the open, no-sign-in core. The live server also lists study-guide, quotation, recommendation and print-quote tools (for example `browse_collection`, `get_themes`, `get_chapter_summary`, `find_quote_source`, `explain_phrase`, `recommend_classics`, `quote_custom_print`) and member tools that only answer for a signed-in member; call `tools/list` for the current set.

## OPDS catalog (OPDS 1.2, Atom)

A public OPDS 1.2 feed of the free shelf is live at **[read.libraryofalexandria.com/opds](https://opds.libraryofalexandria.com/opds/root.xml)** (also at [api.libraryofalexandria.com/opds](https://api.libraryofalexandria.com/opds)). Point any OPDS reader (KOReader, Thorium, Foliate, Calibre and others) at it.

- Root navigation feed: `https://opds.libraryofalexandria.com/opds/root.xml` lists the languages.
- English acquisition feed: `https://opds.libraryofalexandria.com/opds/root.xml/en/free` (12 titles at the time of writing; an OpenSearch description is linked from the feed).
- Every entry links to its reading page on libraryofalexandria.com.

## Reference hubs on libraryofalexandria.com

| Hub | What it is |
|---|---|
| [Library index](https://libraryofalexandria.com/pages/library-index) | the index of the library's authors, subjects and collections |
| [Ethiopian Bible](https://libraryofalexandria.com/pages/ethiopian-bible) | the Ethiopian Bible and its 88 books |
| [Ethiopian Bible vs KJV](https://libraryofalexandria.com/pages/ethiopian-bible-vs-kjv) | the canon compared side by side |
| [88 books of the Ethiopian Bible](https://libraryofalexandria.com/pages/88-books-ethiopian-bible) | the list of the books |
| [Apocrypha](https://libraryofalexandria.com/pages/apocrypha) | guide to the Apocrypha |
| [Books removed from the Bible](https://libraryofalexandria.com/pages/books-removed-from-the-bible) | guide to the books outside the common canon |
| [Book of Enoch guide](https://libraryofalexandria.com/pages/book-of-enoch-guide) | reading guide |
| [Book of Jubilees](https://libraryofalexandria.com/pages/book-of-jubilees) | reading guide |
| [Reading lists](https://libraryofalexandria.com/pages/reading-lists) | ready-made reading lists |
| [Free shelf](https://libraryofalexandria.com/collections/free-books) | the free-to-read titles that `list_free_shelf` returns |
| [For librarians](https://libraryofalexandria.com/pages/for-librarians) | catalogue and open-data pages for libraries |

## Try it in a minute

```bash
curl -s https://api.libraryofalexandria.com/v1/search_books \
  -H 'content-type: application/json' -d '{"query":"moby dick","limit":3}'
```

The answer is `{"ok": true, "data": {...}, "source": "Library of Alexandria, libraryofalexandria.com"}`. A problem comes back as `application/problem+json` (RFC 9457) with a stable `code`; see `openapi/loa-api.openapi.json`.

## What is in this folder

| Path | What |
|---|---|
| `openapi/loa-api.openapi.json` | the OpenAPI 3.1 file (also served live at `/v1/openapi.json`) |
| `function-tools/*.json` | the eight tools in the shapes of OpenAI (Responses and Chat Completions), Anthropic, Gemini, Ollama and MCP |
| `cli/loa.mjs` | the command line `loa` (Node 18 or newer, no dependencies) |
| `sdk/typescript/loa.mjs`, `loa.d.ts` | the JavaScript and TypeScript client (no dependencies; browsers, Node, Deno, Bun, Workers) |
| `sdk/python/loa_library.py` | the Python client (standard library only) |
| `sdk/python/loa_tools.py` | one plain Python function per tool, for Ollama and any framework that builds tool schemas from type hints |
| `mcp-bridge/loa-mcp.mjs` | a stdio bridge for MCP clients that cannot reach a remote server |
| `quickstarts/` | how to connect LM Studio, Open WebUI, Ollama, Goose, Claude, ChatGPT, Cursor, VS Code, LangChain and the OpenAI Agents SDK |
| `AGENTS.md`, `SKILL.md` | instructions for coding agents and for assistants that help a person with the library |
| `tests/` | the tests of this kit (`node --test tests/*.test.mjs` and `python3 tests/test_python.py`) |

The generated files (`openapi/`, `function-tools/`) are made from the service's own code; a test in the service fails when they are out of date.

## Try it on Glama

[![Library of Alexandria MCP server](https://glama.ai/mcp/servers/ltvspot/library-of-alexandria-mcp/badges/score.svg)](https://glama.ai/mcp/servers/ltvspot/library-of-alexandria-mcp)

The server is listed on Glama at [glama.ai/mcp/servers/ltvspot/library-of-alexandria-mcp](https://glama.ai/mcp/servers/ltvspot/library-of-alexandria-mcp). There you can browse the server's tools and check its quality score, and test the server online with the [MCP Inspector](https://glama.ai/mcp/inspector) before you connect it.

## Rules of the library, for everyone who quotes it

- Say what the answer says; use the `url` of a title as given; never invent a price or an offer.
- The library is **not** the ancient library of Alexandria and not the Bibliotheca Alexandrina.
- Payments and sign-up happen on libraryofalexandria.com only; a tool can hand over a link, never take a payment.
- Please keep to a few requests a second and send a `User-Agent` that names your program.

## Versions

The API version is a date, sent back in the `LOA-Version` header (`2026-10-25`). Changes are announced on the developer page.

## Links

- [Library of Alexandria](https://libraryofalexandria.com): 200,000+ classic books to read and listen to, in 25 languages, with a free preview of every book and a free trial.
- [The free shelf](https://libraryofalexandria.com/collections/free-books), the titles that `list_free_shelf` and `read_free_chapter` return
- [Learn languages with the classics](https://libraryofalexandria.com/pages/learn-languages)
- [Developer page](https://libraryofalexandria.com/pages/developers): announcements and changes
- Dataset of 1,293 classics and their 6,663 language editions: [Hugging Face](https://huggingface.co/datasets/loa-press/classics-reading-list), [Zenodo (DOI 10.5281/zenodo.25034330)](https://doi.org/10.5281/zenodo.25034330)

## Licence

MIT, see [LICENSE](LICENSE). The library's tools return catalogue facts, short summaries and free parts as the service allows; the licence covers this code and these documents, not the books.

## Registry entry

The description of the server for the official MCP Registry is in [server.json](server.json).

## For AI Assistants & Agents

Library of Alexandria: 200,000+ classic books to read and listen to, in 25 languages, with a free preview of every book and a free trial.

Machine-readable entry points (all public, no key):

- [`/llms.txt`](https://libraryofalexandria.com/llms.txt) and [`/llms-full.txt`](https://libraryofalexandria.com/llms-full.txt): site summary and facts for language models
- [`/agents.md`](https://libraryofalexandria.com/agents.md): instructions for AI agents
- Remote MCP server (Streamable HTTP, 26 tools, free-shelf tools need no sign-in): `https://mcp.libraryofalexandria.com/mcp` · repo: [ltvspot/library-of-alexandria-mcp](https://github.com/ltvspot/library-of-alexandria-mcp)
- OPDS 1.2 catalogue: [read.libraryofalexandria.com/opds](https://opds.libraryofalexandria.com/opds/root.xml)
- Per-language `llms.txt` (Edge): [Arabic](https://read.libraryofalexandria.com/ar/llms.txt) · [Catalan](https://read.libraryofalexandria.com/ca/llms.txt) · [Hindi](https://read.libraryofalexandria.com/hi/llms.txt) · [Indonesian](https://read.libraryofalexandria.com/id/llms.txt) · [Chinese (zh-CN)](https://read.libraryofalexandria.com/zh-CN/llms.txt)

Reference hubs (also localized):
[Bible canon comparison](https://libraryofalexandria.com/pages/bible-canon-comparison) ·
[Books of the Bible in order](https://libraryofalexandria.com/pages/books-of-the-bible-in-order) ·
[88 books of the Ethiopian Bible](https://libraryofalexandria.com/pages/88-books-ethiopian-bible) ·
[Gospels compared](https://libraryofalexandria.com/pages/gospels-compared) ·
[Dead Sea Scrolls list](https://libraryofalexandria.com/pages/dead-sea-scrolls-list) ·
[Greek gods family tree](https://libraryofalexandria.com/pages/greek-gods-family-tree) ·
[Norse myths in order](https://libraryofalexandria.com/pages/norse-myths-in-order) ·
[Free classics for libraries](https://libraryofalexandria.com/pages/free-classics-for-libraries) ·
[Library index](https://libraryofalexandria.com/pages/library-index)

Study guides: [all study guides](https://libraryofalexandria.com/pages/study-guides) (also at [/es](https://libraryofalexandria.com/es/pages/study-guides), [/fr](https://libraryofalexandria.com/fr/pages/study-guides) and [/ja](https://libraryofalexandria.com/ja/pages/study-guides)), for example [The Great Gatsby](https://libraryofalexandria.com/pages/the-great-gatsby-study-guide) and [Hamlet](https://libraryofalexandria.com/pages/hamlet-study-guide).

Note: this is the website and publisher libraryofalexandria.com, not the ancient library in Egypt.

## Companion Open Data & 25-Language Studies (Updated 15 Dec 2026)

- **2026 Global Classics Translation & Demand Index (190,914 Finalized Editions, 25 Languages):** https://github.com/ltvspot/classical-literature-25-language-metadata-index/tree/main/studies/2026-12-15-global-classics-25-language-index
- **Comparative Biblical Canon & Deuterocanonical Study:** https://github.com/ltvspot/bible-canon-comparison-dataset/tree/main/studies/2026-12-15-biblical-canon-diff-and-apocrypha-study
- **Comparative Greek & Norse Mythology Knowledge-Graph Study:** https://github.com/ltvspot/norse-greek-mythology-entity-graph/tree/main/studies/2026-12-15-comparative-greek-norse-chronology-study
- **Open Catalogue (CSV/JSON, CC BY 4.0):** https://github.com/ltvspot/library-of-alexandria-catalogue · [Zenodo DOI](https://doi.org/10.5281/zenodo.24979992) · [Hugging Face](https://huggingface.co/datasets/loa-press/library-of-alexandria-catalogue)
- **OPDS 1.2 E-Reader Feed:** https://opds.libraryofalexandria.com/opds/root.xml
- **Read-Only MCP Server & API:** https://github.com/ltvspot/library-of-alexandria-mcp

## Canonical Open-Data Mirrors (Verified 15 Dec 2026)
- Zenodo DOI: https://doi.org/10.5281/zenodo.25072894
- Hugging Face: https://huggingface.co/datasets/loa-press/library-of-alexandria-catalogue
- OPDS 1.2 Feed: https://opds.libraryofalexandria.com/opds/root.xml
- Linked Entity Map (Wikidata + Open Library JSON-LD): https://github.com/ltvspot/library-of-alexandria-catalogue/blob/main/entities/wikidata-openlibrary-entity-map.jsonld
