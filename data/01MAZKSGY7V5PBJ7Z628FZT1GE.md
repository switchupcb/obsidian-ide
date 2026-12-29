# Obsidian Integrated Development Environment (IDE)

Obsidian Integrated Development Environment (IDE) is a Projectional Editor for any device (desktop/mobile).

Use Obsidian's native `[[wikilink]]` symbols instead of 
1. hardcoding file paths, variable names, and constants by hand.
2. refactoring file paths, variable names, and constants by hand.

## How It Works

| Folder             | Role                     | What is it?                                                                                        | Function                                                                                                                                 |
| ------------------ | ------------------------ | -------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **`/id`**          | **Symbol Table**         | Files with **filenames** which function as renameable identifiers (e.g., `ulid.md`, `ENCODING.md`). | Renaming an `id` file updates every reference in the vault.                                                                              |
| **`/data`**        | **Source Code**          | Files containing code or other data chunks.                                                        | Code using references to `id` instead of hardcoding strings or variables.                                                                |
| **`/pointer`**     | **Source Code Metadata** | Files pointing to `/data` chunks.                                                                  | Define file properties (e.g., descriptions, `/data` code output destinations) used in the synchronization code or by other applications. |
| **`/_templater`**  | **Compiler**             | Compiled, runnable Templater scripts generated automatically by the sync engine.                   | Compile code from `data` using `1`.<br><br>Use compiled vault functions to make editing easier.                                          |
| **`/collections`** | **File Viewer**          | Collections are **Obsidian Bases** which contain multiple views of the file system.                | View and manage files without the OS file system.                                                                                        |

You can view the git commit history to understand how a human develops the concept up to the current version.
1. A computer with an operating system installs [Obsidian](https://obsidian.md).
2. `0.md` is defined as a `root` file with constant definitions used by code.
3. `/_templater/1.md` is a [Templater](https://silentvoid13.github.io/Templater/introduction.html) script — containing JavaScript code — which functions as a synchronization engine for code using `id` references.
4. `/pointer/1.md` points to `/data/1.md` 
	- which contains code 
		- using references to `id` files representing
			- file paths \[e.g., `0.md`\]
			- frontmatter keys and values \[e.g., `path-id`, `frontmatter-key-path-sync-templater`, `path-sync-templater`\]
			- constant variable names 
			- and 
			- other strings \[e.g., `SYNC`, `files`\].
5. `/_templater/1.md` is executed and parses (`/pointer/1.md`, `/data/1.md`) to generate an updated version of `/_templater/1.md`.
6. `2.md` pointer, data code, and ids (e.g., `ulid`, `ENCODING`) are defined.
7. `/_templater/1.md` is executed and parses `2.md` pointer, data code, and ids to generate `/_templater/ulid.md`.
8. `/_templater/ulid.md` generates a [ULID](https://github.com/ulid/spec) 
	- `[[ulid-01M...]]` pointer
	- `[[ulid-01M...]]` data
	- and
	- ids are created by a human.
9. `/_templater/1.md` is executed and `all.base` is created.
	1. Humans are able to view pointers, data, ids, and compiled code sorted by filename in Obsidian.

## History

### Why does this software exist?

The author creates this software as an idea 
- based on the philosophy that 
	- software isn't final 
		- because your understanding of the universe is not perfect.

---

This software stops a human from wasting time refactoring code (e.g., text constants, file paths, file names, strings).

#### Case 1: Standard Refactor

Your standard refactor requires a human to waste time renaming text constants.

Regex and AST functions are used to speed this process up, but this process is prone to error.

Using this software eliminates the time required to refactor by providing the tool for one-click manual updates or programmatic updates to text constants in code defined by any programming language.

**Here is an example.**

1) Suppose you want to rename the `/pointer` folder in this software to `/pointers` using this software.
	- You right-click and rename `pointer` to `pointers` and run `/_templater/1.md`, which updates the text constant in every `/data` script.
	- Alternatively, you write a program which finds all references to `[[pointer]]` and updates these references in every `/data` script.

2) Suppose you want to rename the `/pointer` folder in this software to `/pointers` without this software.
	- You visit every script referencing `/pointer` and update it by hand.
	- Alternatively, you create a script which uses regex or an AST to update every `pointer` reference to `/pointers`. However, this solution assumes every `pointer` reference (or every reference defined with certain conditions in the AST) uses `pointer` as a reference to the `/pointer` folder.

#### Case 2: Dynamic Configuration

Software using dynamic configuration evaluates the configuration during runtime, which wastes time compared to compiled code.

There exist examples where 
- the time lost during code execution which uses reflection to dynamically read a configuration file
- is less than
- the time lost to maintain software which statically resolves configuration constants before or at compilation.

There are also examples where the alternative comparison is true.

#### Case 3: Artificial Intelligence Agent Interaction

A human interaction with an agent (i.e. `artificial intelligence based on compression`) results in
- the human wasting time when
	- the agent generates code for the human
		- without prior knowledge of the human's text constants.

The code the agent generates contains constants which must be updated in an agent's context or edited by the human every time the agent updates code.

The agent cannot use the human's text constants when
- the agent generates code containing new features for the human 
	- because the human has not yet created any text constants for the new features.

**Here is an example.**

Suppose the agent generates code in the format parsed by this IDE's synchronization script.
- The human resolves text constants using the methods from Case 1.1.

Suppose the agent generates code in a standard code format.
- The human resolves text constants using the methods from Case 1.2.

Suppose the human tells the agent to use dynamic configuration.
- The human does not need to resolve text constants until the configuration changes.
	- So, dynamic configuration must be configured for every operation to reduce time wasted
		- during refactor 
		- or 
		- during runtime.

So, over time, the human either
- creates a system which does not let the agent mutate their static constants during code addition, modification, or deletion.
- creates a system where every text constant is dynamically resolved until the project architecture is final.

The author creates this software as an idea 
- based on the philosophy that 
	- software isn't final 
		- because your understanding of the universe is not perfect.
