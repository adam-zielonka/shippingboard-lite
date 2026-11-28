# ShippingBoard Lite

*Training in building a web app with React, MobX and TypeScript*

The purpose of this project is to show how we create React apps in my team, and to train my team members and students in our way of working. It is the real project in chapters 5 and 7 of the [Frontend tutorial](https://adam-zielonka.github.io/frontend-tutorial/). Go there to see all training materials.

The `main` branch holds the finished board. The dashboard has a box for every loading ramp, with its status and loadings inside. The loadings table lists them all. Click a loading to open its details, where you can move it to another ramp. The sample data is in `src/api`: customers and ramps as JSON, loadings in `fakeApi.ts`.

- [Live demo](https://adam-zielonka.github.io/shippingboard-lite/)
- [Open in StackBlitz](https://stackblitz.com/github/adam-zielonka/shippingboard-lite): the online editor installs the packages with npm and starts the app.
- [Frontend tutorial](https://adam-zielonka.github.io/frontend-tutorial/)

## Course branches

The lessons don't start from `main`. They start from older branches:

- [`create-ramp-view`](https://github.com/adam-zielonka/shippingboard-lite/tree/create-ramp-view) for [chapter 5, ShippingBoard Lite](https://adam-zielonka.github.io/frontend-tutorial/ch-05-00-shippingboard-lite), where you build the dashboard. [Lesson 5.1](https://adam-zielonka.github.io/frontend-tutorial/05-shippingboard/01-prepare-workspace) sets it up. [Open it in StackBlitz](https://stackblitz.com/github/adam-zielonka/shippingboard-lite/tree/3634bcb9a1ee0ecf8bd9e956550970ff159a6c99), or clone the branch and work on your computer.
- [`create-fetch`](https://github.com/adam-zielonka/shippingboard-lite/tree/create-fetch) for [lesson 7.4, Do it in ShippingBoard](https://adam-zielonka.github.io/frontend-tutorial/07-fetch/04-shippingboard), where the app gets its data with `fetch`. This branch doesn't start in StackBlitz, so work on your computer.

Both branches keep their old lockfiles on purpose, so they still match the lessons. The lessons install them with the pnpm they were made with: `pnpm dlx pnpm@8` in chapter 5 and `pnpm dlx pnpm@7` in 7.4. A newer pnpm would rewrite the lockfile, so don't use the commands below there.

## Edit it locally

You need Git, Node.js 24–26 and pnpm 12. No Node 24 yet? Install pnpm with the standalone script from [its installation page](https://pnpm.io/installation) and let it bring Node: `pnpm runtime set node 24 -g` (as in [lesson 2.1](https://adam-zielonka.github.io/frontend-tutorial/02-development-tools/01-run-it-locally)). Clone the repository, open it in VS Code, then install and run it:

```sh
git clone https://github.com/adam-zielonka/shippingboard-lite.git
cd shippingboard-lite
code .
pnpm install --frozen-lockfile
pnpm dev
```

Open the address Vite prints, usually `http://localhost:5173`. The stores are in `src/store` and the components in `src/components`. `Store.ts` also puts the store on `window.store`, so you can look into it from the browser console. Leave the dev server running. Every change you save shows up in the browser right away.

VS Code recommends the ESLint extension. With it, saving a file fixes what ESLint can fix.

There are no unit tests. CI runs `pnpm audit --audit-level=high`, `pnpm lint` and `pnpm build`. Run the last two before you push:

```sh
pnpm lint
pnpm build
```

`pnpm build` type-checks the app and writes it to `dist`. `pnpm preview` serves that build.

See [DEVELOPMENT.md](DEVELOPMENT.md) for the supported runtime, CI and the readability check.

## License

[MIT](LICENSE)
