# {{project}}

A clean-room, memory-safe reimplementation of [{{original}}]({{original-url}}), {{what the original does, in one sentence}}.

<!-- Replace every {{placeholder}}, delete the sections that don't apply, and remove these comments. -->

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

## License

[0BSD](LICENSE): use, copy, modify and distribute it for any purpose, with no attribution required. It comes with no warranty and no commitment to maintenance; forks are welcome.
