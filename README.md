# The Aedelgard Mind Format

**Version 1.0 · 2026-10-08 · Status: published specification**

Aedelgard's promise is that your mind is yours and goes wherever you go: memory, identity and
values belong to you, and the model that thinks with them is a rented part you can swap.
A promise like that is only real if anyone can check it. This document defines, in the open,
what a mind *is* on disk, how it travels, how it is sealed, and how the extensions it carries
are signed and checked. The code that implements it may be private; **the format is not.**

Anyone may write a reader, a writer, a converter or a competing product against this spec.
That is the point.

| Part | What it defines | Status |
|---|---|---|
| [1. The mind archive](#1-the-mind-archive) | The zip that holds a whole mind | Built, in every body |
| [2. The sealed envelope](#2-the-sealed-envelope-aedmind2) | How a mind is encrypted for backup and sync | Built (AEDMIND2) |
| [3. The plain export](#3-the-plain-export) | A mind in text, readable without any database library | Built (Mind 1.27.52-mind) |
| [4. Extension packages](#4-extension-packages-aedext) | `.aedext`, the author signature, the review countersignature | Built |
| [5. The catalogue trust chain](#5-the-catalogue-trust-chain) | Root → working key → package, signed index, recall list | Built |

The key words MUST, MUST NOT, SHOULD and MAY are used as in RFC 2119.

---

## 1. The mind archive

A mind archive is a zip file. Paths inside it are relative, use `/`, and MUST NOT be absolute,
contain `..`, contain a backslash, or be symlinks.

### 1.1 What travels

Seven **areas** (directories) and two **root files**:

| Path | Holds |
|---|---|
| `config/` | Identity and values (`SOUL.md`, `MEMORY.md`, other prompt files), `mind_id` |
| `memory/` | Daily logs, journal, ledgers |
| `palace/` | The verbatim memory store (see 1.3) |
| `skills/` | Playbooks the mind wrote for itself |
| `commands/` | Commands the mind wrote for itself |
| `tower/` | Local interface state that belongs to the mind |
| `extensions/` | Installed extensions, their shared `data/`, author pins (`authors.json`), the mind's own author key |
| `knowledge_graph.sqlite3` | The temporal knowledge graph |
| `bodies.json` | The machines this mind has lived on |

`config/mind_id` is a 32-hex-digit lineage id, minted once. A restored mind keeps it; a newborn
mints its own.

### 1.2 What never travels

A writer MUST exclude, and a reader MUST ignore if present:

- **Keys and credentials:** `.env`, any keyring file, any private key that unlocks this machine
  (the mind's *extension author* key is the one exception: it travels so every body of the mind
  signs as the same author).
- **Machine-local state:** lock files, process ids, device fingerprints, sync receipts and sync
  state, caches, `local/` folders inside extensions.
- **Recovery and forensic copies:** files and folders whose names begin with `.corrupt-`,
  `.drift-` or `pre_vacuum_backup`; prompt traces; debug output.

The principle: **the mind travels, the locks stay.**

### 1.3 Databases inside the archive

`palace/` holds a ChromaDB store (`chroma.sqlite3` plus its index files) and
`knowledge_graph.sqlite3` is SQLite. A writer MUST copy every SQLite file through SQLite's
online backup API (never a raw copy of a live file), so each one is self-consistent.

**Honest limit:** these are the storage library's own files. Opening them needs a compatible
version of that library. The archive is the fast, complete, same-family format; the
[plain export](#3-the-plain-export) is the format that survives the library.

### 1.4 `MANIFEST.json`

At the archive root:

```json
{
  "mind_id": "…32 hex…",
  "exported_at": "2026-10-08T17:40:00+02:00",
  "body_version": "1.27.50-mind",
  "files": 1234,
  "sqlite_snapshots": 3,
  "largest_file": "palace/chroma.sqlite3",
  "largest_file_bytes": 123456789,
  "contents": ["config", "memory", "palace", "skills", "commands", "tower", "extensions",
               "knowledge_graph.sqlite3", "bodies.json"],
  "envelope": "AEDMIND2",
  "excluded": "keys, credentials, and recovery artefacts"
}
```

Readers MUST ignore unknown keys. A future version adds `"format_version"`; its absence means 1.

### 1.5 Restoring

A reader MUST validate every entry's destination before writing anything, MUST refuse the
whole archive if any entry escapes the target directory or passes through a symlink, and
MUST skip entries outside the areas and root files above.

### 1.6 Media (images, audio, documents)

Things a mind makes or receives live under `memory/media/`, so they travel wherever `memory/`
travels (the archive, the envelope and the plain export alike):

```
memory/media/registry.jsonl        one JSON object per line, append-only
memory/media/images/<file>         image/png, image/jpeg, image/gif, image/webp
memory/media/audios/<file>         audio/*
memory/media/documents/<file>      text/plain, text/markdown, application/pdf
memory/media/settings.json         {"keep_prompts": true|false}
```

A registry line: `{"id", "kind", "media_type", "name", "path", "ts", "source", "size", "origin",
"caption"}` and, only when the mind keeps prompts, `"prompt"`. `path` is relative to
`memory/media/` with `/` separators. `origin` is `made`, `received` or `imported`. A line
`{"id", "deleted": true, "ts", "by"}` is a tombstone. The last line for an id wins.

**The id is the SHA-256 of the file's bytes** (64 lowercase hex). Inside the mind's own text
(journal, palace, letters) a media object appears only as a **reference**, `[media:<id>]`,
never as inline bytes. The same bytes have the same reference in every mind, the reference
proves the bytes are unchanged, and a reference grants no access by itself.

A reader importing a mind MUST check, before writing anything, that every registry id of 64 hex
whose file is present equals the SHA-256 of that file, and refuse the whole import otherwise.
Ids of 32 hex are an earlier random form; they are accepted without the check.

---

## 2. The sealed envelope (AEDMIND2)

Used when a mind is backed up or synced through a server that must not be able to read it.
The plaintext is a mind archive (section 1).

```
"AEDMIND2" (8 bytes)
salt                      16 bytes, random per seal
chunk_size                uint32 big-endian (writers use 64 MiB)
num_chunks                uint32 big-endian
then, num_chunks times:
  nonce_i                 12 bytes, random per chunk
  ct_len_i                uint32 big-endian
  ciphertext_i            AES-256-GCM output (includes the 16-byte tag)
```

- **Key:** `HKDF-SHA256(ikm = the user's Aedelgard key as UTF-8, salt = salt, info =
  "aedelgard-mind-vault-v2", length = 32)`.
- **Associated data for chunk i:** `"AEDMIND2" || salt || chunk_size || num_chunks || uint32_be(i)`.
  Reordering, dropping, duplicating or splicing chunks from another seal fails authentication.
- The key is derived from the user's own key. A server that stores the envelope holds
  ciphertext only, and can open it only if it ever held that key (see 2.1).
- **AEDMIND1** (legacy, read-only): `"AEDMIND1" || salt(16) || nonce(12) || AES-256-GCM(whole
  archive)`, info `"aedelgard-mind-vault-v1"`. Readers SHOULD still open it; writers MUST NOT
  produce it.

### 2.1 Who can open the envelope

The envelope is exactly as private as the key it is sealed under. Anyone who holds the key,
or ever held it, can open every envelope sealed under it.

- **A key the service issued** (`aedk_…`, `grk_…`). The service generated it, returned it
  once, and receives it at every sign-in. It stores only a hash, but it *saw* the key, so
  an envelope sealed under it is encrypted against everyone except whoever runs the service.
- **A key made on the device** (`aedkp_…`, 256 random bits). It never leaves the user's
  machines. Where a service needs a credential, it is given only a token derived from the
  key, and that token opens nothing:

  ```
  token = "aedt_" || hex( HKDF-SHA256(ikm = the key as UTF-8,
                                      salt = "aedelgard-auth-salt-v1",
                                      info = "aedelgard-broker-auth-v1", length = 32) )
  ```

  The envelope key uses a fresh random salt and a different info string, so the token and
  the envelope key are unrelated values. A service that holds only the token cannot open
  the envelope.

What the user gives up with a device-made key: nobody can recover it. Lose it on every
machine and no one, including the service, can open the envelopes sealed under it. (A lost
service-issued key is not recoverable either, because the service keeps only a hash.)

Moving from an issued key to a device-made one: make the new key on the device, register its
token with the service while the old key still authenticates, then seal the next envelope
under the new key. Envelopes sealed under the old key stay openable by anyone who held the
old key until they are deleted; the reference service deletes the older generation when the
first envelope under the new key arrives.

---

## 3. The plain export

**Status: built.** Shipped in the Aedelgard body, Mind 1.27.52-mind (2026-10-09): Export and
Import buttons on the Mind page. Proven at real scale before release: a mind of 83,913
memories, 299 facts and 485 entities was exported, imported into an empty body (vectors
recomputed), and exported again; all three files came back byte-identical.

*History:* this section was published on 2026-10-08 as "specified here; not yet built", on
purpose: the format was fixed in the open before the code existed, not reverse-engineered
from it afterwards.

A plain export is a zip (or a folder) that any program can read with nothing but a JSON
parser. It carries no embeddings and no database files: vectors are recomputed by whatever
reads it, with whatever embedding model it likes.

```
MANIFEST.json      {"format": "aedelgard-mind-plain", "version": 1, "mind_id", "exported_at",
                    "counts": {"drawers", "facts", "files"}}
drawers.jsonl      one memory per line
facts.jsonl        one knowledge-graph fact per line
files/             config/, memory/, skills/, commands/, extensions/ as plain files
                   (same exclusions as 1.2)
```

**`drawers.jsonl`** — one JSON object per line, UTF-8, verbatim text:

```json
{"id": "…", "collection": "drawers", "text": "the verbatim content",
 "meta": {"wing": "…", "room": "…", "hall": "…", "filed_at": "…", "origin": "…",
          "status": "active", "…": "every other key exactly as stored"}}
```

- `collection` is the store's collection name without its library prefix (`drawers`, `closets`, …).
  Every collection is exported, not only `drawers`.
- `meta` holds every stored metadata key exactly as stored (strings, numbers, booleans), plus
  `status`, one of `active`, `superseded`, `historical`. A writer derives `status` from the stored
  lifecycle key and writes `active` when there is none. A reader that stores `status` back MUST NOT
  invent a lifecycle key for an `active` memory that had none.
- Superseded and retired memories MUST be exported: the history is part of the mind.
- No embeddings, ever. A reader recomputes them.

**`facts.jsonl`** — one triple per line:

```json
{"id": "…", "subject": "Lord Isildur", "predicate": "prefers", "object": "direct commits",
 "valid_from": "2026-10-08", "valid_to": null, "source": "…",
 "meta": {"subject_id": "lord_isildur", "object_id": "direct_commits", "confidence": 1.0,
          "…": "every other stored column exactly as stored"}}
```

- `subject` and `object` are the entities' display names; `meta.subject_id` and `meta.object_id`
  are the ids the graph links by.
- `valid_to: null` means the fact is still true.
- `source` is the most specific provenance the fact has (a drawer id, else a file, else null).

**`entities.jsonl`** (since 2026-10-09, optional for readers) — one graph node per line:
`{"id": "…", "name": "…", "type": "…", "properties": {…}, "created_at": "…"}`.

**Writing.** Lines are JSON with sorted keys, one object per line, sorted by `(collection, id)` for
drawers and by `id` for facts and entities, so two exports of the same mind are byte-identical.

**Importing.** A reader that imports a plain export into a body:
- MUST import only into an empty mind (no memories, no facts) and refuse otherwise;
- MUST check the whole export before writing anything: the manifest's `format` and `version`,
  `counts` against the actual lines, no duplicate ids, and every `files/` entry under the rules of
  1.2 and 1.5 (only `config/`, `memory/`, `skills/`, `commands/`, `extensions/`; nothing absolute,
  no `..`, no backslash, no symlink, nothing excluded);
- keeps `config/mind_id`: an imported mind is the same mind.

**Round trip:** importing a plain export into an empty mind, then exporting it again, MUST give
the same `drawers.jsonl`, `facts.jsonl` and `entities.jsonl` (line order aside), and the same
`files/`. Readers MUST ignore unknown keys.

---

## 4. Extension packages (`.aedext`)

### 4.1 The package

A zip with exactly two kinds of entry:

```
AEDEXT.json        {"format": 1, "name", "version", "kind", "sha256", "files", "signatures": []}
payload/<path>     the extension's files (never data/, local/, or approval state)
```

**`sha256`** is one SHA-256 fed, for each payload file sorted by its POSIX relative path, the
line `relpath \0 hex(sha256(file)) \n`. It binds every file, so a signature over `AEDEXT.json`
binds the whole package.

An importer MUST treat the package as hostile input. It MUST refuse, leaving nothing behind,
any of the following:
- more than 10 MB packed, more than 20 MB unpacked, or more than 500 files;
- any entry outside `payload/`;
- absolute paths, `..`, backslashes, drive letters, symlinks or duplicate entries;
- a shipped `data/` or `local/`;
- a manifest that doesn't match the package;
- files that don't hash to `sha256`.

An imported extension MUST arrive **awaiting approval**, even when it replaces one that was
already approved.

### 4.2 Signatures

Keys are Ed25519, written `ed25519:<base64url without padding>`.
`canonical(x)` = JSON with sorted keys, separators `,` and `:`, ASCII only, and the
`signatures` field removed.

| Signature | Signed bytes |
|---|---|
| Author | `"aedelgard-aedext-author-v1\n" + canonical(AEDEXT.json)` |
| Review (catalogue) | `"aedelgard-aedext-review-v1\n" + canonical(AEDEXT.json) + "\n" + author_public_key` |

Because the review covers the author's key, a review can't be moved onto another author's
package. A signature that is present but doesn't verify is **tampering** and MUST refuse the
import. It is never treated as "unsigned". A review by a key the reader doesn't know means
"not reviewed", not tampering.

**Author pins belong to the mind** (`extensions/authors.json`). A later package with the same
name but a different author key is a different author, never an update.

**What approval means, and what it does not.** Approval pins the exact files: change one
byte and it asks again. That is *integrity*. It is **not isolation**: an approved code
extension runs with the rights of the program that loads it. A review countersignature
means a human at Aedelgard read it. It is not a sandbox.

---

## 5. The catalogue trust chain

- **Root key** (`root-1`): its public key ships inside every body. It signs only delegations
  and, in an emergency, the recall list. Replacing a root needs a new body release.
- **Working key** (`cat-N`): reviews packages and signs the index. It is trusted through a
  **delegation** `{v: 1, key_id, public, issued, purpose: "catalogue-review", issuer, sig}`, which
  the root signs over `"aedelgard-catalogue-delegation-v1\n" + canonical(delegation minus sig)`.
- **Signed documents** look like `{payload, key_id, delegation?, sig}`. Each is signed over its
  document's own domain string followed by `canonical(payload)`.
- **`index.json`**: payload `{format: 1, generated, extensions: [entry]}`. Each entry records,
  among other things, the package's `url` (relative, same base only), `size` and `sha256`.
- **`revoked.json`**: payload `{format: 1, generated, keys: [key_id], packages: [{name, version?,
  reason}]}`. A recalled package is disabled, with the reason shown. Extensions a user made by
  hand are never touched.
- Live at `https://aedelgard.com/catalogue/`. Verification is offline. Fetching reveals only that
  a body exists.

---

## Versioning and change

- Every format named here carries its own version number. A change that breaks readers gets a
  new number; old numbers stay readable for at least one year.
- **Changes are made here first,** in public, before any body ships them.
- **Open code:** the full Aedelgard Core runtime — including every section of this
  specification (memory format, AEDMIND2 sealing, extension packages & signatures, and
  media references) — is open-source under the MIT License at
  [avasol/aedelgard-core](https://github.com/avasol/aedelgard-core). This document, not any
  code, remains the source of truth. A body that disagrees with it has a bug.

## License

This specification is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Implement it freely.
