_Workflow of updating dependencies for a new Firefox-version_

# rust-cbindgen

1. Install `cargo` if you haven't already
1. Go to https://github.com/mozilla/cbindgen/releases and pick the release you need
1. Download the tar-ball into your OBS-repo
1. Extract the tarball
1. Go into the extracted directory
1. Do `cargo vendor && tar -cJf ../vendor.tar.xz vendor`
1. Change version in spec-file
1. Copy and paste content of `CHANGES` to the changes-file
