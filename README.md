# Cogniflex website

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

The future website of Cogniflex. **It is not functional yet**: the project is set up, but the only page is a placeholder. For now, use the [browser extension](https://github.com/cogniflex-ai/extension) ([latest release](https://github.com/cogniflex-ai/extension/releases/latest)) or the [service API](https://github.com/cogniflex-ai/service).

## Planned

- Landing page that explains what Cogniflex does and where its limits are
- Page to paste text or upload an image and see the verdict with its evidence
- Extension download and API documentation
- Accounts with API keys and usage

## Development

You need Node 24 and yarn 1.

```bash
yarn install
yarn dev          # development server
yarn build        # type check and production build in dist/
yarn lint
yarn format:check
```

Built with React, TypeScript and Vite. The website is not part of the Docker Compose stack yet.
