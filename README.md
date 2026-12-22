# SimplyIdP releases and documentation

This branch (`latest`) is the site `info.simplyidp.com`.

- `release/manifest.json` and `release/manifest.json.minisig` describe the newest release; the
  tarballs it lists are the assets of the matching GitHub release. Nodes check the signature on the
  manifest before they trust anything it says.
- `docs/` holds the documentation as Markdown, one folder per category; the site lists whatever
  `.md` files are there. Anyone allowed to commit here can add, change or remove a page.
- Everything else (`index.html`, `_app/`, ...) is the built site, replaced by `release.py publish-site`.
