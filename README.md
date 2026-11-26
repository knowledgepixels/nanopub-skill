# nanopub-skill

An [Agent Skill](https://agentskills.io) for working with
[nanopublications](https://nanopub.net): creating, signing, publishing,
querying, superseding and retracting nanopubs, plus the assertion templates,
query templates, resource views and Spaces that make up the
[Nanodash](https://nanodash.knowledgepixels.com) ecosystem.

The skill follows the open Agent Skills format, so it is not tied to one
vendor. It works with any agent that supports the format, including Claude
Code, OpenAI Codex, Gemini CLI, Cursor, GitHub Copilot and
[many others](https://agentskills.io/clients). Its instructions are plain
prose and shell commands that call the `nanopub-java` CLI and public HTTP
endpoints, so no host-specific tools are required.

The skill itself is the single file [`SKILL.md`](SKILL.md). The rest of the
repository is reference material the skill points to: a local mirror of every
published assertion template, query template and resource view, and a few
helper scripts.

## What it does

The skill guides the agent through the full workflow:

- **Create** a nanopub from a description or an existing template, as a TriG
  file, with the right provenance and pubinfo (creator ORCID, timestamp,
  labels, `npx:introduces` / `npx:embeds`, nanopub types).
- **Validate and sign** it with the `nanopub-java` CLI and the user's key.
- **Publish** to the test server or the live network, only on explicit request,
  superseding the previous version on the same network and recording what went
  where.
- **Fetch, inspect and query** nanopubs through Nanopub Query and its
  grlc-style query API.
- **Supersede or retract** earlier versions with the right key and links.
- **Author ecosystem artifacts**: assertion templates, query templates,
  resource views (tabular, plain-paragraph, header, SVG, network, query-form
  views), view displays, Spaces, roles, memberships and nanopub indexes.
- **Set up a bot identity** with its own key pair and introduction nanopub.

The skill never publishes on its own. After signing and testing it stops and
waits for an explicit instruction, and then asks whether the target is the
test server or the live network.

## Installation

A skill is a directory named after the skill that contains `SKILL.md`. Clone
this repository and link it under your agent's skills directory as `nanopub`.
Linking the whole repository (not just `SKILL.md`) keeps the relative links to
the reference folders and scripts working.

Most hosts read the shared `.agents/skills/` location, so one link covers
several agents at once. User-level, available in every project:

```bash
git clone https://github.com/knowledgepixels/nanopub-skill.git
mkdir -p ~/.agents/skills
ln -s "$PWD/nanopub-skill" ~/.agents/skills/nanopub
```

Project-level, for one repository:

```bash
mkdir -p .agents/skills
ln -s /path/to/nanopub-skill .agents/skills/nanopub
```

Where an agent uses its own directory instead of or in addition to
`.agents/skills/`, link there:

| Agent | Project-level | User-level |
| --- | --- | --- |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| OpenAI Codex | `.agents/skills/` | `~/.agents/skills/` |
| Gemini CLI | `.agents/skills/` or `.gemini/skills/` | `~/.agents/skills/` or `~/.gemini/skills/` |
| Cursor | `.agents/skills/` or `.cursor/skills/` | `~/.agents/skills/` or `~/.cursor/skills/` |
| GitHub Copilot | `.agents/skills/`, `.github/skills/` or `.claude/skills/` | `~/.agents/skills/` or `~/.copilot/skills/` |

Check your agent's documentation for the current list. Working inside this
repository with Claude Code needs no setup: `.claude/skills/nanopub/SKILL.md`
is already a symlink to the root `SKILL.md`.

## Usage

Ask the agent to do something with nanopublications. Every host activates the
skill when a request matches its description. Claude Code additionally
exposes it as a slash command:

```
/nanopub https://w3id.org/np/RA...
/nanopub create a nanopub stating that malaria is transmitted by mosquitoes
/nanopub retract https://w3id.org/np/RA...
/nanopub make a resource view listing the members of a space
```

The agent reads `SKILL.md`, decides which action applies, writes the TriG file
under `tmp/`, validates and signs it, and reports back before anything is
published.

Two details in `SKILL.md` are Claude Code conveniences that other hosts
simply ignore: the `argument-hint` frontmatter key and the `$ARGUMENTS`
placeholder that receives the slash-command argument. The required
frontmatter (`name`, `description`) and the body follow the
[Agent Skills specification](https://agentskills.io/specification).

## Prerequisites

- **Java** runtime able to run the `nanopub-java` CLI. The current jars are
  built for JDK 23.
- **The nanopub CLI jar** (`nanopub-<version>-jar-with-dependencies.jar`).
  The skill downloads the latest release from Maven Central into
  `~/.nanopub/lib/` when it is missing, the same folder nanopub-java's
  installer uses, so one copy serves all projects.
- **A nanopub profile** in `~/.nanopub/`: `profile.yaml` with the user's
  `orcid_id` and an RSA key pair (`id_rsa`, `id_rsa.pub`), as set up by
  Nanodash or by `java -jar nanopub-*.jar mkkeys`. Never delete or alter these
  key files; they are needed to supersede or retract anything signed with them.
- **curl** for the download scripts and ad-hoc queries.
- **Python 3 with `rdflib`** for the two template scripts (`show-template.py`
  and `check-template-conformance.py`):

  ```bash
  pip install rdflib
  ```

## Repository layout

| Path | Contents |
| --- | --- |
| `SKILL.md` | The skill, in Agent Skills format: workflow, conventions, vocabulary, and known pitfalls. |
| `assertion-templates/` | Mirror of all published assertion template nanopubs, one TriG file each. |
| `queries/` | Mirror of all published query template nanopubs. |
| `resource-views/` | Mirror of all published resource view nanopubs. |
| `scripts/` | Download helpers and two template scripts (see below). |
| `.claude/skills/nanopub/` | Symlink making the skill active for Claude Code inside this repository. |
| `tmp/` | Scratch space for TriG files in progress. Gitignored. |

Files in the three mirror folders are named `<artifact-code>_<label>.trig`,
where the artifact code is the trusty URI suffix (`RA` plus 43 characters) and
the label is the nanopub's `rdfs:label` slugified.

## Keeping the mirrors in sync

The three download scripts fetch the current list of published artifacts from
Nanopub Query (through the generic `w3id.org/np/l/nanopub-query-1.1/` prefix, so
a single stale instance cannot empty the listing), download any nanopub not yet
present, and clean up local files that no longer belong:

```bash
bash scripts/download-assertion-templates.sh
bash scripts/download-queries.sh
bash scripts/download-resource-views.sh
```

They share one implementation, `scripts/lib/download-collection.sh`, and are
safe to re-run: existing files are skipped, and a second run of an unchanged
collection changes nothing.

A local file is deleted only in two cases:

- **Superseded.** Its artifact code is missing from the listing *and* the
  nanopub is confirmed superseded, invalidated or retracted in the `full`
  repository. A file that is merely absent from the listing is kept, with a
  warning: these listings have been incomplete more than once and have asked
  for live, latest-version nanopubs to be deleted.
- **Duplicate.** Another file holds the same nanopub under a stale name (an
  earlier truncated label, a hand-shortened name), so only the file named after
  the current label is kept.

Still review `git status` after a run: the deletions are checked, but the
listings decide what gets downloaded.

## Checking nanopubs

The checks are done by the nanopub CLI (nanopub-java 1.98.1 or later), with the
jar the skill downloads:

```bash
java -jar "$JAR" check-template <file.trig> [...]    # a nanopub vs. the templates it names
java -jar "$JAR" check --network <file.trig> [...]   # plus the checks against other nanopubs
```

`check-template` checks the assertion, the provenance and the publication info
each against the templates the nanopub names for it, and works for template
nanopubs too. `check --network` fails a new version that introduces a fresh
`sub:` IRI where the version it supersedes introduced another one, a template
link that names a template of the wrong kind, and a new version signed with
another key; it notes a `gen:governedBy` that has no effect. Both are described
under *Checking a nanopub against its templates and against the network* in
`SKILL.md`. Four Python scripts did these checks until November 2026
(`check-nanopub-conformance.py`, `supersede_check.py`,
`template_links_check.py`, `governance_check.py`); a project that still calls
them has to switch to the two commands.

Two scripts remain, both for templates:

```bash
python3 scripts/show-template.py <artifact-code>                 # a template's statements, author-friendly
python3 scripts/check-template-conformance.py <template.trig>    # a template vs. the current meta-template
```

`check-template-conformance.py` handles assertion, provenance and pubinfo
templates, each against the current version of its own meta-template, whatever
version the template itself names. `check-template` checks against the version
named, so run both on a template you edit.

## Contributing

`SKILL.md` is the source of truth. When upstream behaviour changes
(`nanopub-java`, Nanodash, Nanopub Query), document the new behaviour there,
noting the version it applies from, rather than in side files. Keep mirror
refreshes in their own commits so documentation changes stay reviewable.
