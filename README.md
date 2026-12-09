# whisk-releases

The public list of WhiskCMS core versions. Every WhiskCMS site reads it each
morning to see whether an update is waiting.

- `feed.json`: every line. Sites from 0.1.5 on read this file and follow only
  their own line.
- `releases.json`: only the 0.1 line, for sites before 0.1.5, which do not know
  lines. Never put a version of another line in it.

Written by `scripts/publish-feed.mjs` in the core at every release; do not edit
these files here by hand.
