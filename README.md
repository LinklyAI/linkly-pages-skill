# Linkly Pages skill

An agent skill for [Linkly Pages](https://pages.linkly.ai): publish a file or text as a web page at `https://<address>.linklyai.page/<path>`, manage the Pages you published, read a Page someone shared, and see how many people visited.

The skill is a short entry point. The full instructions come with the tools themselves: `pages guide` in the CLI, or the `guide` tool on the Linkly Pages MCP server.

## Install

```sh
npx skills add LinklyAI/linkly-pages-skill
```

The skill uses the [`pages` command](https://www.npmjs.com/package/linkly-pages-cli) (`npm i -g linkly-pages-cli`) or the Linkly Pages MCP server at `https://mcp.pages.linkly.ai/mcp`. Agents connected to the MCP server get this skill from the server, where the app supports MCP skills.

## Docs

[pages.linkly.ai/docs](https://pages.linkly.ai/docs)

## License

MIT
