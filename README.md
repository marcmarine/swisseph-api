# Swiss Ephemeris API

An example implementation of the [Swiss Ephemeris](https://github.com/aloistr/swisseph) library in JavaScript and TypeScript for astronomical calculations.

> [!WARNING]
> **This project is no longer the recommended starting point.** It was built when Swiss Ephemeris was the only practical way to get precise planetary positions in JavaScript. That is no longer the case.
>
> For new projects, consider [Alfonsina](https://github.com/marcmarine/alfonsina), an MIT-licensed library for astrological charts that runs on native JavaScript ephemeris engines:
>
> - **Permissive licensing:** Alfonsina (MIT) and its engines (MIT / Apache-2.0) avoid the AGPL-3.0 obligations of Swiss Ephemeris, which require you to publish the source of any network service that uses it, unless you buy a commercial license.
> - **No native modules:** runs unchanged in Node.js, Bun, browsers and workers.
> - **Precision:** up to JPL DE440 level.
> - **Designed for humans and AI agents:** plain string inputs, results as JSON-serializable data, and typed errors and warnings with stable codes and messages.
>
> Swiss Ephemeris remains the reference when you need asteroids, fixed stars or other specialized features. This repository stays available as an example of how to use it.

## Description

This project demonstrates how to integrate and use the Swiss Ephemeris library through a JavaScript API using modern tools.

## Get Started

```bash
bun install
bun dev
```

> [!IMPORTANT]
> **Note for Intel-based Macs:** If you are using a Mac without an Apple Silicon chip, you need to rebuild the native module manually because `@swisseph/node` does not provide a prebuild for this architecture:
>
> ```bash
> cd node_modules/@swisseph/node && npm run build
> ```

Visit [http://localhost:1234](http://localhost:1234) to view the project.

### Workspaces

This project uses [Bun workspaces](https://bun.sh/docs/install/workspaces). The root contains the server, and the `browser` folder contains a browser-based example.

Available scripts:

- `bun dev` — Start the server in development mode.
- `bun run dev:browser` — Start the browser workspace in development mode. _(Due to a Bun workaround, use `start:browser` for now.)_
- `bun run dev:all` — Start both the server and browser in parallel.
- `bun run start:browser` — Build and serve the browser workspace.

### Browser Example

The `browser` folder contains a built example of using the **Swiss Ephemeris directly in the browser** via [`@swisseph/browser`](https://github.com/swisseph-js/swisseph). It demonstrates how to perform astronomical calculations on the browser side without a server 🚀.

### Docker

Build the Docker image:

```bash
docker build --pull -t swisseph-api .
```

Run the container:

```bash
docker run -p 3000:3000 swisseph-api
```

## Versions

- **Current**: Uses [@swisseph/node](https://github.com/swisseph-js/swisseph) for astronomical calculations.
- **v1 (sweph)**: The first version used the [sweph](https://github.com/timotejroiko/sweph) library by [timotejroiko](https://github.com/timotejroiko). See the [`sweph-version`](https://github.com/marcmarine/swisseph-api/tree/sweph-version) branch.

## License

This project uses the Swiss Ephemeris library, subject to [AGPL-3.0](LICENSE).

## Credits

Astrodienst AG for the original [Swiss Ephemeris](https://github.com/aloistr/swisseph) library.

[timotejroiko](https://github.com/timotejroiko) for the original JavaScript binding of Swiss Ephemeris.

[@swisseph/node](https://github.com/swisseph-js/swisseph) for the current JavaScript/TypeScript binding of Swiss Ephemeris.

This project was bootstrapped with [Bun](https://bun.com/docs/installation).
