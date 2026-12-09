# Lykn for Bitwig

[![][build-badge]][build]
[![][tag-badge]][tag]

[![][logo]][logo-large]

## About

We're building support for developing Bitwig Studio controller extensions in
[Lykn](https://github.com/lykn-lang/lykn). The aim is to make Lykn a comfortable
language for creating custom controller behaviour, musical workflows, and
hardware integrations in Bitwig.

We want a source-first workflow in which controller logic and the tools used
to build and maintain it can both be written in Lykn.

The project will bring together bindings for Bitwig's controller API, an
idiomatic Lykn wrapper, examples, and development tools for compiling,
deploying, reloading, and testing controller scripts. We'll build those tools
as third-party Lykn CLI subcommands, using the extension infrastructure being
developed in Lykn itself.

## Status

This project is in its foundations stage. Initial API research and
assistant-oriented reference guides have been prepared; implementation is
paused while Lykn's third-party CLI tooling takes shape.

## Planning

Our plans, ledgers, and research live on the separate
[planning branch](https://github.com/lykn-patch/bitwig/tree/planning).
Start with [Project 01 — Foundations](https://github.com/lykn-patch/bitwig/blob/planning/project01-foundations/project-plan.md),
or browse the [research artifacts](https://github.com/lykn-patch/bitwig/tree/planning/artifacts/research).

## License

Apache-2.0

[//]: ---Named-Links---

[logo]: assets/images/logo-y250.png
[logo-large]: assets/images/logo-x3000.png
[build]: https://github.com/lykn-patch/bitwig/actions/workflows/ci.yml
[build-badge]: https://github.com/lykn-patch/bitwig/actions/workflows/ci.yml/badge.svg
[tag-badge]: https://img.shields.io/github/tag/lykn-patch/bitwig.svg
[tag]: https://github.com/lykn-patch/bitwig/tags
