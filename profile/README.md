<p align="center">
  <img src="https://raw.githubusercontent.com/echo-and/echo/main/assets/images/Icon.png" alt="Echo" width="96" height="96">
</p>

<h1 align="center">Echo</h1>

<p align="center">
  Lightweight, blazing-fast software for managing local Docker environments.
</p>

<p align="center">
  <a href="https://github.com/echo-and/echo/releases">Download</a>
  ·
  <a href="https://github.com/echo-and/echo">Source</a>
  ·
  <a href="https://github.com/echo-and/echo/issues">Issues</a>
</p>

## What We Build

Echo is a native desktop app for developers who want a fast, visual way to manage local Docker workflows without living in the terminal.

It helps you inspect containers, images, volumes, and networks; monitor live metrics; stream logs; and open interactive shell sessions from one focused interface.

## Echo App

- Native desktop foundation built with Rust and GPUI
- Local Docker management through Docker defaults, Docker contexts, `DOCKER_HOST`, and custom TCP entrypoints
- Visual workspace for containers, Compose services, images, volumes, and networks
- Live CPU, memory, network, disk, uptime, and restart-status metrics
- Container actions for start, stop, restart, pause, resume, remove, logs, shells, and exposed ports
- Light and dark themes, localization, and display preferences

## Repositories

- [`echo`](https://github.com/echo-and/echo): the main desktop application
- [`echo-website`](https://github.com/echo-and/echo-website): product website, documentation, changelog, and legal pages

## Status

Echo is under active development. The current releases focus on local Docker workflows and portable unsigned builds for macOS, Linux, and Windows.

Future work includes smoother packaging, signed installers, notarized macOS builds, deeper resource inspection, more import/export workflows, and additional Docker-compatible connection targets.

## License

Echo is distributed under the Business Source License 1.1. See the license in the main repository for details.
