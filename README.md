# coinche

> Card game

[![CI](https://github.com/Oliboy50/coinche/actions/workflows/ci.yml/badge.svg)](https://github.com/Oliboy50/coinche/actions/workflows/ci.yml)

## User documentation

### Install

#### Local

1. `cp docker-compose.local.yaml docker-compose.override.yaml`
1. Edit `docker-compose.override.yaml` file to setup your environment variables
1. `docker-compose up`
1. Go to [http://localhost:3000](http://localhost:3000)

## Developer documentation

Dependabot pull requests are squash-merged after the CI workflow succeeds. Configure
the CI jobs as required branch protection checks to ensure GitHub also enforces
them for later updates and other merge requirements.

### NodeJS

```shell
# terminal 1
cd client
npm install

# terminal 2
cd server
npm install
npm run dev

# terminal 1
REACT_APP_API_BASE_URL=http://localhost:8000 npm run dev
```

## License

GPLv3 - See [LICENSE.md](LICENSE.md) file.
