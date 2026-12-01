# Cockpit Tailscale

[![License: LGPL-2.1](https://img.shields.io/badge/License-LGPL--2.1-blue.svg)](./LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D20-green.svg)](https://nodejs.org)
[![PatternFly](https://img.shields.io/badge/PatternFly-6-blue.svg)](https://www.patternfly.org)

A [Cockpit](https://cockpit-project.org) application to manage
[Tailscale](https://tailscale.com) on the local machine.

![Screenshot](./docs/screenshot.png)

## Features

* Connect / disconnect from the tailnet, including the login flow
* Full client configuration (`tailscale set`) in one dialog:

![Configuration dialog](./docs/screenshot2.png)

  Tailscale SSH, Accept DNS, Accept subnet routes, Shields up,
  exit node selection and advertisement, hostname override and
  automatic updates.
* Peers table with search, sorting and expandable details, plus
  capability badges per peer: SSH, exit node offers, advertised
  subnets and key expiry (days remaining, or disabled).

Requires **Tailscale >= 1.34** (for `tailscale set`) and Cockpit >= 137.

## Requirements

* Tailscale >= 1.34
* Cockpit >= 137
* Node.js >= 20
* npm >= 9

## Installation

### From source

```bash
$ git clone https://github.com/Nicolazroyale/cockpit-tailscaled.git
$ cd cockpit-tailscaled
$ npm install
$ npm run build
$ make devel-install
```

After linking, reload Cockpit (log out and back in the first time).
`make devel-uninstall` removes the link again.

### Packaging

```bash
$ make dist    # release source tarball
$ make rpm     # binary RPM (requires rpmbuild, e.g. on Fedora/RHEL)
```

## Development

```bash
$ npm install
```

| Command | Description |
|---|---|
| `npm run build` | production build into `dist/` |
| `npm run watch` | development build with watch mode |
| `npm run check` | lint + typecheck + unit tests |
| `npm run lint` | ESLint over `src/` |
| `npm run typecheck` | TypeScript type checking |
| `npm run test:unit` | unit tests |
| `make devel-install` | symlink `dist/` into `~/.local/share/cockpit/tailscale` |

## License

LGPL-2.1-or-later, see [LICENSE](./LICENSE).

Based on the repository
[gbraad/cockpit-tailscale](https://github.com/gbraad/cockpit-tailscale)
by [Gerard Braad (@gbraad)](https://github.com/gbraad).
