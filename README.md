# Secure HEIC/HEIF to PNG Converter

[![Nuxt UI](https://img.shields.io/badge/Made%20with-Nuxt%20UI-00DC82?logo=nuxt&labelColor=020420)](https://ui.nuxt.com)

[**Live Demo**](https://fabiencont.github.io/HEIC_to_png_website/)

**Secure, offline HEIC/HEIF to PNG converter running entirely in your browser.**

This tool allows you to convert Apple's High Efficiency Image File Format images to PNG without uploading your data to any server. Your photos never leave your device.

## Features

- **100% Client-side**: All conversions happen locally in your browser.
- **Privacy Focused**: No file uploads, ensuring your personal photos remain private.
- **Fast**: Leverages WebAssembly (WASM) for efficient conversion.

## Credits

This project is powered by [heic-to](https://github.com/hoppergee/heic-to) for client-side HEIC conversion.

## Setup

Make sure to install the dependencies:

```bash
pnpm install
```

## Development Server

Start the development server on `http://localhost:3000`:

```bash
pnpm dev
```

## Production

Build the application for production:

```bash
pnpm build
```

Locally preview production build:

```bash
pnpm preview
```

Check out the [deployment documentation](https://nuxt.com/docs/getting-started/deployment) for more information.
