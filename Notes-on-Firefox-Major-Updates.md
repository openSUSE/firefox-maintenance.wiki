_The purpose of this document is to record our experiences with major Firefox updates so we can learn from our mistakes and make the major updates go smoother._

# 2021 - Firefox ESR Update from 78 to 91

We started 4 weeks prior to the upstream release of 91 which was released the first week in August. Meanwhile, we updated our current branch to FF78.12esr and submitted.

Update completed for 91.0esr several days after release date in early August but not submitted as a minor update, 91.01esr, was released one week after release of 91.0. Meanwhile, we updated and submitted our "current" project to FF78.13esr which was accepted and released to all code streams.

Update to 91.01esr completed, tested on all archs and submitted several days after release but was never accepted. Later it was superseded by the 91.1esr in early September and accepted for SLE-12 and SLE-15. Meanwhile, work was going on to get 91 to build on SLE-11. Firefox 78.14esr was updated, tested and submitted for SLE-11 early in September.

91.1esr was not released to the code-streams due to a high priority FIPS bug.

Late September, early October we finally had 91 working on SLE-11. 91.2esr was released first week of October, updated with fix for FIPS bug, tested and submitted. Accepted second week of October for all code-streams including SLE-11. We forgot to submit rust-cbindgen and the branding packages for SLE-11 which were submitted mid October.

## Problems Encountered: 
* Changes were made to IBS during same time-frame where we saw various sporatic problems with our FF builds such as "out-of-memory" errors for x86_64 and lint script errors for i586 which were out of our control.
* FF91 was buggy and required updates to Rust/Cargo, NSS, and NSPR and several other support packages (SLE-11), making it hard to finish updates on time.
* Forgot to submit rust-cbindgen and the branding packages with FF91.2esr update on SLE-11.
* Should have updated 78.14esr for SLE-12 and SLE-15.
* Probably should have updated 78.15esr (eol) for SLE-11 at least.

## Things TO DO for Next Major Update:
* Don't forget any support packages for any code-streams.
* Maintain "current" versions of Firefox updating and submitting in parallel with "next" release version until "next" release version is stable, submitted, accepted and released to the code-streams.
* Stop maintaining "current" only when "next" is accepted and released.
* Copy "next" to "current" only after "next" is accepted and released to all code-streams (given).
