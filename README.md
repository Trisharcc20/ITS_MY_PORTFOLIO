# 3D portfolio · Vite project setup

This repository contains the configuration for an experimental React and TypeScript portfolio using Three.js, React Three Fiber and GSAP.

**[View the published portfolio](https://trisha-professional-portfolio.vercel.app/) · [Browse its complete source](https://github.com/Trisharcc20/trisha-professional-portfolio)**

## What is here

- [package.json](package.json) lists the rendering libraries and development commands.
- [vite.config.ts](vite.config.ts) and [tsconfig.json](tsconfig.json) configure the build.
- [index.html](index.html) provides the root element and loads `/src/main.tsx`.

The entry module and scene components are absent from this snapshot. The development server cannot render the portfolio until the source directory is restored. The HTML also references a missing `/favicon.svg`.

## After restoring the source

Use `npm ci` to install the locked dependencies, `npm run dev` for development and `npm run build` to type-check and bundle the project. Inspect the production bundle with `npm run preview`.

## Attribution

The original design direction draws on Akash Malhotra’s open-source 3D portfolio template. See the [MIT license](LICENSE).
