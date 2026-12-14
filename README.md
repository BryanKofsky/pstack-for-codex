# PStack for Codex 0.3.3

This release fixes Poteto hook launch under Windows PowerShell and CMD. The marketplace installs the [PStack plugin](plugins/pstack-for-codex/) from a dedicated subdirectory. Git checkout metadata stays outside the installed bundle, and the release uses LF for text files so checkout settings do not change the approved bundle’s bytes.

```sh
codex plugin marketplace add https://github.com/BryanKofsky/pstack-for-codex.git --ref codex/pstack-0.3.3-public
codex plugin add pstack-for-codex@pstack-for-codex-local
```

For an existing installation, select the new release ref through the supported marketplace controls. Review the updated PStack hooks in Codex Desktop under **Settings → Hooks**. Codex still requires a new review when the hook definition or installed bundle changes.

See the [plugin guide](plugins/pstack-for-codex/README.md) for skills and usage, and the [license](plugins/pstack-for-codex/LICENSE) for distribution terms.
