## Brief Summary

This document provides an overview of the technologies used in our web application. Our stack is primarily based on SvelteKit with TypeScript, utilizing various tools for development, styling, and authentication.

| Icon | Technology | Description | 
|------|------------|-------------|
| <div align="center"><img src="https://img.icons8.com/?size=50&id=Mm35TzLKahiF&format=png&color=000000" width="50"/></div> | [SvelteKit](https://kit.svelte.dev/docs/introduction) | SvelteKit is our primary framework for building the application. It provides server-side rendering, routing, and other essential features for building modern web applications. |
| <div align="center"><img src="https://img.icons8.com/color/48/000000/typescript.png" width="50"/></div> | [TypeScript](https://www.typescriptlang.org/docs/) | We use TypeScript for type-safe JavaScript development, enhancing code quality and developer experience. |
| <div align="center"><img src="https://img.icons8.com/color/48/000000/tailwindcss.png" width="50"/></div> | [Tailwind CSS](https://tailwindcss.com/docs) | Tailwind CSS is our utility-first CSS framework for rapid UI development. |
| <div align="center"><img src="https://img.icons8.com/?size=50&id=YKKmRFS8Utmm&format=png&color=000000" width="50"/></div> | [Prisma](https://www.prisma.io/docs) | Prisma is our ORM for database operations and management. |
| <div align="center"><img src="https://img.icons8.com/color/48/000000/eslint.png" width="50"/></div> | [ESLint](https://eslint.org/docs/latest/) | ESLint is used for identifying and reporting on patterns in JavaScript/TypeScript. |
| <div align="center"><img src="https://prettier.io/icon.png" alt="Prettier" width="50"/></div> | [Prettier](https://prettier.io/docs/en/) | Prettier is our code formatter, ensuring consistent code style. |
| <div align="center"><img src="https://img.icons8.com/color/48/000000/vite.png" width="50"/></div> | [Vite](https://vitejs.dev/guide/) | Vite is our build tool and development server, offering fast hot module replacement. |
| <div align="center"><img src="https://i.imgur.com/1wDWSzN.png" alt="Husky" width="50"/>&nbsp;&nbsp;<img src="https://avatars.githubusercontent.com/u/142687600?s=48&v=4" alt="lint-staged" width="50"/></div> | [Husky](https://typicode.github.io/husky/) & [lint-staged](https://github.com/okonet/lint-staged) | These tools are used for managing git hooks and running linters on staged files before commits. |
| <div align="center"><img src="https://vitest.dev/logo.svg" alt="Vitest" width="50"/></div> | [Vitest](https://vitest.dev/guide/) | Vitest is our unit testing framework, compatible with Vite. |
| <div align="center"><img src="https://zod.dev/logo.svg" alt="Zod" width="50"/></div> | [Zod](https://zod.dev/) | Schema validation library. |
| <div align="center"><img src="https://i.imgur.com/ziwxecx.png" alt="Bits UI" width="100"/></div> | [Bits UI](https://www.bits-ui.com/docs/introduction) | UI component library. |
| <div align="center"><img src="https://avatars.githubusercontent.com/u/75042455?s=48&v=4" alt="Svelte Radix" width="50"/></div> | [Svelte Radix](https://github.com/shinokada/svelte-radix) |  310+ SVG Radix icons components for Svelte  |
| <div align="center"><img src="https://img.icons8.com/color/48/000000/docker.png" width="50"/></div> | [Docker](https://www.docker.com/) | Docker is used for developing with a local database instance. |
| <div align="center"><img src="https://avatars.githubusercontent.com/u/139895814?s=200&v=4" width="50"/></div> | [shadcn-svelte](https://www.shadcn-svelte.com/) | A port of shadcn/ui components for Svelte, providing accessible and customizable UI components. |
| <div align="center"><img src="https://seeklogo.com/images/G/github-actions-logo-031704BDC6-seeklogo.com.png" width="50"/></div> | [GitHub Actions](https://github.com/features/actions) | GitHub Actions is our CI/CD platform, automating our build, test, and deployment processes. |