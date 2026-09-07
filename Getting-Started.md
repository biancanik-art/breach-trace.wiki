# Getting Started

## Browser mode

Install Node.js 22.13 or newer and pnpm, then run:

```bash
git clone https://github.com/biancanik-art/breach-trace.git
cd breach-trace
pnpm install
pnpm dev
```

Open `http://localhost:3000`.

The development server binds to `127.0.0.1`, so it is available only on the current machine unless you deliberately change the configuration.

## Desktop mode

Download the installer for your operating system from the GitHub Releases page:

- Windows x64: `.exe`
- macOS Intel or Apple silicon: `.dmg`
- Linux x64: `.AppImage`

The builds are unsigned. Your operating system may display a trust warning. Verify that the file came from the official repository release before allowing it.

## First case

Import `examples/sample-case.json`, open the **Evidence** tab, and select **Simulate**. Switch among the four attack-pattern tabs to compare their different paths and evidence. The sample uses reserved addresses and synthetic identities.

The `examples/messy-evidence.*` files provide synthetic JSONL, CSV, CEF, syslog, key-value, and plain-text records for normalization testing.
