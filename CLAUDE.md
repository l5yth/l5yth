# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a GitHub profile repository (`l5yth/l5yth`). Its sole purpose is to display a profile README on the GitHub user page. It contains no source code, build system, or tests.

## Repository Contents

- `README.md` — The profile README rendered on the GitHub profile page. Uses shields.io badges for visual tech stack display.

## Editing the Profile

The README is centered HTML with shields.io badge URLs. Badges sit inside `<p align="center">` blocks. Badge format:

```
<a href="<link>"><img alt="<Label>" src="https://img.shields.io/badge/<label>-<color>?logo=<logo-slug>&logoColor=<color>"></a>
```

Markdown inside a `<p align="center">` block renders as literal text.

Logo slugs and color values follow the [Simple Icons](https://simpleicons.org/) naming convention used by shields.io.
