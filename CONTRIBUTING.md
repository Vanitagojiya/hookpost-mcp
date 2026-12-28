# Contributing to hookpost-mcp

Thank you for looking. This repository holds the open source tools around Hookpost: the command line tool, the n8n node, and the setup files, plugins and skills for AI assistants. The hosted service behind them is not in this repository, so please report problems of the service itself to support@hookstep.in.

You need no Hookpost account to build or test anything here.

## Where things are

| Folder | What it is |
|---|---|
| `cli/` | The command line tool, npm package `hookpost` |
| `n8n-node/` | The n8n community node, npm package `n8n-nodes-hookpost` |
| `n8n-templates/` | Ready workflows for n8n |
| `skills/`, `plugins/`, `chatgpt/`, `microsoft/` and others | Files with which each assistant connects |
| `tests/` | Checks that all these files are valid and agree with each other |

## Set up

You need Git and Node.js 22, the version our checks use.

```bash
git clone https://github.com/hookstep/hookpost-mcp.git
cd hookpost-mcp

# the command line tool: builds, then runs its tests against a local stand-in server
cd cli && npm install && npm test

# the setup files
cd ../tests && npm ci && npm test

# the n8n node
cd ../n8n-node && npm install && npm run lint && npm run build
```

One test in `tests/` compares our files with the live service and needs a key. Without a key it is skipped, which is fine.

To try the command line tool against your own test server, set `HOOKPOST_API_URL` and any value for `HOOKPOST_API_KEY`.

## Find something to do

- Issues with the label `good first issue` are small, and each says which file to look at and how to see that it works.
- Write a comment on the issue before you start, so two people do not do the same work. If you hear nothing for a week, or cannot go on, say so. That is no problem.
- For anything larger, open a Discussion first. We would rather talk for ten minutes than turn down a finished change.
- Translations, clearer error messages and corrections in the guides are real contributions.

## Send a change

1. Fork the repository and make a branch from `main`.
2. Keep one topic per pull request.
3. Add a test that fails without your change. For a change in the documents, say how you checked it.
4. Run the commands above for the folder you touched.
5. Write in the pull request what was wrong, what you changed and how you tested it. Show the output if the change can be seen.

You may use AI tools. [AI-POLICY.md](AI-POLICY.md) says what we expect then.

A maintainer usually answers within a few working days. If we forget you, please write a comment. We may ask for changes; we will say why.

## A few rules of the code

- A command must never publish when the person asked for a draft or was not clear. In doubt, stop with a message.
- `--json` prints only JSON, also for errors, and errors end with a code other than 0.
- Never print a key or write it into a log or a test.
- New packages need a reason. The command line tool should stay small.
- All network calls in tests go to the stand-in server, never to real accounts.

## Security

Please do not open a public issue for a security problem. See [SECURITY.md](SECURITY.md) or write to support@hookstep.in.

## Licence and conduct

Your contribution is published under the [MIT licence](LICENSE) of this repository. You confirm that you may give it. Everyone here follows the [Code of Conduct](CODE_OF_CONDUCT.md).
