# Stage 01 Structure Principles — Universal Build

2026-11-29

These principles apply to any repository, in any language, with any target tree. Nothing in them assumes a particular project, layout, layer set or vocabulary. Everything project-specific comes from the **project profile**.

Without these principles, stage 01's check can only confirm the disk matches the tree. It can't tell whether the tree itself is any good. Each principle has a rule and says who enforces it: Python, the LLM, or both. Python checks every rule it can, and the LLM judges the rest. Every rule ships as a universal default that a project profile can override.

## 0. The target tree

The target tree is an input, not a fixed design. Stage 01 accepts it in one of three ways:

- **Supplied:** the project profile names an existing tree file (any repo, any layout). Python checks it against these principles and reports every departure.
- **Derived:** no tree is supplied. Python builds the behaviour facts from the behaviour record, and the LLM proposes a tree from those facts and these principles. Python checks the proposal exactly like a supplied tree.
- **Existing repo:** the tree is read from a repository as it stands. Python checks it against these principles and lists what must change, for an existing codebase to be measured or restructured.

In every case the tree is held in one neutral format (path, kind, responsibility line, layer, owner), so the rest of the pipeline never depends on where the tree came from.

## What the project profile supplies to stage 01

| Input | What it is | Default when missing |
|---|---|---|
| Target tree | The folders and files of the design, in any of the three forms above | Derived |
| Glossary | The words names may use, with synonyms and meanings | Built from the tree's own names; synonyms flagged for review |
| Layers | The layer names and allowed import directions | One layer, no direction rules |
| Capability template | The internal layout every capability shares | Inferred from the most common capability layout |
| Naming convention | Case style, singular/plural, noun/verb rules | The language's standard convention |
| Limits | Depth, width and planned file size | Depth 5, width 12 files / 8 folders, 400 lines |
| Exempt zones | Places where vendor or version words are allowed | None |
| Language adapter | How names, packages and imports work in the target language | Detected from the repo |

## 1. Vocabulary

- **One word, one meaning.** Every folder and file name is built only from glossary words or the profile's approved generic words. **Python:** each part of a name must be in the glossary.
- **No synonyms.** Two names for one concept are refused. **Python:** checks the glossary's synonym list.
- **Banned catch-all names:** `utils`, `helpers`, `misc`, `common`, `manager`, `stuff`, `base`, `core`, unless the glossary defines them. **Python.**

## 2. Folders

- **A folder is a boundary, not a bucket.** Each folder is one capability or one layer, never a technical type spread across capabilities. **LLM** judges, **Python** flags folders named after a technical type at the top levels.
- **No empty or placeholder folders.** A folder exists only when it holds code or a contract. **Python.**
- **Depth limit** from the profile. **Python.**
- **Width limit** from the profile: a folder over the limit must be split. **Python.**
- **The same shape everywhere.** Every capability follows the profile's capability template and leaves out the parts it doesn't need. **Python** compares each capability against the template.

## 3. Files

- **One responsibility per file,** stated in one line without "and". **LLM** writes the line, **Python** refuses lines containing "and" or "or" and repeated lines.
- **Naming convention** from the profile: a noun for things and a verb for operations, with no layer or capability name repeated from the path (`<capability>/<part>/<capability>_<part>` → `<capability>/<part>/<thing>`). **Python.**
- **Size limit on the plan:** a file expected to grow past the profile's limit gets split now. **LLM** estimates from the behaviour facts it owns, **Python** flags files owning too many facts.
- **No logic in package entry files.** Files that only mark a package (for example `__init__.py`, `index.ts`, `mod.rs`) only re-export. **Python** at later stages, through the language adapter.

## 4. Ownership

- **Exactly one owner for every behaviour fact.** **Python.**
- **Exactly one owner for every stored table or record.** Other capabilities read it through the owner's contract. **Python.**
- **No shared write paths across capabilities.** **Python** at stage 03.

## 5. Public and internal

- **Each capability has one public surface,** named in the capability template. Everything else is internal and can't be imported from outside. **Python** at stage 03, but declared here.
- **Cross-capability links point only at public surfaces.** **Python.**

## 6. Layers

- **The layer list and allowed directions come from the profile.** A folder belongs to exactly one layer. **Python.**
- **Lower layers contain no business names.** The glossary marks which words are business words, and they may not appear in layers the profile marks as business-independent. **Python.**

## 7. Shared code

- **Rule of three:** code becomes shared only once three capabilities need it. Before that it stays in its owner. **LLM** proposes, **Python** counts.
- **Shared code holds no business logic.** **LLM.**

## 8. Growth (the scalability test)

- **Adding a capability means adding a folder and nothing else.** No central file has to change: registries are discovered at startup, not hand-edited. **Python** simulates adding a dummy capability and checks that nothing outside its folder changes.
- **Removing a capability means deleting a folder and nothing else.** **Python** simulates it.
- **No central list files** that every capability must edit, such as hand-kept route tables or one enum listing every module. **Python.**

## 9. Separation by kind

- **Tests sit apart from production code,** in a mirrored path. **Python.**
- **Generated files** go in their own marked location and are never hand-edited. **Python.**
- **Config, secrets, ops and deploy files** have fixed homes outside capability code, named in the profile. **Python.**
- **Docs:** one short README per capability, saying what it owns and what it doesn't. **Python** checks it exists, **LLM** writes it.

## 10. Stability

- **Names describe what something is, not how it's built today.** No vendor, version or temporary words (`new_`, `v2`, `legacy_`, `old_`, `temp`) in names, except inside the profile's exempt zones. **Python.**
- **Every departure from these rules is recorded** with a reason in the tree's decision log, never made silently. **Python** refuses departures that aren't recorded.

## Where they live

- These groups become the **structure principles** section of the universal build. Their settings live in each project's profile, never in the orchestrator.
- Stage 01's check then has three parts: the tree follows the principles, the disk matches the tree, and every behaviour fact has an owner.
- The growth test (8) is the one that proves the "scales without breaking" goal, so it should be blocking.

## Open calls

1. Size and width numbers: fixed defaults, or set per project?
2. Rule of three: strict or advisory?
