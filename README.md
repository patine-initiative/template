# {{project}}

A clean-room, memory-safe reimplementation of [{{original}}]({{original-url}}), {{what the original does, in one sentence}}.

<!--
In an original project, which reimplements nothing: open with "A memory-safe {{what it does}}.", say under "Why" what the available options are missing, delete "Compatibility", and under "Credits" keep only that it is a project of the Patine Initiative, plus the paragraph about AI if it applies.
-->

<!--
Setting up a repository created from this template:

1. Protect the main branch, with the GitHub CLI, from inside the clone:
   gh api --method POST 'repos/{owner}/{repo}/rulesets' --input .github/rulesets/main.json
2. Let vulnerabilities be reported in private:
   gh api --method PUT 'repos/{owner}/{repo}/private-vulnerability-reporting'
3. On a new branch, replace every {{placeholder}}, delete the sections that don't apply, fill in the end of AGENTS.md, and remove these comments.
4. Open a pull request. It can only be merged once nothing is left to fill in.
-->

## Why

<!-- What improves by replacing the original, and for whom. Claim only what the code guarantees. If the language is not Rust, say why. -->

{{reason}}

## Usage

```sh
git clone <repository-url>
```

<!-- How to build it and put it in place of the original. For a library, show how to link it from an existing program. -->

{{usage}}

## Compatibility

The observable behavior of {{original}} is the specification. The tests run both on the same input and compare the results; the version compared against is pinned in {{path to where the tests pin it}}.

<!-- Deliberate choices only, each with its reason. -->

**Differs on purpose:**

- {{difference}}: {{reason}}

**Not supported:**

- {{feature}}: {{reason}}

## Safety

<!-- Where unsafe code is, why the boundary requires it, and what the caller must guarantee. If there is none, say so. -->

{{safety}}

## Credits

{{original}} was created by {{authors}}. This project exists thanks to their work.

It is an independent project of the [Patine Initiative](https://github.com/patine-initiative), written without consulting the original's implementation, and is neither affiliated with nor endorsed by its maintainers.

<!-- Keep the next paragraph if AI wrote any of the code; otherwise delete it. -->

Parts of the code were written with AI models. The original's source was not given to the sessions that wrote the code, but the models may have seen it during training.

## License

[0BSD](LICENSE): use, copy, modify and distribute it for any purpose, with no attribution required. It comes with no warranty and no commitment to maintenance; forks are welcome.
