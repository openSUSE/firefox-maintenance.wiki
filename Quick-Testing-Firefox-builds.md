_Quick checklist of how to test Firefox builds before submission_

# Tests

Because QA has a more comprehensive Firefox test, the check list is simple:

1. check the command line version (`firefox --version`);
1. Run Firefox;
1. Check the GUI version and SUSE branding (`Help → About Firefox`);
1. Play around on the SUSE default home page (should be the default web page on a clean profile);
1. Check if preinstalled bookmarks exist
1. Test open/save on filesystem
1. Load YouTube web site and play some videos.
1. Test webassembly, e.g. with https://sandspiel.club/
1. Test webGL, e.g. with http://madebyevan.com/webgl-water/
1. Maybe also test webRTC, e.g. with https://test.webrtc.org/
