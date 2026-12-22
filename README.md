# Get Community Roots | Core Library

[![license-badge]](https://github.com/getcommunity/roots#license)

[license-badge]: https://img.shields.io/github/license/getcommunity/roots

A core library of shared packages and applications maintained by Get Community, Inc.

## Core Repositories

| Name                                                                                       | Local Readme                       | Description                                                                   |
| :----------------------------------------------------------------------------------------- | :--------------------------------- | :---------------------------------------------------------------------------- |
| [@getcommunity/gc-aws-stack](https://github.com/GetCommunity/gc-aws-stack)                 | [`./aws`](./aws/README.md)         | Pulumi stack code for managing the GC AWS infrastructure.                     |
| [@getcommunity/docs](https://github.com/getcommunity/docs)                                 | [`./docs`](./docs/README.md)       | A collection of documentation notes compiled over the years (needs cleaning). |
| [@getcommunity/uci-edu-data-science](https://github.com/GetCommunity/uci-edu-data-science) | [`./uci-edu`](./uci-edu/README.md) | UCI Extensions Data Science Certificate lessons, readings, projects, etc.     |

## Data Processing Libraries

| Name                                                                     | Local Readme                         | Description                                                                                                                                              |
| :----------------------------------------------------------------------- | :----------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [@getcommunity/gc-data](https://github.com/getcommunity/gc-data)         | [`./data`](./data/README.md)         | OLD data processing library for handling GC data operations for media platforms. DO NOT work on this lib; use the `gc-data-etl` lib for new development. |
| [@getcommunity/gc-data-etl](https://github.com/getcommunity/gc-data-etl) | [`./data-etl`](./data-etl/README.md) | NEW data library for processing and loading data pipelines and routine operations for media platform data.                                               |

## Packages

| Name                                                                                                       | Local Readme                                                                                   | Version                                                                                     | Description                                                                                                        |
| :--------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------- |
| [@getcommunity/client-styleguides](https://github.com/getcommunity/client-styleguides)                     | [`./packages/client-styleguides`](./packages/client-styleguides/README.md)                     | ![npm version](https://img.shields.io/npm/v/@getcommunity/client-styleguides.svg)           | Core utilities and [Tailwindcss](https://tailwindcss.com/) plugins for clients' style guides: colors, fonts, etc.  |
| [@getcommunity/gc-validators](https://github.com/getcommunity/gc-validators)                               | [`./packages/gc-validators`](./packages/gc-validators/README.md)                               | ![npm version](https://img.shields.io/npm/v/@getcommunity/gc-validators.svg)                | [ValiBot](https://valibot.dev/) shared schema and type definitions across the gc applications stack.               |
| [@getcommunity/gcemail](https://github.com/getcommunity/gcemail)                                           | [`./packages/gcemail`](./packages/gcemail/README.md)                                           | N/A                                                                                         | An application for building, compiling and creating UTM link segmented custom HTML/MJML emails.                    |
| [@getcommunity/strapi-blocks-solid-renderer](https://github.com/getcommunity/strapi-blocks-solid-renderer) | [`./packages/strapi-blocks-solid-renderer`](./packages/strapi-blocks-solid-renderer/README.md) | ![npm version](https://img.shields.io/npm/v/@getcommunity/strapi-blocks-solid-renderer.svg) | SolidJS implementation of the [Strapi Blocks Renderer](https://github.com/strapi/blocks-react-renderer).           |
| [@getcommunity/ts-kit](https://github.com/getcommunity/ts-kit)                                             | [`./packages/ts-kit`](./packages/ts-kit/README.md)                                             | N/A                                                                                         | A [Shadcn GitHub Registry](https://ui.shadcn.com/docs/registry/github) containing common application config files. |

## Apps

| Name                                                                               | Local Readme                                                   | Description                                                                                                                                                               |
| :--------------------------------------------------------------------------------- | :------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [@getcommunity/gc-strapi](https://github.com/getcommunity/gc-strapi)               | [`./apps/backend`](./apps/backend/README.md)                   | The backend app code powering [cms.GetCommunity.com](https://cms.getcommunity.com/).                                                                                      |
| [@getcommunity/gc-www](https://github.com/getcommunity/gc-www)                     | [`./apps/frontend`](./apps/frontend/README.md)                 | The frontend app code powering [www.GetCommunity.com](https://www.getcommunity.com/).                                                                                     |
| [@getcommunity/gc-www-2](https://github.com/getcommunity/gc-www-2)                 | [`./apps/frontend-solid2`](./apps/frontend-solid2/README.md)   | The SolidJS 2.X new staged version of frontend app code powering [dev.GetCommunity.com](https://dev.getcommunity.com/).                                                   |
| [@getcommunity/gcft-interactive](https://github.com/getcommunity/gcft-interactive) | [`./apps/gcft-interactive`](./apps/gcft-interactive/README.md) | GC Fly Tours interactive content popups frontend app code powering [interactive.gcflytour.com](https://interactive.gcflytour.com/gc-fly-tour/unused/acf-vertical-panels). |

## Other Folders

- [content](./content/) is hidden from the git repo, but exists on Joey's machine and contains mostly all the content used to build the frontend/backend applications.
- [journal](./journal/) contains a list of date named markdown files (`YYYY-MM-DD.md` or `YYYY-MM-DD-topic-slug.md`) used to track misc. meeting notes and note entries on high level tasks/projects.

## Documentation

For additional information please contact our lead developer [Joey Grable](https://github.com/joeygrable94). Visit our company website to learn more about [Get Community, Inc.](https://getcommunity.com) products and services.

## Contributing

Before contributing please refer to [CONTRIBUTING.md](./CONTRIBUTING.md).

## Acknowledgment

Created by [Joseph Grable @JoeyGrable94](https://github.com/joeygrable94/) for [Get Community, Inc.](https://github.com/getcommunity/).

## License

This project is not licensed for resuse. See [License](./LICENSE.md).
