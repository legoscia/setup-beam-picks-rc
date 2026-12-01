# setup-beam picks a release candidate

The [documentation](https://github.com/erlef/setup-beam#pre-release-versions) for setup-beam
states that pre-release versions are opt-in, and that version ranges such as `> 0`
exclude pre-releases.

However, with `elixir-version: '> 0'`, `erlef/setup-beam` installs
the `v1.21` branch build (currently Elixir 1.21.0-rc.0) instead of the
latest release, 1.20.5.

The branch build `v1.21` is listed in https://builds.hex.pm/builds/elixir/builds.txt,
is not one of setup-beam's known branches (`main`, `master`, `maint`), and gets
coerced by semver to `1.21.0`, which then satisfies `> 0` as a release version.

To reproduce, run the "Reproduce setup-beam picking a release candidate" workflow
from the Actions tab ("Run workflow").

Output from [the job](https://github.com/legoscia/setup-beam-picks-rc/actions/runs/46617710797/job/142539059570):

```
Erlang/OTP version: OTP-29.1.3
Elixir version: v1.21-otp-29
Erlang/OTP 29 [erts-17.1.2] [source] [64-bit] [smp:4:4] [ds:4:4:10] [async-threads:1] [jit:ns]

Elixir 1.21.0-rc.0 (eaad846) (compiled with Erlang/OTP 29)
```
