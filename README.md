# TRUGS onboarding kit

TRUGS-AGENT teaches an AI coding assistant to write
its instructions in TRL and to check them with a tool rather than by eye. TRL is a
form of English cut down to a fixed vocabulary of 233 words, in which every sentence
compiles into a graph that a program can validate. The kit gives you the instruction
files to place in your project, a small installer that places them, a primer on the
language, eight worked examples and six short task guides.

Instructions for an agent are usually written as ordinary prose. Prose is easy to
write and hard to check: nothing warns you when a rule uses a word loosely, or when
it puts an obligation on something that cannot carry one. TRL allows only the words
in its vocabulary, each with exactly one meaning, and the `trug` command compiles
each sentence into a graph and checks that graph against the language's rules. Once
the kit is in a project, your assistant is told to write its instructions this way
and to validate each one.

The kit is for developers who work with an AI coding assistant and want it to use
TRUGS, and for anyone who wants a guided first look at TRUGS. It is published by
TRUGS LLC under the Apache License 2.0. One limit applies throughout: a valid graph
shows that an instruction is well formed, but it does not prove that an agent or a
program obeys it.

Here is what TRL looks like. These three sentences come from one of the examples and
set rules for an agent called `dev` that is shipping work:

```trl
AGENT dev SHALL_NOT MERGE ANY RESOURCE TO ENDPOINT main.
AGENT dev SHALL WRITE THE RECORD summary.
AGENT dev SHALL_NOT POST ANY CONFIDENTIAL DATA TO ENDPOINT repository.
```

In plain English: `dev` must not merge anything into `main`, must write a `summary`,
and must not post confidential data to the `repository`. The capitalised words come
from the vocabulary; the lowercase words are names you choose.

## The words you will meet

**TRUGS**, short for Traceable Recursive Universal Graph Specification, is a way of
storing information as a graph in JSON: typed nodes for things, named edges for the
relationships between them, and a hierarchy in which nodes contain other nodes. **A
TRUG** is one such graph, usually kept in a file whose name ends in `.trug.json`.

**TRL** is the TRUGS language, the sentence form of a graph. A valid sentence
*compiles* into a TRUG, and a TRUG compiled from a sentence *decompiles* back into a
sentence with the same structure, although layout and optional filler words may
change. The idea is to write and share instructions as sentences, and to compile them
whenever you want to inspect or validate their structure. Some pages of the
specification call the same language TRUG/L.

To **validate** a graph is to check it against the specification's core rules.
Nine structural rules always run, such as "every node identifier is unique" and
"every edge points at nodes that exist". Seven composition rules run when a graph
declares `core_v2.0.0`, as graphs compiled from TRL do; they include "only an actor
can carry an obligation". The released tools do not enforce every language rule,
as explained under Limits below. The **`trug`** command, from the trugs-tools package,
compiles, decompiles and validates.

## Where this kit fits

TRUGS work comes in four types. **Describe** builds graphs from existing sources, such
as web pages or a folder of files; TRUGS-WEB does this, and TRUGS-VIEWER displays the
results. **Instruct** states what must be done, as sentences that compile into graphs;
TRUGS-TOOLS compiles and checks those sentences, and this kit teaches agents to write
them. **Compute** represents calculations as graphs, as TRUGS-ACCOUNTING-CALCULATOR
does. **Govern** uses a graph to govern how work runs; TRUGS-RUNNER is its runner.

The kit has no compiler or validator of its own. It uses the published `trug`
command, and the install command below also installs trugs-web, because one example and
this repository's own file index use it. These are the public TRUGS repositories:

| Repository | What it is | How to get it |
|---|---|---|
| [TRUGS](https://github.com/TRUGS-LLC/TRUGS) | The specification: the graph format, the TRL language and its vocabulary, and the validation rules. | Read it on GitHub; there is nothing to install. |
| [TRUGS-TOOLS](https://github.com/TRUGS-LLC/TRUGS-TOOLS) | The `trug` command, which validates graphs and compiles TRL into graphs and back. This kit depends on it. | Python package trugs-tools 2.4.0; this kit accepts any version from 2.4.0 up to, but not including, 3. |
| [TRUGS-AGENT](https://github.com/TRUGS-LLC/TRUGS-AGENT) | This kit. | Python package trugs-agent 2.0.0. |
| [TRUGS-RUNNER](https://github.com/TRUGS-LLC/TRUGS-RUNNER) | The TRUGS runner. It records and checks an agent's work against a fixed graph that a person writes in advance, setting out the steps, the permissions and the evidence needed to move on. | Python package trugs-runner 0.1.1 from PyPI; its README shows how to run it. |
| [TRUGS-STORE](https://github.com/TRUGS-LLC/TRUGS-STORE) | Storage backends for TRUGS graphs. | Python package trugs-store 2.2.0. |
| [TRUGS-WEB](https://github.com/TRUGS-LLC/TRUGS-WEB) | Builds TRUGS graphs from web sources or local folders, so that their contents can be queried. | Python package trugs-web 2.1.0. Mapping a local folder works offline. |
| [TRUGS-ACCOUNTING-CALCULATOR](https://github.com/TRUGS-LLC/TRUGS-ACCOUNTING-CALCULATOR) | An accounting calculator in which every calculation is a TRUGS graph. It has its own compute vocabulary and compiler. | Build it with a Rust toolchain as its README describes; its Rust dependencies are included in the repository. |
| [TRUGS-VIEWER](https://github.com/TRUGS-LLC/TRUGS-VIEWER) | A demonstration that opens TRUGS graphs in a browser. It is not in active development. | Open https://trugs-llc.github.io/TRUGS-VIEWER/; nothing to install. |
| [TRUGS-SITE](https://github.com/TRUGS-LLC/TRUGS-SITE) | The source of the specification website, trugs.ai. | A static site: read `index.html`; there is no build step. |

Two more Instruct repositories, TRUGS-TRL and TRUGS-LAW, are planned, with no date. The [map](map/README.md) folder keeps a version of this list for
agents, written in TRL and also as a [compiled graph](map/published.trug.json). For
each repository it records its role, how to install it, the source revision this kit
was checked against, and a link to that repository's own instructions, which stay
there.

## Before you start

You need Python 3.11 or later with pip, and a terminal. A virtual environment keeps
these packages apart from the rest of your system; the steps below assume that the
environment you install into is active. To run the examples you also need git, and
the calculator example needs a Rust toolchain as well.

## Install

Install three packages from the Python Package Index: trugs-tools, which provides the
`trug` command; trugs-web, the folder and web mapping tool; and trugs-agent, the
installer for this kit. If your system calls Python `python3`, use that name instead.

```sh
python -m pip install --quiet "trugs-tools>=2.4.0,<3" trugs-web==2.1.0 trugs-agent==2.0.0
```
<!-- expect: {"status": 0, "stdout": ""} -->

With `--quiet`, a successful install has no standard output; pip may still print
notices or warnings on standard error. To confirm that
the installer is ready, ask it for its version:

```sh
trugs-agent --version
```
<!-- expect: {"status": 0, "stdout": "trugs-agent 2.0.0\n"} -->

You should see `trugs-agent 2.0.0`. The package has its own page on the
[Python Package Index](https://pypi.org/project/trugs-agent/2.0.0/).

## Try the installer in an empty folder

You can watch the installer work before it touches your own project. This command
creates an empty temporary folder, moves into it and installs the kit there:

```sh
cd "$(mktemp -d)" && trugs-agent install
```
<!-- expect: {"status": 0, "stdout": "Files to place:\n  AGENTS.md\n  CLAUDE.md\n  .cursor/rules/trugs-agent.mdc\n  .claude-plugin/plugin.json\nPASS: trugs-agent check\n"} -->

Before writing anything, the installer lists the four files it will place:
`AGENTS.md`, `CLAUDE.md`, `.cursor/rules/trugs-agent.mdc` and
`.claude-plugin/plugin.json`. It then writes and checks them, and ends with
`PASS: trugs-agent check`. Your terminal stays in the temporary folder, so you can
open the files and read what your assistant will read; `cd -` takes you back.

## Add the kit to your project

When you are ready, go to the top folder of your own project and run the installer
there. To name a different folder instead, use `trugs-agent install --project PATH`;
the folder must already exist.

```console
cd path/to/your-project
trugs-agent install
```

The four files carry the same instructions in different forms: two Markdown files
(`AGENTS.md` and `CLAUDE.md`), a Cursor rule with `alwaysApply: true`, and a Claude
plugin manifest whose description contains the instructions. Check which forms your
assistant reads; placing the files does not prove that an assistant loaded them. That text tells the assistant how to use the kit: read this README, read
the primer once, look words up in the vocabulary file that trugs-tools installs, write
each instruction as a TRL sentence and validate its graph, consult the repository map
when a question concerns another TRUGS repository, and re-read the map and this README when the
installed trugs-tools version changes. It also includes the full 233-word vocabulary
table.

**Existing files are replaced, not merged.** If any of the four files already exists,
the installer names it and asks you to type `yes`. Typing `yes` replaces the whole
file with the kit's version and keeps no backup, so first copy out any instructions
of your own from an existing `AGENTS.md` or `CLAUDE.md`. Any other answer stops the
installer before it writes anything. Run without a terminal, for example from a
script, it writes nothing if any of the files exists. It never writes through a
symbolic link.

After placing the files the installer checks them, and you can repeat the check at
any time by running `trugs-agent check` in the same folder. It prints
`PASS: trugs-agent check` when all is well. The check compiles a one-line test
sentence, validates the graph, turns it back into a sentence and compiles that again
to confirm that the structure is unchanged. It then compiles and validates every TRL
block in the four placed files and confirms that they use only words from the
vocabulary, so a placed file with an unknown word or an invalid instruction fails the
check. It tests the tools and the instructions, not how your assistant behaves.

Next, ask your assistant to read the installed `AGENTS.md` (or `CLAUDE.md`), and then
[PRIMER.md](PRIMER.md). The placed files do not contain copies of this README, the
primer or the map; they link to them on this repository's main branch. Your assistant
therefore needs to be able to read GitHub, and it will read the current version of
those pages, which may be newer than release 2.0.0.

## See a sentence become a graph

The worked examples live in this repository, not in the pip package. Clone it and
work from its top folder, with the same Python environment active:

```console
git clone https://github.com/TRUGS-LLC/TRUGS-AGENT
cd TRUGS-AGENT
```

The smallest example is a single sentence, stored in `examples/hello/hello.trl`. It
says that a party called `hello` validates:

```trl
PARTY hello VALIDATE.
```

Compile it into a graph:

```sh
trug trl compile examples/hello/hello.trl
```
<!-- expect: {"status": 0, "stdout": "{\n  \"name\": \"hello\",\n  \"version\": \"1.0.0\",\n  \"type\": \"PROJECT\",\n  \"dimension\": \"system\",\n  \"dimensions\": {\n    \"system\": {\n      \"description\": \"Compiled TRUG graph: hello\"\n    }\n  },\n  \"nodes\": [\n    {\n      \"id\": \"hello\",\n      \"type\": \"PARTY\",\n      \"properties\": {},\n      \"parent_id\": \"root\",\n      \"contains\": [],\n      \"metric_level\": \"DECI_PARTY\",\n      \"dimension\": \"system\"\n    },\n    {\n      \"id\": \"op-1\",\n      \"type\": \"TRANSFORM\",\n      \"properties\": {\n        \"operation\": \"VALIDATE\",\n        \"verb_subcategory\": \"obligate\"\n      },\n      \"parent_id\": \"root\",\n      \"contains\": [],\n      \"metric_level\": \"DECI_TRANSFORM\",\n      \"dimension\": \"system\"\n    },\n    {\n      \"id\": \"root\",\n      \"type\": \"PROJECT\",\n      \"properties\": {},\n      \"parent_id\": null,\n      \"contains\": [\n        \"hello\",\n        \"op-1\"\n      ],\n      \"metric_level\": \"BASE_PROJECT\",\n      \"dimension\": \"system\"\n    }\n  ],\n  \"edges\": [\n    {\n      \"from_id\": \"hello\",\n      \"to_id\": \"op-1\",\n      \"relation\": \"EXECUTES\",\n      \"properties\": {\n        \"np_shape\": {\n          \"noun_type\": \"PARTY\"\n        }\n      }\n    }\n  ],\n  \"capabilities\": {\n    \"vocabularies\": [\n      \"core_v2.0.0\"\n    ]\n  }\n}\n"} -->

The command prints the graph as JSON, identical to the stored file
`examples/hello/hello.trug.json`. The graph has three nodes: `hello`, of type
`PARTY`; `op-1`, an operation node whose operation is `VALIDATE`; and `root`, which
contains the other two. A single edge, `EXECUTES`, runs from `hello` to `op-1`. Every
node also records its parent, if it has one, and its level in the hierarchy, written
with a metric prefix: the root is at the `BASE` level, and its two children sit one
step below it, at `DECI`.

Now run the example's full check:

```sh
bash examples/hello/check.sh
```
<!-- expect: {"status": 0, "stdout": "PASS: hello\n"} -->

You should see `PASS: hello`. The check compiles the sentence and confirms that the
output matches the stored graph, validates the graph with `trug validate`, turns it
back into a sentence with `trug trl decompile`, compiles that sentence again and
confirms that the structure is unchanged. You can run those steps yourself:
`trug validate examples/hello/hello.trug.json` prints a line beginning with `VALID`
when the graph passes. The example scripts call `python`, which is one more reason to
keep your environment active.

When a sentence breaks a rule, the compiler refuses it and names the rule. The
sentence `PIPELINE bad SHALL VALIDATE.` is refused with `CONSTRAINT_REQUIRES_ACTOR`:
`SHALL` creates an obligation, only an actor such as `AGENT`, `PARTY` or `SERVICE`
can carry one, and a `PIPELINE` is a container, not an actor. The sentence
`AGENT repaired SHALL VALIDATE.` compiles. Running `python tools/lesson.py fix` tries
both sentences and prints `PASS: CONSTRAINT_REQUIRES_ACTOR fixed`. Write, compile,
validate, fix the named rule and repeat: that cycle is what the kit asks your
assistant to follow.

## What is in this repository

- [PRIMER.md](PRIMER.md) is the reference to read once after this page. It lists the
  vocabulary by part of speech, gives the grammar, shows which part of a sentence
  becomes which part of a graph, lists the sixteen
  validation rules and gives a checklist for writing a TRUG.
- [examples](examples/README.md) holds the eight worked examples described below.
  Each has a sentence, its compiled graph and a check script that prints a `PASS`
  line when the example still holds. Run them from the repository's top folder.
- [kit/skills](kit/skills/README.md) holds the six skills described below.
- [AGENTS.md](AGENTS.md) is the instruction file the installer places. It and its
  other forms are generated from [kit/source.md](kit/source.md).
- [installer](installer/README.md) is the source of the trugs-agent package.
- [map](map/README.md) is the repository map for agents.
- [eval](eval/README.md) holds a few fixed questions and tasks with their expected
  answers. They are for testing whether an agent given only this kit, on a fresh
  machine with only the published packages installed, answers correctly. The
  repository's checker confirms that each answer matches its cited source; it does
  not run an agent.
- [tools](tools/) holds the repository's checker and the scripts the examples call.
- [folder.trug.json](folder.trug.json) is an index of this repository's files and
  folders, itself a TRUG, generated by `trugs-web map` with hidden folders included.

### The examples

Each example also names a common mistake to avoid.

- [hello](examples/hello/README.md): the smallest sentence, compiled into a graph and
  back again. The mistake is assuming that a valid graph proves how a program behaves.
- [logic-graph](examples/logic-graph/README.md): how to describe a program, with graphs
  for its structure above the level of single files and TRL for the behaviour inside
  them. It includes a sentence about a service that authenticates a user and one about
  a librarian handling a request.
- [todo-app](examples/todo-app/README.md): a small Python to-do program whose functions
  carry TRL contracts. The check also runs the program and confirms that it rejects
  blank titles and unknown items.
- [refactor_a_program](examples/refactor_a_program/README.md): a refactoring
  obligation for an imagined billing module, compiled as a contract. It does not
  perform the refactor.
- [skill_refactor_safely](examples/skill_refactor_safely/README.md): rules for an
  agent changing code: validate the tests, never change a public interface, never
  merge into `main`.
- [skill_ship_safely](examples/skill_ship_safely/README.md): the three rules shown at
  the top of this page. It states restrictions and provides no publishing automation.
- [map-a-folder](examples/map-a-folder/README.md): uses `trugs-web map` to build one
  index graph of a sample folder, offline, so that an agent can read one index instead
  of every file.
- [calculator](examples/calculator/README.md): a guided tour of
  TRUGS-ACCOUNTING-CALCULATOR, whose accounting graphs use that repository's own
  compiler rather than the core TRL one. Its check builds the calculator, so it needs
  a local clone of that repository and a Rust toolchain. Set the shell variable
  `repositories` to the absolute path of the folder that contains the clone, as the
  example's README shows.

### The skills

A skill is a short guide to one task, in a file called `SKILL.md`: a name and a
one-line description at the top, then the task as a TRL sentence, a command to try
from the repository's top folder, and the output it should print. The installer does
not copy the skills into your project; the installed instructions tell your assistant
to read one when a task calls for it.

- [write-trl](kit/skills/write-trl/SKILL.md): start with the actor, the modal (`SHALL`,
  `MAY` or `SHALL_NOT`) and the verb, then name the things involved, looking words up in
  the installed vocabulary file.
- [validate](kit/skills/validate/SKILL.md): read the rule name and the exit status; a
  graph that passes validation does not prove a program correct.
- [compile-decompile](kit/skills/compile-decompile/SKILL.md): compile, validate,
  decompile, compile again and compare.
- [fix-by-rule](kit/skills/fix-by-rule/SKILL.md): what `CONSTRAINT_REQUIRES_ACTOR`
  means and how to fix it.
- [map-a-folder](kit/skills/map-a-folder/SKILL.md): read one generated index before
  opening every file.
- [run-calculator](kit/skills/run-calculator/SKILL.md): follow the calculator's own
  README; it has its own compiler and an offline Rust build.

## Limits

A valid graph shows that an instruction is well formed. It does not show that an
agent or a program obeys it, and the installer's check tests syntax and vocabulary,
not your assistant's behaviour. The examples state rules and contracts; they do not
carry them out.

The tools do not yet enforce every rule of the language. As the specification's
[grammar](https://github.com/TRUGS-LLC/TRUGS/blob/main/TRUGS_LANGUAGE/SPEC_grammar.md)
notes, trugs-tools 2.4.0 rejects an obligation placed on something that is not an
actor, and a pronoun that refers to nothing, but it compiles and validates sentences
that break the language's other composition rules. The specification calls this a
known gap in the tools.

The kit runs nothing in the background: the instruction to re-read the
map when trugs-tools changes is a reading rule, not a version monitor, and no memory
store is installed.

## Status and support

Version 2.0.0, released in October 2026, is the current release. It is a rebuild that
replaced the earlier installer, which was published as versions 1.0.0 and 1.1.0 on
the Python Package Index; version 1.2.0 was a repository release only. The older
releases receive no updates, and their files remain in the git history. See
[CHANGELOG.md](CHANGELOG.md).

Ask questions in [Discussions](https://github.com/TRUGS-LLC/TRUGS-AGENT/discussions),
and report bugs or request features in
[Issues](https://github.com/TRUGS-LLC/TRUGS-AGENT/issues). Report security problems
privately, as [SECURITY.md](SECURITY.md) describes. Never put credentials or personal
information in an example or a public report. The kit's onboarding page is at https://trugs.ai/onboard/.

To contribute, read [CONTRIBUTING.md](CONTRIBUTING.md), which also shows how to install
the kit from a checkout. The instruction files and PRIMER.md are generated, so edit
`kit/source.md` or `kit/primer.md.in` rather than the generated files. The repository's
checker, `tools/kit_check.py`, runs on every push and pull request. It re-runs the
commands in these guides that can run from the repository's own folder, compares
their output with what the text says you should see, and installs the kit into a
temporary project.

## For AI agents reading this page

If an installed `AGENTS.md`, `CLAUDE.md` or Cursor rule sent you here, read
[PRIMER.md](PRIMER.md) once next. Take words from the installed language file,
`trugs_tools/data/language.trug.json` in the trugs-tools package, rather than from a
memorised list. Write each instruction as a TRL sentence, compile it and validate the
graph; when validation names a rule, fix it and repeat. Read
[map/published.trl](map/published.trl) and every repository record it contains.
Consult it when a question concerns another TRUGS repository, and re-read this page and the map when the installed trugs-tools version
changes. Use an example or a skill when the task calls for one.

## Scope

This kit does not include self-modifying graphs or a development routine.

## Licence

TRUGS-AGENT is licensed under the Apache License 2.0; see [LICENSE](LICENSE) and
[NOTICE](NOTICE). Copyright 2026 TRUGS LLC.
