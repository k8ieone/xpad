# k8ieone/xpad

Downstream fork of [paroj/xpad](https://github.com/paroj/xpad).

## Features

- all the improvements from [paroj/xpad](https://github.com/paroj/xpad)
- coexistence with [xone](https://github.com/dlundqvist/xone), just like [forkymcforkface/xpad-noone](https://github.com/forkymcforkface/xpad-noone)
- Xbox 360 Wireless Controller battery level reporting
- more to come?

---

This branch (`ci`) only holds the automation. The code lives elsewhere:

| Branch | Contents |
| --- | --- |
| `master` | An exact copy of `paroj/xpad` master. No commits here. |
| `custom` | `master` plus my changes and an Arch `PKGBUILD`. |
| `ci` | This branch. The default branch, so that scheduled workflows run. |

`.github/workflows/sync.yml` runs daily. It fast-forwards `master` from
paroj/xpad, rebases `custom` onto it in a scratch branch (`custom-next`),
builds the module against the current and LTS Arch kernels, and if it passes
updates `custom`. If the rebase conflicts or the build fails nothing is
published and an issue is opened.
