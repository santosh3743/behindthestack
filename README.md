# behindthestack

**What's actually running underneath.** Source for [behindthestack.in](https://behindthestack.in), a lab notebook for the layers nobody screenshots.

Each note covers one thing that was built, what broke, and the numbers that came out of it. The site is organised by layer of the stack: interface, agents / LLM, code, and infra.

## Notes so far

| Layer | Note |
|---|---|
| Agents | [MCP: sampling, tools, and who owns the token](src/content/lab/mcp-sampling-tools-tokens.mdx) |
| Agents | [A public Q&A bot, deployed twice by accident](src/content/lab/public-qa-bot.mdx) |
| Agents | [Recon fleets before building anything](src/content/lab/recon-fleets.mdx) |
| Agents | [A self-hosted assistant on a 64K budget](src/content/lab/self-hosted-assistant.mdx) |
| Code | [StackHealth](src/content/lab/stackhealth.mdx) |

## Run it locally

Built with [Astro](https://astro.build) and TypeScript.

```sh
npm install
npm run dev     # local dev server
npm run build   # static build to dist/
npm test        # type check, unit and e2e tests
```

---

Built by [Santosh Jha](https://github.com/santosh3743). New notes go out on the [newsletter](https://cyberinfosec.substack.com) and [RSS](https://behindthestack.in/rss.xml).
