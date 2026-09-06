# Desktop Releases

Release automation builds local desktop packages on the corresponding operating system:

- Windows x64 installer
- macOS Intel disk image
- macOS Apple-silicon disk image
- Linux x64 AppImage

The desktop shell disables Node.js access in the interface, enables renderer sandboxing and context isolation, denies permission requests and new windows, blocks non-file navigation, and cancels remote network requests.

The packages are currently unsigned. Signing is intentionally not represented as complete until platform certificates and a protected signing workflow are configured.

Source archives generated automatically by GitHub are also available, but they require Node.js and pnpm to run.
