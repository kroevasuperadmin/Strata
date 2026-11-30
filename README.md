# Strata

A small set of research helpers for collecting sources and mapping links.

## Usage

Set `EXA_API_KEY` in your environment to use the search helper:

```sh
python exa_layer.py "example research topic"
python link_map.py https://example.com
```

Review sources and verify claims before using generated research. Keep research outputs, credentials, cookies, and personal data outside version control.

To strip AI co-author and "Generated with/by" lines from your commit messages, enable the repo hook once with `git config core.hooksPath .githooks`.
