# kestrel-public

Samuel's public Kestrel plugin marketplace: personal plugins that are fine for anyone to see and install.

- Private personal plugins go in `kestrel-plugins-private`.
- Work plugins (for The AME Group) go in `kestrel-msp-ame`.

Never mix them. Before a plugin moves here, check that it holds nothing private: no account names, internal URLs, customer data or keys.

## Add it to Kestrel
In Customize → Plugins → Add marketplace, enter the git URL `https://github.com/samuelkampf/kestrel-plugins-public`.

## Layout
Same as the private repo:
- `plugins/<name>/` for each plugin
- `.claude-plugin/marketplace.json` listing them
- `shared/` for kits vendored into plugins
- `tests/` for offline tests (`node --test "tests/**/*.test.mjs"`)

No plugins yet.
