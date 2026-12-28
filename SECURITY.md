# Security

Please do not open a public issue for a security problem.

Write to support@hookstep.in with the subject "Security". Tell us what you found, how to see it, and which version you used (`hookpost --version`). Never send us a real API key.

We answer, fix it, and name you in the release notes if you like. Please give us time to release the fix before you write about it.

## What belongs here

- The command line tool in `cli/`, the n8n node in `n8n-node/`, and the setup files in this repository.
- Problems of the hosted service at hookpost.hookstep.in go to the same address.

## Supported versions

The newest version on npm. Please update before you report.

## Your key

`hookpost login` keeps your key in `~/.hookpost/config.json`, readable only by you. If it got out, delete it in Hookpost under Settings > Developers and make a new one.
