---
title: "Getting Started with Hugo Starter Kit"
date: 2025-12-15
description: "A guide to setting up and customizing the Hugo Starter Kit theme."
---

Welcome to the Hugo Starter Kit theme! This post will walk you through the basics of getting your site up and running.

## Installation

You can install this theme in three ways:

### Git Submodule

```
git submodule add https://github.com/perpetrator1/hugo-starter-kit.git themes/hugo-starter-kit
```

### Hugo Module

Add to your `hugo.toml`:

```
[module]
  [[module.imports]]
    path = "github.com/perpetrator1/hugo-starter-kit"
```

### Direct Download

Download the latest release and extract it into your `themes/` directory.

## Configuration

The theme is highly configurable through your `hugo.toml` file. Check the example configuration to see all available options.

## Content Structure

The theme supports three content sections:

- **Posts** — Your blog articles
- **Journal** — Short-form thoughts and notes
- **About** — A dedicated about page

> The best way to learn is to start writing!

## Dark Mode

The theme comes with a built-in dark/light mode toggle. It respects your system preference by default and remembers your choice.
