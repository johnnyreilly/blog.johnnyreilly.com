---
slug: ts-loader-10
title: 'ts-loader 10: built on the TypeScript 7.1 native API'
authors: johnnyreilly
date: 2026-12-18
tags: [ts-loader, typescript, webpack]
image: ./title-image.svg
hide_table_of_contents: false
description: 'ts-loader 10 is released, built on the TypeScript 7.1 native API. How to upgrade from v9, what is faster, what was removed, and what is not supported yet.'
---

`ts-loader` 10 is out. [TypeScript 7.1](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/) landed on npm yesterday, and today [`ts-loader` 10.0.0](https://github.com/TypeStrong/ts-loader/releases/tag/v10.0.0) has moved to `latest`. It compiles and type checks through TypeScript's new native API, and it is the version of `ts-loader` to use with TypeScript 7.1 and later.

![title image that reads "ts-loader 10: built on the TypeScript 7.1 native API"](./title-image.svg)

<!--truncate-->

I wrote previously about the road to [TypeScript 7.1 and the `ts-loader` v10](../2026-10-24-typescript-7-1-ts-loader-beta/index.md). That post has the long version of what changed and why. This one covers the release: how to upgrade, what you get for it, and what isn't there yet.

## Installing

Here's how to install (`ts-loader` 10 needs TypeScript 7.1.2 or later to be installed as well):

```bash
npm install ts-loader typescript --save-dev
```

Or with pnpm:

```bash
pnpm add -D ts-loader typescript
```

Your webpack config probably doesn't need to change. This is still all there is to a minimal setup:

```js
import HtmlWebpackPlugin from 'html-webpack-plugin';

/** @type {import('webpack').Configuration} */
export default {
  entry: './src/index.ts',
  module: {
    rules: [{ test: /\.ts$/, loader: 'ts-loader' }],
  },
  resolve: {
    extensions: ['.ts', '...'],
  },
  plugins: [new HtmlWebpackPlugin()],
};
```

## Which version do I want?

| You are on              | Use                                                    |
| ----------------------- | ------------------------------------------------------ |
| TypeScript 7.1 or later | `ts-loader` 10                                         |
| TypeScript 6 or earlier | `ts-loader` 9 (`npm install ts-loader@9 --save-dev`)   |
| TypeScript 7.0          | Neither; move to TypeScript 7.1 and use `ts-loader` 10 |

TypeScript 7.0 is the odd one out. It doesn't have the classic compiler API that `ts-loader` 9 is built on, and it doesn't have the native API that `ts-loader` 10 is built on; that arrived in 7.1.

v10 also needs **Node.js 22.12 or later** (v9 supported Node 12 and up). **webpack 4 and 5 are both still supported.** (I suspect that webpack 4 is unnecessary, but it costs little; so why not.)

v9 is not going anywhere. It remains the version to use with TypeScript 6 and earlier, and its README lives on at the [`v9.6.2` tag](https://github.com/TypeStrong/ts-loader/tree/v9.6.2#readme).

## Upgrading from v9

1. **Upgrade TypeScript to 7.1** and get `tsc` passing. TypeScript 7 removed some compiler options, and that is between you and your `tsconfig.json`; the [TypeScript 7.1 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/) is the place to start.
2. **Install `ts-loader` 10** as above.
3. **Check your loader options** against the list below.
4. **Run a production build and your dev workflow.** Introduce a type error, check it is reported, fix it, and check it goes away.

### Options that have been removed

Setting one of these fails the build with an "unexpected loader option" error:

- **`getCustomTransformers`**: the native API has no equivalent extension point for custom transformers.
- **`resolveModuleName` and `resolveTypeReferenceDirective`**: the native API can take custom resolvers, but `ts-loader` doesn't pass any to it yet. More on that below.
- **`happyPackMode`**: HappyPack is long gone, and v10 can't run in [`thread-loader`](https://github.com/webpack/thread-loader)'s workers either. A build with `thread-loader` in front of `ts-loader` fails.
- **`experimentalWatchApi` and `experimentalFileCaching`**: the native API takes the place of the classic watch API, and does its own caching.
- **`onlyCompileBundledFiles`**: the native API always loads the files your `tsconfig.json` names. To leave files out, narrow `files`, `include` or `exclude` in the `tsconfig.json` that `ts-loader` uses; a dedicated config (via `configFile`) is a good way to do that.

If your build needs one of them, stay on v9 for now. The README has [the full list](https://github.com/TypeStrong/ts-loader#v9-options-that-v10-removes).

### Things that still work, differently

- **`projectReferences`** is still accepted, has no effect, and gives a warning. Project references in your `tsconfig.json` are followed without it, but v10 doesn't build referenced projects to disk the way `tsc --build` does. If you need that, run `tsc --build` as a step before webpack.
- **`compiler`** stays. In the beta post I said I was pondering removing it; I didn't. The package it names must provide `<compiler>/sync` and `<compiler>/fs`, as TypeScript 7.1 does, so a TypeScript prerelease installed under an alias works and a classic-API compiler such as `ttypescript` does not.
- **`errorFormatter`** is given a small [`picocolors`](https://github.com/alexeyraspopov/picocolors)-backed `colors` helper, not a `chalk` instance. `colors.red(...)` is fine; chalk-only features need adjusting.
- **Info logging** (which you only get with `logLevel: 'info'`) goes to stderr, which is what the docs always said. Set `logInfoToStdOut: true` to get it on stdout.

## What you get for it

### It's faster

The `ts-loader` repo has a benchmark that builds a generated project of 300 files. This is its run for the code that was released: v10 with TypeScript 7.1, against v9 with TypeScript 6. Negative is faster:

| Scenario                                            | Linux | Windows | macOS |
| --------------------------------------------------- | ----- | ------- | ----- |
| Cold build, type checking                           | -34%  | -35%    | -43%  |
| Rebuild after changing a widely imported file       | -44%  | -44%    | -45%  |
| Rebuild after changing a file few others import     | -11%  | -24%    | -20%  |
| Cold build, `transpileOnly`                         | -31%  | -37%    | -42%  |
| Rebuild, `declaration` on, a file few others import | -4%   | +19%    | +4%   |

These are medians from one run on GitHub's shared runners, so take them as an indication and not as a promise. Most of the gain is TypeScript 7 itself. Rebuilds with `transpileOnly` moved little either way; they were already quick.

That last row is the one case that is not faster. With `declaration` on, a rebuild after a small change is slower than v9 on Windows. It was a good deal worse until the day of the release: the prereleases wrote every declaration file of the project again on every rebuild, and [10.0.0 only writes the ones whose text has changed](https://github.com/TypeStrong/ts-loader/pull/1809).

### Type errors are reported more accurately

Some of this is v10 doing better than v9 did:

- **Errors that TypeScript only finds when it writes declarations are reported**, such as `TS4094`. In v9, a build with `declaration` on could pass where `tsc` failed.
- **webpack's persistent cache keeps up with your type errors.** With `cache: { type: 'filesystem' }`, a build could report an error you had already fixed, or miss a new one, in a file that webpack took from its cache. v9 had this problem too; [v10 fixes it](https://github.com/TypeStrong/ts-loader/pull/1780).
- **With `allowTsInNodeModules`**, every `.ts` file in `node_modules` that webpack sends to `ts-loader` is compiled. In v9 the file also had to be in the `files` or `include` of your `tsconfig.json`.
- **A file's errors come in file order**: by position, then by error code. v9 put syntax errors ahead of type errors.

### It's smaller

`chalk` went in favour of `picocolors`, and the package on npm has gone from 58 files to 40.

## What isn't supported yet

### Content mappers

[Content mappers](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/#content-mappers) are new in TypeScript 7.1. They let TypeScript type check files such as `.vue` itself, through mappers registered under `contentMappers` in `tsconfig.json`.

`ts-loader` doesn't support them yet. They are brand new, and I'd like the ecosystem to settle before deciding what shape support should take. Until then `ts-loader` doesn't run them, and if your config registers one and your project has a file it handles, the type check fails the build with:

```
TS18068: Content mappers require the '--runExternalCode' command line flag to be enabled.
```

To keep content mappers for `tsc` and your editor, give `ts-loader` a config of its own that extends yours and leaves them out:

```json
{
  "extends": "./tsconfig.json",
  "contentMappers": []
}
```

Save it as, say, `tsconfig.webpack.json`, and name it in the `configFile` option. `ts-loader` then handles `.vue` files as it always has, with `appendTsSuffixTo`. What a content mapper adds, such as type checking a component's template, is reported by `tsc --runExternalCode` and your editor, not by the webpack build. The README has [the detail](https://github.com/TypeStrong/ts-loader#content-mappers).

### Custom module resolution

`resolveModuleName` existed for things like [Yarn Plug'n'Play](https://yarnpkg.com/features/pnp). The native API has [support for custom resolvers](https://github.com/microsoft/TypeScript/pull/64299), and there is [an experimental pull request](https://github.com/TypeStrong/ts-loader/pull/1715) that brings `resolveModuleName` back on top of it, with a new signature. It will only land if there is a real need for it. If you have one, please say so on that pull request.

### Custom transformers

There is no way to build `getCustomTransformers` on the native API today. If TypeScript adds an extension point for it, the option may come back.

## fork-ts-checker-webpack-plugin

In the beta post I said to check whether [`fork-ts-checker-webpack-plugin`](https://github.com/TypeStrong/fork-ts-checker-webpack-plugin) supported TypeScript 7 before relying on it. TypeScript 7 needs v10 of the plugin, which is currently an alpha:

```bash
npm install fork-ts-checker-webpack-plugin@alpha --save-dev
```

There is a complete working setup, `transpileOnly: true` with the plugin doing the type checking in a separate process, in [`examples/fork-ts-checker-webpack-plugin`](https://github.com/TypeStrong/ts-loader/tree/main/examples/fork-ts-checker-webpack-plugin).

I'd expect `fork-ts-checker-webpack-plugin` to release a final version soon - but I defer to [Piotr Oleś
](https://github.com/piotr-oles) who will no doubt ship when ready.

## How we got here

In July I wrote about [migrating `ts-loader` to TypeScript 7.1 with AI](../2026-07-31-ts-loader-go/index.md): TypeScript 7 is a port of the compiler to Go, the classic JavaScript APIs that `ts-loader` had been built on for over a decade were not ported, and a new API was on its way. That post ended with a work in progress pull request and a promise to ship a new major version when the API was released.

In October the [first beta](../2026-10-24-typescript-7-1-ts-loader-beta/index.md) shipped, two days after the TypeScript 7.1 beta. Between then and now:

- there were **five prereleases**: three betas and two release candidates;
- around **seventy pull requests** went in, most of them fixes to the prereleases themselves;
- two options I had removed, `compilerOptions` and `context`, came back when it turned out I was wrong about them.

The test suite runs on every pull request, on Linux, macOS and Windows. By the release it had more than 140 comparison test suites, and 71 execution test suites that run against Node.js 22, 24 and 26, TypeScript 7.1 and `typescript@next`, and webpack 4 and 5. (The Windows runs are how I ended up writing [Cross Operating System Test Probes with GitHub Actions](../2026-10-07-cross-operating-system-test-probes-with-github-actions/index.md).)

And as with the port itself, the work was done with AI. The way of working settled into a pattern: a fix goes up as a pull request with a test that fails without it, and is reviewed in rounds by a second agent that has not seen the first one's reasoning. You can read those reviews on the pull requests. I merged, and I released.

## What's next

- **Content mappers**, if it becomes clear what good support would look like, we'll look into this.
- **`resolveModuleName`**, if people need it.
- **Your bug reports.** The test suite is extensive, but it's not your codebase.

If you tried a prerelease and told us what you found: thank you. If you hit a problem with v10, please [raise an issue](https://github.com/TypeStrong/ts-loader/issues) with a minimal reproduction. Better yet, write a test and submit it in a PR!

The [changelog](https://github.com/TypeStrong/ts-loader/blob/main/CHANGELOG.md#1000) has the full list of changes from v9.
