# Giantle: Tycoon

**Build companies. Design technology. Bring devices to life.**

A creative technology sandbox inspired by Devices Tycoon. Create virtual companies, design hardware, develop software and test your inventions in a browser.

## Getting started

Install [Bun](https://bun.sh), then:

```sh
git clone https://github.com/Reaccionador2Jeje/Giantle-Tycoon.git
cd Giantle-Tycoon
bun run dev
```

Open http://localhost:3000.

## Features

- Company creation and switching
- Configurable hardware prototypes
- Virtual desktop and HTML/JavaScript applications
- Simulated benchmarks, research, factories, inventory and sales
- Creative and economic modes
- Corporate poster design and PNG export
- Local saves and .giantle import/export

## Roadmap

- Detailed 3D hardware editor and custom components
- Advanced OS designer and virtual filesystem
- Real machine emulation
- Autonomous competitors
- Cloudflare Pages hosting

## Deployment

Static site: select main, no framework, build command `mkdir -p dist && cp index.html dist/`, output directory `dist`.

## Current limitations

Hardware and benchmarks are simulated; native operating systems are not yet emulated. Saves are local. Browser and automated tests remain pending.
