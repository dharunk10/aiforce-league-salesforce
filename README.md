# AIforce League Salesforce

Salesforce DX project for the AIforce League training org. Put metadata under
`force-app/main/default`. The retrieval manifest is in `manifest/package.xml`.

## Local setup

Use Node.js 24 and run `npm install -g @salesforce/cli@latest`, `sf --version`
and `npm ci`. Run `npm run prettier:verify` to check formatting. Once Lightning
components and tests exist, use `npm run lint` and `npm test`.

## Connect the training org

In your own cloud session, run the following and sign in to the training org
in the browser on the same machine.

```sh
sf org login web --alias aiforce-training
sf org list
```

For a custom login, append `--instance-url` with the HTTPS My Domain URL
provided by your trainer. Confirm the org before using the alias.
Keep authorization files and tokens outside Git. Disconnect when finished
with `sf org logout --target-org aiforce-training`.
