# ManhwaRead Community Extensions

A community-maintained directory of **Paperback 0.8** source extensions that work
with [ManhwaRead](https://manhwa-read.mciut.fr/) — think of it as Stremio's
community addons, but for manhwa/manhua/manga.

> [!IMPORTANT]
> These extensions are **community-run and are not affiliated with, hosted by, or
> endorsed by ManhwaRead**. ManhwaRead is a reader and catalog that ships with no
> content of its own — it only provides the [docs to build extensions](https://manhwa-read.mciut.fr/docs/extensions).
> What you install is your choice and your responsibility.

## 📚 Browse & install

Open the directory and click **Add to ManhwaRead** on any repository:

👉 **https://amintt2.github.io/manhwaread-community-extensions/**

Or, in ManhwaRead, go to **Extensions** and paste a repository URL.

## ➕ Add a repository to the directory

The directory is just [`docs/repos.json`](docs/repos.json). To add a source repo:

1. Fork this repo.
2. Add an entry to the `repos` array in `docs/repos.json`:
   ```json
   {
     "name": "My Sources",
     "description": "What sites this repo covers.",
     "url": "https://your-user.github.io/your-repo/0.8",
     "contentHint": "sfw"
   }
   ```
   - `url` is the page hosting `versioning.json` (the Paperback repo root).
   - `contentHint` is one of `sfw`, `mixed`, `nsfw`.
3. Open a pull request.

ManhwaRead fetches `repos.json` directly, so once merged your repo shows up in the
in-app directory **without a site redeploy**.

## 🛠️ Build your own extension

ManhwaRead runs Paperback 0.8 bundles as-is, and also supports a tiny single-file
**native** format. Full reference:

👉 **https://manhwa-read.mciut.fr/docs/extensions**

## 💬 Community

Join the Discord to share sources and get help: https://discord.gg/PfJD24Yutx

## ⚖️ Disclaimer

This repository is a directory of links only. It hosts no copyrighted content.
Each linked repository is maintained by its own author. Rights holders should
contact the relevant repository's maintainer, or see ManhwaRead's takedown page.
