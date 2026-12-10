_Workflow of updating to a new Firefox-version_

# Prerequisites

1. Clone https://github.com/openSUSE/firefox-scripts
1. Clone https://github.com/mozilla/release-notes
1. Clone https://github.com/thundernest/thunderbird-notes
1. Clone https://github.com/mozilla/foundation-security-advisories
1. Check out your home-branch of all repos that need to be updated

# Easy updates (usually point releases)

Minor updates like security fixes usually are the easiest to update, as not many changes have happened. So, patches usually still apply without change.

Steps to update:

### Updating the sources 

1. Go to your locally checked out OBS-repo you want to update
1. Edit `tar_stamps`: Set `VERSION` to the version you want to upate to, and `PREV_VERSION` to the current local version (i.e. what was written in `VERSION` just now)
1. Call `./create-tar.sh tar_stamps` to create all the new tarballs you need right there. This script will also download unreleased candidate builds, and inform you what the build was.
1. If all goes well, `tar_stamps` should now contain `RELEASE_REPO`, `RELEASE_TAG`, `RELEASE_TIMESTAMP`. (99% of cases not relevant, but for completeness: If not, you have to manually enter these, by going to http://ftp.mozilla.org/pub/firefox/candidates/ and find the build you are using, then open `linux-x86_64/en-US/firefox-<VERSION>.txt`. Then copy the first line (timestamp) as `RELEASE_TIMESTAMP`, the URL up to and excluding `/rev/...` as `RELEASE_REPO` and the specified revision after `../rev/` as `RELEASE_TAG`.)
1. tarball generation should be reproducible. So if you want to verify that the release candidate is the one that got released, you can simply remove all tarballs (or only the asc-file) and run `./create_tar.sh` again and check with `osc st`.

### Updating the spec-file
1. Update the version in the spec-file
1. If `create-tar.sh` changed, update the source-URL to the used commit in firefox-scripts

### Updating release notes
1. Search for, and if it does not exist, create bug in bugzilla.opensuse.org for this product update
1. FF/TB only: Update mozillas `release-notes` or `thunderbird-notes` and `foundation-security-advisories` repos, look up the relevant files
1. Update bugzilla
    1. Format the 2 relevant MFSAs using the script `releasenotes.py $MFSA.yaml` (there are more MFSAs published that we don't care about, e.g. MFSAs for Android and iOS. Pick ESR and regular Firefox MFSAs).
    2. Copy&paste the output into the bugzilla bug, so that all CVEs for this update is documented there.
1. Generate full changelog
    1. Run `releasenotes.py $releasenotes.json $mfsa.yml $bugnumber`
    2. Usually both MFSA and releasenotes have a header-line with the Firefox version in question. Remove the one from MFSA to avoid duplications.
1. NSS/NSPR only: For NSS and NSPR release notes are web only and have to be copied manually, found at https://groups.google.com/a/mozilla.org/g/dev-tech-crypto or (often a bit later) here https://source.firefox.dev/docs/security/nss/releases/index.html.
1. Update \*.changes accordingly, using `osc vc`

### Build, test, submit
1. Do `osc build` and/or `osc ci` and wait if the build finishes
1. Do Quick Testing of Firefox builds for at least 2 architectures (or just trust openQA)
1. Submit to the development branch (and let other maintainers review, if there are any), with `osc sr --no-cleanup`

# Almost as easy updates (upstreamed patches)

It regurlarly happens that patches are either submitted by you to upstream or taken from upstream. The next minor release will contain these patches. So `osc build` from the previous section will fail. Do these additional steps:

1. Double check that the patches upstream are identical to the ones you are using at the moment
1. Remove those patches `osc rm <PATCH>`
1. Remove references in spec-file (`PatchXY: ...` as well as `%patchXY` in the `%prep`-phase)
1. Mention in \*.changes that these patches have been removed because they are now upstream

# Not so easy updates

Bigger version jumps not only incoorporate patches, but also break patches or require new patches. 

Both version down below operate on mercurial repos. If you have a fresh one (see below how to set it up), you might need to create an empty queue first with `hg qinit -c`, before running `patches_import`.
## Working with (s)quilt

For minor patch breakage, using `quilt` (or `squilt`) is still the easiest to fix.

1. Run `squilt setup MozillaFirefox.spec` and let it run to completion (if it fails, you may need to install `mozilla-nss`, `mozilla-nspr`)
2. Go into the extracted sources and run `quilt push -a`
3. If it fails to apply, run `quilt push -f --leave-rejects`, look at the rejects and fix it. Don't forget to run `quilt add $SOME_FILE` _before_ you modify it, if it is not already part of the patch.
4. Run `quilt refresh` if it is fixed, then continue with `quilt push -a`

## Working with mercurial (outdated)

Upstream moved to git, so this is only kept for completeness.

### Updating patches assisted

Sometimes `patch` is dumb and can't apply patches that are rather obvious. Mercurials rebase logic is usually smarter and can help with that

1. Clone or update your mercurial checkout (see below for details)
1. If you have patches applied and are unsure, remove all of them with `hg qpop -a && hg qclear`
1. Checkout the previous release `hg co FIREFOX_<previous version>_RELEASE`
1. Import all patches with `patches_import /path/to/new/MozillaFirefox.spec` (See "Useful Mercurial tricks")
1. Apply all patches `patches_apply` which should work cleanly
1. Double-check with `hg qseries` that all imported patches are applied
1. Rebase patches to new version: `hg rebase -s qbase -d FIREFOX_<new version>_RELEASE`
1. Now, if there are conflicts, Mercurial will try to merge those with a 3-way-merge. If you have a merge-program configured in `.hgrc` this will be started, which is much nicer and easier to resolve the conflict.
1. Double-check the final result with `hg lg`

### Updating patches manually

Instead of going to an old tag, applying the patches and rebasing to the new tag, simply checkout the new tag and apply the patches directly on to that.

If they fail to apply, Mercurial will leave behind `*.rej`-files with all chunks of the current patch that has failed to apply.

You then can open the corresponding source file and the `*.rej`-file in parallel and try to fix it manually.

Once fixed, do `hg qrefresh` and apply the next patch(es) with `patches_apply`

Once the queue is ready (or even during the preparation) remember to commit the changes, e.g. with

`hg ci --mq -m "queue ready for Fireox XX.Y.Z"`

Since there are separate repositories for each ESR release and thus the changes in patches are likely to be minimal (if any) there is no need to have separate branches in the MQ repo. For -release repository it might however be a good idea to branch the patches every once in a while (use `hg branch --mq ...` in the main repository).

### Copy patches and update \*.changes

Once all patches are fixed and apply again:

1. Copy patches to your repo with `cp /path/to/mercurial/repo/.hg/patches/*.patch /path/to/OBS/repo/`
1. Mention all updated, removed or added patches in the \*.changes-file with explanations
1. Continue with "Build, test, submit"

# New BuildRequires

New Firefox-version will have newer versions of existing `BuildRequires` or completely new ones.

These have to be updated. For now, I'm not aware of a scriptable way to get these, so this is trial and error by hand.
