# Towards Substrate 2.0

Owners: Ben (@gnunicorn), Martin (@s3krit)

[Accepted blockers past freeze in #4961](https://github.com/paritytech/substrate/issues/4961)

## Conditions apply

This is an API-stability release, of a still experimental software framework. We do not expect this to be ready for production as is, but it is a great baseline to build upon, and future releases will have documentation upon how to upgrade seamlessly.

### 2.0 will not be
having any stability guarantees beyond our commitment to adhere to [semver](https://semver.org/): an update from any minor within 2.x will not break your build. HOWEVER, it still might change internals and thus storage data without automatic migrations yet. A 2.x minor upgrade might still mean you have incompatible chains or networks between releases. Release notes will inform you whether that would be the case.

## Goals

 - Get everything ready for a 2.0 release. In particular:
     - crates.io release procedure
     - automatic tooling for releases
     - getting documentation, API docs and DevHub up to date
 - make an effort to stabilize on the way towards the release
 - Communicate externally, as well as internally, that we are on the way to stabilize for 2.0

## Path to the release

The classic: `Alpha -> Beta -> Release`.

The corresponding commit is tagged accordingly

### Alpha
We feature-freeze substrate `master` at noon Feb 21st 2020 (Berlin time). After that time only bug- and documentation-fixes, CI/Automatizing-Tooling-PRs and the already known blockers will be merged. Only PRs that fix security issues and PRs of extreme high severity may change the externally exposed API or rename crates from this point forward.

There might be multiple alpha releases on a rolling bases until all known blockers are merged and the automatic tooling is in place and expected to work. Alpha releases have the proposed version number for each create and the suffix `-alpha.` with a steadily increasing number, starting with `alpha.1`. All crates are released with the same suffix, even if there were no changes between releases for it.

### Beta
At this point, the releasing switches to the beta-stage. After this point, only bug-, automation- and documentation-fixing PRs are merged. The goal of this phase is to stabilize the system, run the network, report and fix last minute bugs. No PR should alter the public API at this point.

Same as for alpha, released versions of crates are prefixed with `-beta.` and the release count, starting at `1`. All crates are released with the same prefix, even if there are no changes in between. There might be multiple beta releases on a rolling bases.

### Release

Once we have a beta running smoothly and are confident it is stable enough, we release the creates as `2.0` (or their respective release number, sometimes `0.8.0`) to crates.io. The feature freeze ends.

## Process to get PRs merged during the freeze

If you have a [pre-defined feature-change](https://github.com/paritytech/substrate/issues/4961), cleanups (this includes not-too-involved refactors and API changes during `alpha`-phase), bug-, documentation-, CI- or  hotfix, just raise the PR as usual and get it reviewed–don't forget to put the appropriate `B- and`F-` labels on it!

Once it is ready to merge please tag it with ` A8-mergeoncegreen ` (and remove the `A0-review`) and assign it to the `2.0` milestone. That milestone list is what we are merging from. Because of that, we might still have requests (like merging latest upstream), so keep an eye out on your PR. We might also change the tags accordingly, just switch it back to ` A8-mergeoncegreen` whenever you fixed it and we'll get on it.