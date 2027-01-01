# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

- DEP: drop support for CPython 3.10

## 0.2.0 [2026-96-07]

`deep_chainmap.__version__` was removed. If you need to access the version
number at runtime, use `importlib.metadata.version('deep_chainmap')`.
