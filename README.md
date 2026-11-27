# go-site-keyword

> **Note**: This repository contains code that was largely generated with the assistance of GitHub Copilot (Claude 3.7 Sonnet and GPT-4.1).

A command-line tool that extracts and analyzes keywords from web pages. Additionally, this tool identifies keywords based on simple scoring and operates as a standalone application.

## Features

- Extract and analyze keywords from any web page
- Retrieve page titles and meta tags
- Calculate keyword relevance scores
- Display top keywords ranked by importance
- Support for both English and Japanese web pages with language-specific keyword extraction

## Installation

### Build from source

```
GOOS=darwin GOARCH=amd64 go build -ldflags="-s -w" -trimpath ./cmd/sitekeyword
```

### Using Go

```
go install github.com/xshoji/go-site-keyword/cmd/sitekeyword@latest
```

## Usage

Basic usage requires providing a URL to analyze:

```
sitekeyword -u https://example.com
```

or using the long option format:

```
sitekeyword --url https://example.com
```

### Available Options

- `-u, --url` (Required): The URL to analyze
- `-p, --pretty`: Format JSON output with indentation
- `-d, --detail`: Output all details including title and meta tags (By default, only keywords are displayed)

### Example output

By default, the tool outputs keywords in JSON format:

```json
{"keywords":[{"keyword":"example","score":15},{"keyword":"domain","score":12},{"keyword":"website","score":8}]}
```

With the pretty option:

```
sitekeyword -u https://example.com -p
```

```json
{
  "keywords": [
    {
      "keyword": "example",
      "score": 15
    },
    {
      "keyword": "domain",
      "score": 12
    },
    {
      "keyword": "website",
      "score": 8
    }
  ]
}
```

With the detail option:

```
sitekeyword -u https://example.com -p -d
```

```json
{
  "title": "Example Domain",
  "meta_tags": {
    "description": "This is an example website"
  },
  "keywords": [
    {
      "keyword": "example",
      "score": 15
    },
    {
      "keyword": "domain",
      "score": 12
    },
    {
      "keyword": "website",
      "score": 8
    }
  ]
}
```

## Important Considerations

When using this tool, please be aware of the following:

- Always respect the terms of service of the websites you analyze
- Do not use this tool to extract personal information or copyrighted content
- Be considerate of the website's server load by limiting request frequency

## Release

Pushing a version tag runs the `release` workflow: it tests, builds, and
publishes the GitHub release.

```bash
# Release
v=v0.0.7; git tag "${v}" && git push origin "refs/tags/${v}"

# Move the tag to HEAD and re-run the release
v=v0.0.7; git tag -f "${v}" && git push -f origin "refs/tags/${v}"
```

Deleting a tag turns its release into a draft. Move the tag instead to keep the
release and its existing notes while replacing its assets. Checksums change;
fix an already published version with a new version instead.

## License

This project is licensed under the MIT License - see the LICENSE file for details.
