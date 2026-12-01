> **Archived.** This create-react-app example (i18next 23) is no longer maintained. The current example is
> [vite-react-ts-i18next-locize](https://github.com/locize/vite-react-ts-i18next-locize) (React 19, Vite, TypeScript,
> i18next 27), and the step-by-step guide is
> [React localization: internationalize with i18next](https://www.locize.com/blog/react-i18next).

This is a TypeScript version of [this](https://github.com/locize/react-i18next-example-app).

The `src/@types/i18next.d.ts` file also enables typesafe translations.
During development, you can run `npm run resources-for-ts`. And on runtime the translations are directly downloaded from the locize CDN.

Alternatively, you can use the command `npm run resources-for-ts-toc` to download all namespaces separately and create a toc ts file.