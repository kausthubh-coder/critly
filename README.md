# Critly

Design taste for coding agents. Critly is 100 design concepts, each with a rule,
real numbers and a live demo, so your agent builds better UI.

**[Try it on critly.vercel.app](https://critly.vercel.app)**

[![The Critly homepage: a library of 100 concepts, skills for your agent, and a check for your running app](.github/assets/critly-home.webp)](https://critly.vercel.app)

## Start with a demo

Each concept page opens with the rule and a demo you can play with. A few to try:

- [The First Screen](https://critly.vercel.app/the-first-screen): flip a landing page between weak and strong.
- [Direction First](https://critly.vercel.app/direction-first): see where each design value of an app comes from.
- [Springs](https://critly.vercel.app/springs) and [Button Press](https://critly.vercel.app/button-press): feel the motion instead of reading about it.

The library covers 13 sections: craft, identity, typography, color, layout,
interaction, content, marketing, motion, performance, sound, data and mobile.

## What's in it

- **Library.** 100 concepts. Each is one idea with a rule, real numbers and a demo.
- **Skills.** The same concepts ship as agent skills, so your agent builds,
  reviews and audits your interface with them. See [critly.vercel.app/skills](https://critly.vercel.app/skills).
- **Check.** Lints your running app against 15 rules and runs a taste pass for
  what no rule can fail. Every finding names the fix and the concept behind it.
  See [critly.vercel.app/check](https://critly.vercel.app/check).

## Install

Install the skills for all your agents, then pull the latest concepts later:

```bash
npx skills add kausthubh-coder/critly -g
npx skills update -g
```

- `skills/critly`: build and review with the concepts (generated from `content/`)
- `skills/critly-audit`: a top-down audit of a whole app

The check is the `@kausthubh/critly` package on npm. With your app running:

```bash
npx @kausthubh/critly check http://localhost:3000
npx @kausthubh/critly taste http://localhost:3000
```

It needs Node 20 or later and uses your installed Chrome or Edge. Or ask your
agent to read [critly.vercel.app/setup.md](https://critly.vercel.app/setup.md)
and set up the check in your project. The package's own docs are in
[packages/critly](packages/critly/README.md).

## Development

```bash
bun install
bun dev
```

Add a concept by dropping an `.mdx` file into `content/<section>/` with
`title`, `description`, `section`, `order`, and `publishedAt` frontmatter.
Interactive demos live in `src/components/demos` and are registered in
`src/components/app/mdx.tsx`. Add the slug to `src/lib/concepts.ts` to publish
it, then run `bun run build:skill` to regenerate the skill.

## Stack

- [Next.js](https://nextjs.org) (App Router, fully static) + Tailwind CSS v4
- [Content Collections](https://content-collections.dev) for typed MDX
- [Base UI](https://base-ui.com)-based components, [motion](https://motion.dev), [next-themes](https://github.com/pacocoursey/next-themes)
- [@web-kits/audio](https://audio.raphaelsalaja.com) for synthesized interface sounds
- Fonts: [Inter](https://rsms.me/inter/), JetBrains Mono

## Credits

Critly includes code from [Craft](https://github.com/gustavo-fior/craft) by
Gustavo Fior (MIT); see [NOTICE.md](NOTICE.md). The full list of projects and
people it builds on is at [critly.vercel.app/credits](https://critly.vercel.app/credits).

## License

MIT, see [LICENSE](LICENSE). Fonts keep their own licenses (Inter and
JetBrains Mono are SIL OFL).
