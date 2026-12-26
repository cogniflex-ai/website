# Cogniflex website

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![GitHub Org](https://img.shields.io/badge/GitHub-cogniflex--ai-181717?logo=github&logoColor=white)](https://github.com/cogniflex-ai)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-cogniflex-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/cogniflex)

The future website of Cogniflex. **It is not functional yet**: the project is set up, but the only page is a placeholder. For now, use the [browser extension](https://github.com/cogniflex-ai/extension) ([latest release](https://github.com/cogniflex-ai/extension/releases/latest)) or the [service API](https://github.com/cogniflex-ai/service).

## Planned

- Landing page that explains what Cogniflex does and where its limits are
- Page to paste text or upload an image and see the verdict with its evidence
- Extension download and API documentation
- Accounts with API keys and usage

## Related repositories

- [cogniflex-ai/extension](https://github.com/cogniflex-ai/extension) - browser extension ([download latest release](https://github.com/cogniflex-ai/extension/releases/latest))
- [cogniflex-ai/service](https://github.com/cogniflex-ai/service) - backend API service
- [cogniflex-ai/training](https://github.com/cogniflex-ai/training) - model training pipeline
- [Hugging Face](https://huggingface.co/cogniflex) - models and datasets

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

## License

Licensed under the [GNU General Public License v3.0](LICENSE).

