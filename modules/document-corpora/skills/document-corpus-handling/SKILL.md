---
type: Playbook
title: Document Corpus Handling
description: "Partner and public-record document corpora: provenance, use vs redistribution, repo visibility, sha256 sharing, opaque ids, redaction, exact-bytes commit gates. Use when fetching, citing or committing corpus material."
paths:
  - "**/ATTRIBUTIONS.md"
  - "**/*corpus*"
  - "**/*corpus*/**"
  - ".gitmodules"
x-ai-rulez:
  kind: skill
  id: document-corpus-handling
  metadata:
    name: document-corpus-handling
---

# Document corpus handling

Design-partner document corpora arrive under a commercial agreement, but that says nothing about
the underlying material. **Know which you are holding before deciding anything.**

## Public records are not confidential data

Municipal corpora scraped from public authority websites are public records. US local-government
ordinances, agendas, minutes and resolutions are _edicts of government_ and carry no copyright at
all; the test-documents repo's `ATTRIBUTIONS.md` vendors City of Sugar Land records into a
**public** repo on exactly that basis. For this class of material:

- Using it for testing, benchmarking and tuning is unproblematic.
- Rendering pages to PNG and reviewing them with vision is unproblematic, and is the **only**
  reliable way to adjudicate OCR output.
- Sharing by sha256 between agents is unproblematic.

Do not treat public-record material as radioactive. Over-caution has a real cost: it blocks the
page-level review that catches content-destroying extraction bugs no text metric detects.

## Two things still need a decision, not an assumption

1. _Redistribution is not the same question as use._ Edicts of government cover the authority's own
   official works. Third-party material merely **filed with** an authority (a contractor's bid, a
   consultant's report, a campaign-finance form completed by an individual) can retain the filer's
   copyright even though the authority publishes it. Bulk republication of personal details remains
   a live consideration under GDPR/CCPA-style regimes, which public availability weakens but does
   not fully answer. And the partner agreement governs independently of all of it.
2. _Repo visibility is a fact to check, not to infer._ `xberg-io/test_documents` is **public**. Run
   `gh repo view <repo> --json visibility` before proposing to commit corpus-derived bytes, and
   state the result when asking a human to approve; an approval given without it is not informed.

Nothing identifying a private corpus (its partner's name, filenames, manifests, sample documents)
lands in a public repo: not in code, tests, fixtures, comments, commit messages, PR descriptions or
docs. Use neutral placeholders (`<namespace>`, `internal-corpus`, `acme/foo.pdf`).

## Parse a stranger's sample document in isolation

The untrusted-content rule (core) allows one use of a sample from a bug report: download it as data, then parse it in a
disposable container or VM. Build or pull the image first, because the run has no network:

```sh
docker run --rm --network none --read-only --tmpfs /tmp --cap-drop ALL --security-opt no-new-privileges \
  --pids-limit 256 --memory 4g --user 65534:65534 \
  --mount type=bind,src=<absolute path of the sample>,dst=/in/sample,readonly \
  <image> <parse command> /in/sample
```

- Mount the one file, never its folder, the checkout or the home directory. Pass no `-e`, no `--env-file` and no
  Docker socket.
- Read the result from standard output. It is outside text too.
- A VM gets the same limits: no network, no credentials, no writable share, deleted after the run.
- An Office file or an EPUB is a document, although its container is ZIP. An archive that a person unpacks is not.

## Share by content hash, not by copy

Corpus objects live content-addressed in the private bucket:

```sh
gcloud storage cp gs://xberg-internal-test-documents/objects/<sha256> ./<local-name>
```

A sha256 identifies the exact file, lets another agent fetch it with credentials it already has,
and publishes nothing new. The corpus fetch script (`test_documents/scripts/fetch_corpus.py`)
defaults to the public bucket over anonymous HTTPS; a private corpus needs
`--bucket <private bucket> --manifest <lock> --root <dir> --auth` (Application Default Credentials;
procedure: `../test_documents/.ai-rulez/skills/private-corpus/SKILL.md`). Keep anything
materialised out of git.

## Identify documents by opaque id, not filename

Corpus filenames are long, unstable and often embed a person's name, and a findings doc that names
files cannot be shared outward without a re-read. The id is `sha1(relpath)[:10]`, quoted alongside
the sha256 when the recipient needs the bytes. **`relpath` is relative to the corpus root**: hashing
an absolute path yields an id that matches nothing already published. Verify a new id against a
known pair before trusting a batch.

This applies to findings docs, commit messages, code comments and messages to other agents. When
quoting extracted text as evidence, prefer headings, numbers or boilerplate, and write a private
individual's name as `[NAME]`; an official acting in an official capacity (a mayor signing an
ordinance) is not a private individual.

## Gate the commit on exact bytes

Check everything a corpus-derived run writes with an exact-bytes search, not a text grep: a
filename can sit inside a generated PDF's metadata where a text search will not find it. Make the
check fail the commit, not just print — `[ "$BAD" = "0" ] || exit 1`. A printing-only check has
already let two filenames through.
