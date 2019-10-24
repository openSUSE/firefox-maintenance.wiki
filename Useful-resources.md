_Some resources that might be helpful when doing work on Firefox_

# Other distros

Most distros do a lot of similar work as we do. One can look at their spec-files and patches for "inspiration".

They do port so S390x as well, so this might be useful.

| Distro   |  URL |
| :----- | :--------------------------------------------------- |
| Fedora | https://src.fedoraproject.org/rpms/firefox/branches  |
| centOS | https://git.centos.org/rpms/firefox/branches         |
| Debian | https://packages.debian.org/stable/web/firefox-esr <br>https://packages.debian.org/testing/web/firefox-esr <br>https://packages.debian.org/unstable/web/firefox-esr |

## Fedora and centOS

Both of them have a branch for each Distro release.

Fedora uses usually the master-branch with the latest Firefox-version.

centOS obviously uses ESR releases.

Unfortunately, I only have found already released centOS sources, but no active development / beta repos. 

Thus for a new ESR-version we will only see their changes once they released something.

## Debian

When going to the Debian page, in the upper corner of the right panel, there is a link called "Debian Patch Tracker". Here one can view all patches made to upstream.
