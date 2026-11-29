# Stage 01 Structure Principles — Universal Build

2026-11-29

Without these principles, stage 01's check can only confirm the disk matches the tree. It can't tell whether the tree itself is any good. Each principle has a rule and says who enforces it: Python, the LLM, or both. Python checks every rule it can, and the LLM judges the rest. Every rule ships as a universal default that a project profile can override.

## 1. Vocabulary

- **One word, one meaning.** The project keeps a glossary, and every folder and file name is built only from glossary words or approved generic words such as `models`, `store`, `tests`. **Python:** each part of a name must be in the glossary.
- **No synonyms.** Two names for one concept are refused, for example `client` and `customer` both meaning the same thing. **Python:** checks the glossary's synonym list.
- **Banned catch-all names:** `utils`, `helpers`, `misc`, `common`, `manager`, `stuff`, `base`, `core` (unless defined in the glossary). **Python.**

## 2. Folders

- **A folder is a boundary, not a bucket.** Each folder is one capability or one layer, never a technical type spread across capabilities. **LLM** judges, **Python** flags folders named after a technical type at the top levels.
- **No empty or placeholder folders.** A folder exists only when it holds code or a contract. **Python.**
- **Depth limit** (default 5 below the root). **Python.**
- **Width limit:** a folder with more than about 12 files or 8 subfolders must be split. **Python.**
- **The same shape everywhere.** Every capability uses the same internal layout, for example `contracts/`, `models/`, `store/`, `services/`, `integration/`, `tests/`, and leaves out the parts it doesn't need. **Python** compares each capability against the template.

## 3. Files

- **One responsibility per file,** stated in one line without "and". **LLM** writes the line, **Python** refuses lines containing "and" or "or" and repeated lines.
- **Naming convention:** `snake_case` (or the language's convention), a noun for things and a verb for operations, with no layer or capability name repeated from the path (`crm/store/crm_store.py` → `crm/store/accounts.py`). **Python.**
- **Size limit on the plan:** a file expected to grow past about 400 lines gets split now. **LLM** estimates from the behaviour facts it owns, **Python** flags files owning too many facts.
- **No `__init__` logic.** Package files only re-export. **Python** at later stages.

## 4. Ownership

- **Exactly one owner for every behaviour fact.** **Python.**
- **Exactly one owner for every stored table or record.** Other capabilities read it through the owner's contract. **Python.**
- **No shared write paths across capabilities.** **Python** at stage 03.

## 5. Public and internal

- **Each capability has one public surface** (`contracts/`). Everything else is internal and can't be imported from outside. **Python** at stage 03, but declared here.
- **Cross-capability links point only at `contracts/`.** **Python.**

## 6. Layers

- **The layer list and allowed directions are declared up front,** for example platform → modules → surfaces. A folder belongs to exactly one layer. **Python.**
- **The platform layer contains no business names.** **Python** checks the glossary's business words.

## 7. Shared code

- **Rule of three:** code becomes shared only once three capabilities need it. Before that it stays in its owner. **LLM** proposes, **Python** counts.
- **Shared code holds no business logic.** **LLM.**

## 8. Growth (the scalability test)

- **Adding a capability means adding a folder and nothing else.** No central file has to change: registries are discovered at startup, not hand-edited. **Python** simulates adding a dummy capability and checks that nothing outside its folder changes.
- **Removing a capability means deleting a folder and nothing else.** **Python** simulates it.
- **No central list files** that every capability must edit (route tables, big enums of all modules). **Python.**

## 9. Separation by kind

- **Tests sit apart from production code,** in a mirrored path. **Python.**
- **Generated files** (maps, clients, migrations output) go in their own marked location and are never hand-edited. **Python.**
- **Config, secrets, ops and deploy files** have fixed homes outside capability code. **Python.**
- **Docs:** one short README per capability, saying what it owns and what it doesn't. **Python** checks it exists, **LLM** writes it.

## 10. Stability

- **Names describe what something is, not how it's built today.** No vendor, version or temporary words (`new_`, `v2`, `legacy_`, `temp`) in names, except under `connectors/<vendor>/`. **Python.**
- **Every departure from these rules is recorded** with a reason in the tree's decision log, never made silently. **Python** refuses departures that aren't recorded.

## Where they live

- These ten groups become the **structure principles** section of the project profile.
- Stage 01's check then has three parts: the tree follows the principles, the disk matches the tree, and every behaviour fact has an owner.
- The growth test (8) is the one that proves the "scales without breaking" goal, so it should be blocking.

## Open calls

1. Size and width numbers: fixed defaults, or set per project?
2. Rule of three: strict or advisory?
