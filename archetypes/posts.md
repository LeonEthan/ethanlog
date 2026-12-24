{{- $cleanTitle := replaceRE "^\\d{4}-\\d{2}-\\d{2}-" "" .File.ContentBaseName | replaceRE "-" " " | title -}}
---
title: "{{ $cleanTitle }}"
date: {{ .Date }}
author: "Ethan"
tags:
  - notes
summary: ""
ShowToc: true
TocOpen: false
math: false
draft: true
---

Write your opening paragraph here...

## Section 1

Start writing here.

## Citation

Cited as:

> Ethan. ({{ now.Format "Jan 2006" }}). {{ $cleanTitle }}. *Ethan's Log*.

Or

```bibtex
@article{ethan{{ now.Format "2006" }}post,
  title   = "{{ $cleanTitle }}",
  author  = "Ethan",
  journal = "Ethan's Log",
  year    = "{{ now.Format "2006" }}",
  month   = "{{ now.Format "Jan" }}",
  url     = ""
}
```

## References

[1] Author. "Title." *Venue*, Year.
