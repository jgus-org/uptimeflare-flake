# Upstream and distributed artifacts

| Artifact                                                                                                                          | Licence & Notifications                                                                                                                                              |
| --------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| This flake: `flake.nix`, `pin.nix`, and these documents — the selection that names upstream by URL, revision and hash             | [MIT](LICENSE.md)                                                                                                                                                    |
| [UptimeFlare](https://github.com/lyc8503/UptimeFlare) at the pinned commit, which `packages.default` (`packages.src`) is verbatim | [Apache-2.0](https://github.com/lyc8503/UptimeFlare/blob/c4712733d7f19961bc0c128b76a66f2f7cac00d3/LICENSE), inside the store path itself; upstream ships no `NOTICE` |

This output is a copy of the work rather than a name for it, so serving the store path from a binary cache is a redistribution under Apache-2.0; the pin tracks the default branch, so a bump moves which Apache-2.0 tree the store path holds without changing its terms.
