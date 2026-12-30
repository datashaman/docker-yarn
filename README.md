# docker-yarn

A Docker image for Node.js with [Yarn](https://classic.yarnpkg.com) installed from Yarn's Debian package repository.

## Build and use

```sh
docker build -t node-yarn .
docker run --rm -v "$PWD":/app -w /app node-yarn yarn install
```

## Status

Unmaintained since 2019, and it may no longer build on current Node.js images. For new projects, start from the official `node` image instead.
