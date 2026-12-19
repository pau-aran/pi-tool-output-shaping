# pi-tool-output-shaping

A [Pi](https://pi.dev) extension that changes what the model sees after a tool finishes. It keeps Pi's built-in tools, live terminal output and system prompt.

## Install

```sh
pi install git:github.com/pau-aran/pi-tool-output-shaping
```

Run `/reload` in an open Pi session. To pin this release, append `@v0.1.0` to the install source.

## What changes

| Tool | Before | After |
| --- | --- | --- |
| `bash` | Only the tail of a long build log | The start and end, with a path to the full log |
| `bash` | `10%\r50%\r100%` | `100%` |
| `edit` | Success message | Success message plus Pi's line-numbered diff, capped at 3,000 characters |
| `read` | `Read image file [image/png]` | `Image chart.png [image/png]` |

When Pi truncates bash output and saves the full log, the extension uses about 4,000 characters from the start and 8,000 from the end. This keeps the first error visible alongside the final summary. If the log is unavailable, Pi's original output remains available.

## Tests

With Node.js 24:

```sh
npm ci --ignore-scripts
npm test
```

Inspired by the tool feedback in [Hugging Face's oppi](https://github.com/huggingface/oppi).
