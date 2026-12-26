# Plan for the first version of Semantic search

Nothing below is implemented yet. The plan targets plugin API 1, so it uses only
what the [plugin SDK](https://github.com/denote-io/denote-plugin-sdk) offers
today: commands without arguments, a plain-text sidebar view, note events that
carry a path without content, reads and writes of existing notes while a command
runs, HTTPS requests to declared hosts, and declared executables.

"Current note" means the note opened or edited last, tracked as in
[denote-templates](https://github.com/denote-io/denote-templates/blob/main/src/currentNote.ts).
Command titles read `Semantic search: <action>`, and results go to the sidebar view.
Whatever turns out to be impossible is dropped and listed in the README with the
host capability it needs. Tests use invented data.

## Specification

Be honest in the guide: no neural model can ship in a plugin or be downloaded
(responses are UTF-8 text up to 5 MiB). The local index blends BM25 over
stemmed words (light English stemmer, stop words) with cosine similarity over
hashed character n-gram vectors (256 dimensions, signed feature hashing,
normalised, int8), so related wording and typos still match.

Optional real embeddings from an OpenAI-compatible endpoint the user runs
(for example Ollama `/v1/embeddings`) over HTTPS on their tailnet: settings
`embeddingEndpoint` (must be `https://<name>.ts.net...`), `embeddingModel`,
`embeddingApiKey` (sensitive, optional). When set, indexing also requests an
embedding per note (first 4,000 characters, at most 16 inputs per request),
reduces it to 256 dimensions with a fixed seeded random projection, and
stores it as int8. Search then blends embedding cosine (0.6) with BM25 (0.4).
A failed request falls back to the local vectors with a notice.

Commands: index the open notes; index the notes linked from the current note
(same link resolution as Database, at most 200); forget the index; find notes
related to the current note; search for the text on the clipboard; copy the
results as links. Results: top 10 with path, score, and the best snippet of
about 160 characters.
Storage: at most 1.2 KiB per note (path, title, top 40 weighted terms, vector
as base64, length), shards as in Database, at most 1,200 notes.
Permissions: commands, sidebar, note-events, workspace-read, clipboard-read,
clipboard-write, network (`*.ts.net`).
Not yet possible: built-in neural embeddings, indexing the vault in the
background, a search box (the query comes from the clipboard or the current
note), highlighting matches in the opened note.
