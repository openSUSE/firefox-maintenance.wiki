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
1. Copy  `create-tar.sh` from `firefox-scripts` here
1. Update `tar_stamps` to the new version (and prev. version) you have
1. Call `./create-tar.sh tar_stamps` to create all the new tarballs you need right there
1. If all goes well, `tar_stamps` should now contain `RELEASE_REPO`, `RELEASE_TAG`, `RELEASE_TIMESTAMP`. If not, you have to manually enter these, by going to http://ftp.mozilla.org/pub/firefox/candidates/ and find the build you are using, then open `linux-x86_64/en-US/firefox-<VERSION>.txt`. Then copy the first line (timestamp) as `RELEASE_TIMESTAMP`, the URL up to and excluding `/rev/...` as `RELEASE_REPO` and the specified revision after `../rev/` as `RELEASE_TAG`.


### Updating the spec-file
1. Update the version in the spec-file
1. If create-tar.sh changed, update the source-URL to the used commit in firefox-scripts

### Updating release notes
1. Search for, and if it does not exist, create bug in bugzilla.opensuse.org for this product update
1. FF/TB only: Update mozillas `release-notes` or `thunderbird-notes` and `foundation-security-advisories` repos, look up the relevant files and hand them with the bugzilla-ID to `releasenotes.py` to create the first draft of the release notes.
1. NSS/NSPR only: For NSS and NSPR release notes are web only and have to be copied manually. The bugzilla-ID has to be manually copyied as well.
1. Update \*.changes accordingly, using `osc vc`

### Build, test, submit
1. Do `osc build` and/or `osc ci` and wait if the build finishes
1. Do Quick Testing of Firefox builds for at least 2 architectures
1. Submit to the development branch (and let other maintainers review, if there are any), with `osc sr --no-cleanup`
1. If everything checks out, submit to the appropriate update-channels with e.g.: `isc mr --no-cleanup Devel:Desktop:Mozilla:current MozillaFirefox SUSE:SLE-15:Update`

# Almost as easy updates (upstreamed patches)

It regurlarly happens that patches are either submitted by you to upstream or taken from upstream. The next minor release will contain these patches. So `osc build` from the previous section will fail. Do these additional steps:

1. Double check that the patches upstream are identical to the ones you are using at the moment
1. Remove those patches `osc rm <PATCH>`
1. Remove references in spec-file (`PatchXY: ...` as well as `%patchXY` in the `%prep`-phase)
1. Mention in \*.changes that these patches have been removed because they are now upstream

# Not so easy updates

Bigger version jumps not only incoorporate patches, but also break patches or require new patches. 

Both version down below operate on mercurial repos. If you have a fresh one (see below how to set it up), you might need to create an empty queue first with `hg qinit -c`, before running `patches_import`.

## Updating patches assisted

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

## Updating patches manually

Instead of going to an old tag, applying the patches and rebasing to the new tag, simply checkout the new tag and apply the patches directly on to that.

If they fail to apply, Mercurial will leave behind `*.rej`-files with all chunks of the current patch that has failed to apply.

You then can open the corresponding source file and the `*.rej`-file in parallel and try to fix it manually.

Once fixed, do `hg qrefresh` and apply the next patch(es) with `patches_apply`

Once the queue is ready (or even during the preparation) remember to commit the changes, e.g. with

`hg ci --mq -m "queue ready for Fireox XX.Y.Z"`

Since there are separate repositories for each ESR release and thus the changes in patches are likely to be minimal (if any) there is no need to have separate branches in the MQ repo. For -release repository it might however be a good idea to branch the patches every once in a while (use `hg branch --mq ...` in the main repository).

## Copy patches and update \*.changes

Once all patches are fixed and apply again:

1. Copy patches to your repo with `cp /path/to/mercurial/repo/.hg/patches/*.patch /path/to/OBS/repo/`
1. Mention all updated, removed or added patches in the \*.changes-file with explanations
1. Continue with "Build, test, submit"

## New BuildRequires

New Firefox-version will have newer versions of existing `BuildRequires` or completely new ones.

These have to be updated. For now, I'm not aware of a scriptable way to get these, so this is trial and error by hand.

# Setting up mercurial repos for the first time

The idea is to have one clean checkout and a local copy of that clean checkout to make dirty.

My directory structure is as follows (where `prefix` is whereever on your machine you want to have a *huge* number of files)

```
cd prefix/mozilla/upstream/
hg clone https://hg.mozilla.org/releases/mozilla-<VERSION>
cd prefix/mozilla/devel/
hg clone prefix/mozilla/upstream/mozilla-<VERSION> . # (This step usually is way faster and more intelligent with hard links)
```

The `*/devel/*`-repos can be nuked frequently and recreated, depending on what you are doing.

# Cloning locales by hand

Usually `create-tar.sh` is doing everything you need. In case you need / want to checkout the locales by hand, either read the source code of `create-tar.sh` (which is most likely more up to date than this wiki) or follow this condensed summary:

`hg clone https://hg.mozilla.org/build/compare-locales`

Next, clone the Mozilla ESR localizations for the repository. To do this, first set a variable that contain all the language locales. These can be found in the file `prefix/upstream/mozilla-<VERSION>/browser/locales/shipped-locales` but this file is not always updated. 

We found that the complete list of locales is located on the Mozilla website for the release. Using the command below parses the locale definitions from the localizations HTML of the Mozilla release and stores them in an environment variable (`$locales`):

```
$ locales=$( curl -s http://hg.mozilla.org/releases/l10n/mozilla-release \
    | grep -oE 'href="/releases/l10n/mozilla-release/[^/]+/"' \
    | cut -f 5 -d / \
    | grep -v "^ja-JP-mac$" )

$ echo $locales
ach af ak an ar as ast az be bg bn-BD bn-IN br brx bs ca cs csb cy da de
dsb el en-GB en-ZA eo es-AR es-CL es-ES es-MX et eu fa ff fi fr fy-NL
ga-IE gd gl gu-IN he hi-IN hr hsb hu hy-AM id is it ja ja-JP-mac ka kk
km kn ko kok ks ku lg lij lt lv mai mk ml mn mr ms my nb-NO ne-NP nl
nn-NO nr nso oc or pa-IN pl pt-BR pt-PT rm ro ru rw sah sat si sk sl
son sq sr ss st sv-SE sw ta ta-LK te th tl tn tr ts uk ur uz ve vi wo
x-testing xh zh-CN zh-TW zu
```

Note that we don't package ja-JP-mac to save some space.

```
$ for l in $locales; \
    do hg clone http://hg.mozilla.org/releases/l10n/mozilla-release/$l l10n-release/$l; \
done
```
