# markdownregistry

The CLI for [markdownregistry.com](https://markdownregistry.com): the public agent skills and instruction
files it has collected, with every version it saved, graded by fixed checks.

```
npx markdownregistry search pdf
npx markdownregistry info anthropics/skills/pdf
npx markdownregistry add anthropics/skills/pdf        # installs the newest saved version and writes mdr.lock
npx markdownregistry outdated                         # which pinned files moved upstream, with the new grade
npx markdownregistry diff anthropics/skills/pdf       # the lines that changed
```

`add` installs into the folder your agent reads (`--agent claude|codex|cursor|opencode|kiro`) and pins it in
`mdr.lock`, so `install` on another machine gets the same bytes. One file, no dependencies, Node 18 or newer.

Anonymous install counts: `add`, `install` and `update` report the file's id, kind and label, your agent type, the
command, the CLI version and a random id, never file contents or paths. `MDR_TELEMETRY=0` turns that off.
