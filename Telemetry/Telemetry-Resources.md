This page contains some links to useful resources (tutorials, videos, documentation, etc.) relevant to the languages and tools used in the Telemetry codebase.

### OpenMCT

OpenMCT is NASA's open-source mission control framework which we use for the Telemetry GUI.

- [OpenMCT Tutorial](https://github.com/nasa/openmct-tutorial) - good to work though to understand how OpenMCT works.
- [API documentation](https://github.com/nasa/openmct/blob/master/API.md) - the official API documentation from NASA.
- [OpenMCT User's Guide](https://nasa.github.io/openmct/static/files/Open_MCT_Users_Guide.pdf) - a guide primarily for end-users.

### React

We use React for the controls UI on the RHS of the screen, which allows us to control the pod and add some extra HYPED branding.

- [React Docs](https://react.dev/learn) - the official React documentation from Meta.
- [Vite](https://vitejs.dev/) - frontend tooling which runs our React code.

### TypeScript

Almost all of the Telemetry code is written in a language called TypeScript. TypeScript is a superset of JavaScript - it is essentially JavaScript with types added on top. The TypeScript is then transpiled by the bundler to JavaScript so that it can be run.

- [The TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) - the official TypeScript handbook (very good!).
- [Matt Pocock's YouTube channel](https://www.youtube.com/@mattpocockuk) - Matt's explanations are excellent.
- [Total TypeScript's free tutorials](https://www.totaltypescript.com/tutorials) - comprehensive TypeScript tutorials.

### Turborepo

Telemetry's codebase is a [monorepo](https://en.wikipedia.org/wiki/Monorepo) (meaning we have multiple projects in `/telemetry`). We use a fantastic tool called Turborepo to manage our monorepo and build system.

- [Turborepo Docs](https://turbo.build/repo/docs) - the official docs for Turborepo.