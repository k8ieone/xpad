# k8ieone/xpad

Downstream fork of [paroj/xpad](https://github.com/paroj/xpad).

This branch (`ci`) only holds the automation. The code lives elsewhere:

| Branch | Contents |
| --- | --- |
| `master` | An exact copy of `paroj/xpad` master. Never commit here. |
| `custom` | `master` plus my changes: the xpad-noone rename, Xbox 360 wireless battery status, and an Arch `PKGBUILD` in `packaging/arch/`. |
| `ci` | This branch. The default branch, so that scheduled workflows run. |

`.github/workflows/sync.yml` runs daily. It fast-forwards `master` from
paroj/xpad, rebases `custom` onto it in a scratch branch (`custom-next`),
builds the module against the current and LTS Arch kernels, and only then
moves `custom`. If the rebase conflicts or the build fails nothing is
published, and the failed run is the notification.

The workflow lives here, not on `custom`, because the built-in `GITHUB_TOKEN`
may not push commits that touch `.github/workflows/`, and a rebase rewrites
every commit on `custom`.
