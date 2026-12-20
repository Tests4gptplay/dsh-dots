# DSH Dots

Use [ChatGPT Dots](https://chatgpt.com/dots/home) directly inside DeepSeek Harness. Desktop preloads Dots at startup, keeps the webpage and its state when switching DSH panels, and offers Reload and Open in browser controls.

The toolbar and ring icon adapt to DSH's light and dark themes, with Chinese and English interface text. Sign in to ChatGPT on the official website.

**Login retention (Desktop):** Open **DSH Settings → Dots Login Retention** to check status, apply, or restore the Dots-specific persistent browser setup.

## Install DSH Dots 1.0.14 (classic edition)

In DeepSeek Harness, open **Plugins → Add plugin** and enter this pinned branch in the package name or address field:

```text
github:Tests4gptplay/dsh-dots#v1.0.14
```

Open **DSH Dots** in the sidebar and sign in on the official ChatGPT page. Manage Desktop login retention in DSH Settings.

[Project and installation](https://github.com/Tests4gptplay/dsh-dots) · [Release notes](https://github.com/Tests4gptplay/dsh-dots/releases) · [Issues](https://github.com/Tests4gptplay/dsh-dots/issues)

1.0.14 fixes login-retention repair failing while Windows still holds the installation archive during shutdown; application continues after the lock is released.

## License

The project's own work, where it has the right to relicense, is available under [MIT + NO CLAUDE (MITNC-1.0)](LICENSE). Third-party material keeps its original license, and prior MIT releases retain their original terms.
