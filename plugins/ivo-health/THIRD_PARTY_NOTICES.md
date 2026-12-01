# Third-party notices

The skills `grill-me` and `grilling` come from https://github.com/mattpocock/skills.
`grilling` is copied unmodified; its pinned commit is in `external-skills.lock.json`.
`grill-me` was copied at commit c55ee46073ed923f86ce59a5eb3b6d895095d1b7 and has since been
changed by Ivo Health so that AI tools can load it without being asked.
Both are used under the MIT licence below.

```
MIT License

Copyright (c) 2026 Matt Pocock

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## improve-dotnet-architecture

The method of `improve-dotnet-architecture` (explore, report ranked candidates, question the user, record decisions)
is adapted from Matt Pocock's `improve-codebase-architecture` skill,
https://github.com/mattpocock/skills/tree/main/skills/engineering/improve-codebase-architecture, read at commit
49dd158. No text was copied from it. Its terms "deep module", "seam", "leverage" and "locality" come from that skill and
the work it builds on: John Ousterhout, *A Philosophy of Software Design*, and Michael Feathers, *Working Effectively
with Legacy Code*.
