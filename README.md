# Fichero labelprinter

Prototype for printing labels from ChatGPT on a Fichero 5836 via Chrome on Android.

## Status

The original open-source web app at https://0xmh.github.io/fichero-printer/ has successfully connected to and printed on the user's device. This repository is a new project; Bluetooth printing from this custom page is **not yet implemented or tested**.

## Goal

Accept label content through a URL query parameter, e.g. `?text=UITVULPLAATJES`, render a preview, and print via Web Bluetooth using the existing Fichero protocol implementation.

## Security

No credentials, API keys or personal data should be committed. GitHub Pages is public; do not include private information in label links.

## Next steps

1. Adapt the open-source Fichero printer implementation (check its license and attribution).
2. Add URL query parameter parsing and label layout.
3. Test Bluetooth print from Chrome on Android.
4. Enable GitHub Pages in repository settings.
