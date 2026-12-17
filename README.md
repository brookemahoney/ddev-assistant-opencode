[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/brookemahoney/ddev-assistant-opencode/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/brookemahoney/ddev-assistant-opencode/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/brookemahoney/ddev-assistant-opencode)](https://github.com/brookemahoney/ddev-assistant-opencode/commits)
[![release](https://img.shields.io/github/v/release/brookemahoney/ddev-assistant-opencode)](https://github.com/brookemahoney/ddev-assistant-opencode/releases/latest)

# DDEV Assistant Opencode

## About this fork

This is a fork of https://github.com/e0ipso/ddev-assistant-opencode that installs OpenCode V2 instead of V1.

## Overview

This add-on integrates Assistant Opencode into your [DDEV](https://ddev.com/) project's web container.

## Installation

```bash
ddev add-on get brookemahoney/ddev-assistant-opencode
ddev restart
```

## Usage

| Command | Description |
| ------- | ----------- |
| `ddev exec opencode` | Run OpenCode commands inside the web container |


## Configuration

On first `ddev restart`, the add-on:
1. Installs OpenCode into the web container image at `/usr/local/bin/opencode`
2. Ensures all mounted directories are owned by the web user (not root)

## Credits

**Contributed and maintained by [@brookemahoney](https://github.com/brookemahoney)**
