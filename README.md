# Comma

[![Package Version](https://img.shields.io/hexpm/v/comma?style=for-the-badge&color=75618E)](https://hex.pm/packages/comma)
[![Hex Docs](https://img.shields.io/website?url=https%3A%2F%2Fcomma.hexdocs.pm%2F&style=for-the-badge&label=hex&up_message=docs&up_color=FF891F&down_message=not%20found&down_color=lightgrey)](https://comma.hexdocs.pm/)
[![Tests](https://img.shields.io/github/actions/workflow/status/peregrinefinch/comma/test.yml?branch=main&style=for-the-badge&label=tests)](https://github.com/peregrinefinch/comma/actions/workflows/test.yml)

Read and write CSV: RFC 4180 with commas, plus the semicolon and tab
variants spreadsheets export. Quoted fields, embedded line breaks and
doubled quotes are handled, and errors name the line they are on.

## Installation

```sh
pooka add comma
```

## Usage

```pooka
module main

import comma

main() {
  let assert Ok(table) = comma.read_table("title,pages\n\"Moby, Dick\",635\n")
  echo table.records()
  echo comma.encode([["title"], ["Emma, again"]])
}
```

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE).
