# Build environment

**Compile applications with one shared toolchain.**

`mwaeckerlin/build` provides compilers and language tools for build stages in multi-stage Dockerfiles. Build commands run as the unprivileged user `coder` in `/app`.

The image is based on [mwaeckerlin/very-base](https://github.com/mwaeckerlin/very-base) and includes a C and C++ toolchain with autotools, git, gpg, curl, Node.js from Alpine's `nodejs-current` package with npm and yarn, Python with pip, PHP, Ruby and upx. The build argument `PACKAGES` replaces that list. The image is published for `linux/amd64` and `linux/arm64`.

## Image authors

This is a **build-only image**. Use a runtime base such as [mwaeckerlin/scratch](https://github.com/mwaeckerlin/scratch) for the final production stage, and copy only the application and its required libraries into it.

`${BUILD_USER}` (`coder`) owns build output; `${RUN_USER}` identifies the separate runtime user. The runtime user cannot overwrite files owned by the build user. [mwaeckerlin/scratch](https://github.com/mwaeckerlin/scratch) documents the inherited variables.

`PATH` searches the system directories before the relative directory `node_modules/.bin` and the absolute directory `/app/node_modules/.bin`. Build steps can call locally installed Node.js tools by name, while commands present in the earlier system directories take precedence.

### Build stage

The final stage copies the output of the build stage:

```Dockerfile
FROM mwaeckerlin/build AS build
ADD --chown=${BUILD_USER} . .
RUN make

FROM mwaeckerlin/scratch AS production
COPY --from=build /app/output /app/output
```

See also: [mwaeckerlin/nodejs-build](https://github.com/mwaeckerlin/nodejs-build)

## Development

```bash
npm run build
npm test
```

`npm test` checks the feature register ([FEATURES.md](FEATURES.md), [TESTS.md](TESTS.md)), checks the pipeline contract `tests/pipeline-contract.sh` and runs the image contract `tests/config-contract.sh`. `npm test` does not build the image itself; it tests the image of the last `npm run build`. The image is built and published by the reusable workflow of [mwaeckerlin/scratch](https://github.com/mwaeckerlin/scratch#publishing-on-docker-hub).

The build stages and publication are described in [ARCHITECTURE.md](ARCHITECTURE.md).
