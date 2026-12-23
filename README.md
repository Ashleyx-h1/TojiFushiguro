# Toji Fushiguro

A portable, web-based proxy tool for web security testing and bug bounty hunting.

Inspired by Burp Suite Professional, Toji Fushiguro aims to make web security testing accessible, especially for users who rely on Android devices.

## Features

- **HTTP History** — Inspect captured HTTP requests and responses.
- **Intercept, Repeater & Intruder** — Capture, modify, resend, and automate HTTP requests.
- **Sitemap & Scope** — Discover endpoints and manage testing targets.
- **Bug Hunter & JS Miner** — Scan for potential vulnerabilities and analyze JavaScript files.
- **Auth Matrix** — Test access controls across users and roles.
- **Decoder & Comparer** — Encode, decode, and compare data.
- **Workflows** — Organize testing tasks.
- **Match & Replace** — Modify requests and responses automatically.
- **Dashboard & Settings** — Review findings and configure the tool.

## Android Setup

1. Install [Termux](https://github.com/termux/termux-app).
2. Set up the required dependencies and run Toji Fushiguro in Termux.
3. Use a compatible browser, such as Firefox Nightly or Lemur Browser.
4. Install a proxy extension, such as FoxyProxy or PwnFox.
5. Configure the browser proxy to point to the address and port used by Toji Fushiguro.
6. For HTTPS interception, install the tool's CA certificate and configure the browser to trust it.

**Note:** Android compatibility and the complete setup have not been fully verified. Browser proxy support and certificate requirements may vary.

## Status

Work in progress. Tested on Linux and reported to run on Android via Termux. Some features and Android compatibility still require further testing.

## Disclaimer

For authorized security testing only. Use responsibly and only against targets you have permission to test.
