# dmbridge

[![version](https://img.shields.io/badge/version-2.4.1-blue)](package.json)
[![release](https://github.com/twocentinc/dmbridge/actions/workflows/release.yml/badge.svg)](https://github.com/twocentinc/dmbridge/actions/workflows/release.yml)
[![docs](https://img.shields.io/badge/docs-twocents-blue)](https://oss.twocents.com/docs/dmbridge/)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

dmbridge gives scripts and agents JSON commands for XChat and Instagram direct
messages. It runs on your machine and connects directly to each platform.
It is free and open source under the MIT license.

**[Read the documentation](https://oss.twocents.com/docs/dmbridge/)** ·
[Download the latest release](https://github.com/twocentinc/dmbridge/releases/latest) ·
[Read the agent guide](https://oss.twocents.com/docs/dmbridge/agents/)

## Start here

- [Install dmbridge and connect an account](https://oss.twocents.com/docs/dmbridge/getting-started/)
- [Set up X](https://oss.twocents.com/docs/dmbridge/providers/x/)
- [Set up Instagram](https://oss.twocents.com/docs/dmbridge/providers/instagram/)
- [Reply to an X message and download its image](https://oss.twocents.com/docs/dmbridge/workflow/)
- [Browse the CLI reference](https://oss.twocents.com/docs/dmbridge/reference/cli/)
- [Browse the JSON schemas](https://oss.twocents.com/docs/dmbridge/reference/schemas/)
- [Develop and test dmbridge](https://oss.twocents.com/docs/dmbridge/contributing/development/)

Use `dmbridge --help` for command discovery and `doctor --schema <name>` for
machine-readable request and result contracts.

dmbridge normally refreshes X OAuth credentials automatically. If another
integration handles refreshes, import its complete credential with
`refreshMode: "external"` to prevent dmbridge from refreshing it. See the
[X provider guide](https://oss.twocents.com/docs/dmbridge/providers/x/#externally-managed-oauth-credentials).

## License

MIT
