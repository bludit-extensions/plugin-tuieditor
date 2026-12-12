# TOAST UI Editor for Bludit

Markdown editor with a live WYSIWYG preview. Content is saved as Markdown, so keep the site's Markdown parser enabled.

## Install

From the Bludit admin panel: **Plugins → Add a plugin**, then look for it in
the plugins directory.

To install a specific version by hand, download `tuieditor.zip` from the
[releases](../../releases) and unpack it into `bl-plugins/` so the files end up
in `bl-plugins/tuieditor/`.

## Releasing

The version follows the bundled TOAST UI Editor, `2.5.4`. A change to the plugin alone
without a new TOAST UI Editor adds a suffix: `2.5.4-1`, `2.5.4-2`.

Bump `version` in `metadata.json`, then push a tag with the same version. The
release workflow builds `tuieditor.zip` and attaches it:

```bash
git tag v2.5.4-1
git push origin v2.5.4-1
```

Then open a pull request in [bludit/plugins](https://github.com/bludit/plugins)
updating `version` and `download` in `plugins/tuieditor.json`.

## Licence

The plugin is MIT. TOAST UI Editor is MIT, see <https://ui.toast.com/tui-editor/>. It stays on 2.5.4 on purpose, see `notes` in `metadata.json`.
