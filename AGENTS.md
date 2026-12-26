# Patine Initiative

System software that is open, free, memory-safe and independent: clean-room reimplementations of existing software, and original projects. In this file, "the original" is the software being reimplemented.

**Original projects** reimplement nothing, so the rules about the original don't apply to them: "Clean room", "Compatibility" and the credit to its authors. Everything else does. They exist only where nothing available is open, free, memory-safe and independent at once, and the README says what is missing.

General conventions (code, commits, names, tests, pull requests) are in [felipe-coletti/conventions](https://github.com/felipe-coletti/conventions). Read its `AGENTS.md` first. This file covers only what is specific to Patine; where the two disagree, this one wins.

## Clean room

- **Never read the original's implementation:** not its repository, forks, mirrors, patches or snippets, and not ports of it to other languages.
- **Allowed sources:** manuals, standards, published documentation, file format specifications, and the behavior observed by running the original.
- **Never read the original's headers while implementing.** They are source code too. The interface comes from the published documentation or, where that is not enough, from an interface specification.
- **Interface specification:** written by a person or session that does not implement the project. It may consult the public headers, never the implementation, and records only the facts compatibility requires: names, signatures, constant values and memory layout. It copies no comments, macros, inline code or ordering. It is committed to the repository before the code that depends on it.
- **Never reproduce the original from memory.** A model may have seen it during training, so never claim otherwise: say only that it was not consulted. If a piece of code is recognized as the original's, discard it and work again from the documented behavior.
- **On exposure, stop.** If the implementation or a header shows up in a search result, a file or the conversation, say so and don't write the part it covers. That part goes to a session that has not seen it.
- **Similarity review:** before the first release, a person or session that does not implement the project compares it with the original. It is the only one allowed to read the implementation, and it reports only which parts of the project are too close, without quoting or describing the original.
- **Record where behavior comes from:** when it is not obvious, a test or comment names the document or the observation behind it.

**Why:** a translation inherits the license of what it translates. Only independent work can be released under 0BSD.

## License

- Everything in the repository is under 0BSD, unless an asset states its own equally free terms.
- Never commit code, tests, fixtures or documentation from the original, even when its license allows it.
- A dependency that ends up in the distributed result must not require attribution (0BSD, MIT-0, Unlicense, CC0). The language's own standard library is the exception. Tools used only for development or tests may have other licenses.

## Courtesy above obligation

- The README credits the original and its authors, with a link, even though nothing requires it.
- The README states that the project is independent, and neither affiliated with nor endorsed by the original's maintainers.
- Never disparage the original or its authors.

## Compatibility

- The original's observable behavior is the specification: output, exit codes, error cases and, for a library, the ABI.
- Verify it by running both on the same input and comparing the results. The original is fetched at a pinned version when the tests run, and stays out of the repository.
- Fetch it as a prebuilt binary, without its source or headers, and never disassemble or decompile it. If there is no usable binary, build it only in CI, with logs and artifacts that expose none of its source.
- The original's own tests may be run as a black box, only in CI, reporting nothing but which ones pass or fail. They are never read while implementing, copied or adapted.
- Memory corruption, crashes and undefined behavior in the original are not reproduced.
- Every deliberate difference and unsupported feature is documented in the README and, where possible, covered by a test.

## Memory safety

- Use a memory-safe language. Rust is the default; another one needs a reason, written in the README.
- Unsafe code exists only where the boundary requires it, such as a C ABI or a system call. It stays in its own module, behind a safe interface.
- Every unsafe block says, in a comment, what makes it sound.
- Data from outside is untrusted: no input may crash the program or corrupt memory.
- A failure never unwinds across a language boundary. It becomes an error the caller can handle.
- Never claim safety for what the caller controls, such as the validity of a pointer passed in from C.

## Before calling it done

- The build, formatter, linter and tests pass, run with the real tools.
- The comparison with the original passes, or the differences are documented.
- The report says what was not checked, and whether any of the original's source, headers included, was seen in the session. It names the model used.

<!-- Specific to this repository: fill in when creating a project from the template, then remove this comment.

## This project

- **Original:** name, link and the version compared against, or "none" for an original project
- **Scope:** what is implemented, and what is left out on purpose
- **Commands:** how to build, format, lint, test and compare with the original

-->
