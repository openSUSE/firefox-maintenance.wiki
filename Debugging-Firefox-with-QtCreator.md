_Short how-to of how to set up QtCreator for Firefox_

# Installing QtCreator

For some reason the naming of the rpm-package is weird in openSUSE.

Just do `zypper in libqt5-creator`

# Terminology

QtCreator has two important concepts: Projects and Sessions.

## A project

is there to bundle up your source code. It contains the information of

* Which files belong to the project. That means which files QtCreator knows of and that are available for searching (found in `<projectname>.files`)
* Which additional include paths this project has (found in `<projectname>.includes`)
* What defines you use during compilation, e.g. `#define DEBUG` or `#define XP_LINUX`, so QtCreator knows what parts of the code to ignore (found in `<projectname>.config`)
* How to build the project (including which dependencies there are that need to be built beforehand, if they are QtCreator projects as well)
* How to run your application, if its executable
* Project specific coding style (Indentation, newlines, brackets and so on)

So in theory this could be shared with all involved developers, if everybody is using QtCreator (but I wouldn't recommend checking in IDE-specific stuff into your source code, as everybody likes to use different editors)

## A session

is more personal and not supposed to be shared. It bundles the info of

* which projects you currently have open (can be any number of them, to e.g. be able to jump to NSS definitions from within Firefox code)
* which files you currently have open
* your breakpoints
* your bookmarks

In the beginning, you simply use the pre-defined "default" session and not worry about it (See below "Working with sessions" for more).

# Setting it up

## Prereq.

First, you have to have built firefox once before doing `./mach build` as this will create the `obj/` - directory, which contains a lot of the needed header-files that get included.

Build with `--enable-debug` and `-O0` in order to disable optimization, which is far easier for debugging.

Next, you can either create a new session or simply go into the default-session.

## Importing the sources

Then, you have to go to `File → New File or Project (Ctrl+N)`.

There opens a dialog, where you have to search for `Import project → Import Existing Project`

[[/images/qtcreator/import_project.png|Importing Firefox to QtCreator]]
