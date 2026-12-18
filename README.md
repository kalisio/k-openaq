# k-openaq

[![Latest Release](https://img.shields.io/github/v/tag/kalisio/k-openaq?sort=semver&label=latest)](https://github.com/kalisio/k-openaq/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A [Krawler](https://kalisio.github.io/krawler/) based service to download data from [OpenAQ](https://openaq.org)


> [!IMPORTANT]
> This job has moved to the [`krawler-ekosystem`](https://github.com/kalisio/krawler-ekosystem) monorepo.
>
> Please use and follow the version maintained in [`packages/krawler-openaq`](https://github.com/kalisio/krawler-ekosystem/tree/master/packages/krawler-openaq) from now on.
>
> This repository is no longer maintained.


<details> <summary>Legacy documentation</summary>

## Description

The **k-openaq** allows to download **OpenAQ** data for a given list of countries.

The available parameters are:
* `pm25`: particulate matter PM255
* `pm10`: Particulate matter PM10
* `so2`: Sulphur dioxide
* `no2`: Nitrogen dioxide
* `o3`: Ozone
* `co`: Carbon monoxide

The job relies on the [OpenAQ API v3.0](https://docs.openaq.org/api).

> [!NOTE]
> See the [Countries](https://docs.openaq.org/resources/countries) documentation to learn how to obtain the list of countries.

> [!WARNING]
> Since the API version 3, it is required to get an [API Key](https://docs.openaq.org/using-the-api/quick-start).

## Configuration

### locations

| Parameter | Description |
|---|---|
| `API_KEY` | the API Key. |
| `COUNTRIES` | a list specifying the countries to be taken into account. By default:  `22,129` |
| `LOOKBACK_PERIOD` |The period, starting from now, that determines when a location becomes invalid. By default `P3M`. |
| `DB_URL` | the database url. By default: `mongodb://localhost:27017/openaq` |

### measurements

| Parameter | Description |
|---|---|
| `API_KEY` | the API Key. |
| `LOOKBACK_PERIOD` | The period, starting from now, that determines when a measurement has to be ignored. By default `PT3H`. |
| `DELAY`| The delay in milliseconds to wait before executing the next request to the API. Default is `1200`. |
| `TTL` | The retention period in seconds of the data. By default: `7 * 24 * 60 * 60` (7 days) |
| `TIMEOUT` | the job timeout in milliseconds. By default: `3600000` (1 hour)|
| `DB_URL` | the database url. By default: `mongodb://localhost:27017/openaq` |
| `DEBUG` | Enables debug output. Set it to `krawler*` to enable full output. By default it is undefined. |

## Deployment

We personally use [Kargo](https://kalisio.github.io/kargo/) to deploy the service.

## Contributing

Please refer to [contribution section](./CONTRIBUTING.md) for more details.

</details>

## License

Licensed under the [MIT license](LICENSE).

Copyright (c) 2017-present [Kalisio](https://kalisio.com)


<a href="https://kalisio.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://kalisio.github.io/kalisioscope/kalisio/kalisio-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://kalisio.github.io/kalisioscope/kalisio/kalisio-logo-light.svg">
    <img alt="Kalisio" src="https://kalisio.github.io/kalisioscope/kalisio/kalisio-logo-light.svg" height="96">
  </picture>
</a>
