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

Then you have to type in the "Name" and "Location". Name can be whatever you want. This will create some project files with that basename (I usually go for FF68 which is easily identifiable and not part of mozillas sources).

The Location has to be the directory containing your mozilla-sources and obj/ directory (so usually the parent dir of your mozilla-checkout). In my case `~/Document/mozilla/devel/`, which contains `obj/`,  `mozilla-esr68/`, `nss/` and `nspr/` (where the last 3 are upstream hg repos)

---

If you setup is different, and "obj/" is not a sibling directory to your mozilla-repository, you can simply add the mozilla-repository as the source and in a later step go to your project tree, right click with the mouse and select "Add existing directory..." and add your "obj/" dir, wherever it is.

---

After that, you get to select which kinds of files should be accessible by QtCreator. You can either simply select all kinds of files, or apply filters like the pre-defined (`*.c;*.cc;*.cpp,...`) and add your own (`like *.jsm`).

If a directory has a checkmark, all possible files are selected, if it has a blank field, no files are selected and if it has a gray square, some files are selected.

[[/images/qtcreator/select_sources.png|Selecting sources]]

You can either have a project that only contains Firefox, another project that only contains NSS and a third one that only contains NSPR code and open all 3 of them in your session.

Or, if you don't want QtCreator to build any sources for you anyways, you can have all 3 repos in one project (or simply ignore NSS and NSPR althogether, if you don't need them).


In the last step, you can leave "Source control" None (your parent dir is not a repo, but QtCreator will find the hg-repo in the subdirectory automatically) and finish importing the project.

[[/images/qtcreator/project_table.png|Project table]]


# QtCreator crashes

I had it sometimes that QtCreator crashed during editing. The commandline says something about clang code model.

So I simply deactivated "Clang code model". To do this, go to `Help → About Plugins` and search for "code model" and uncheck it.


# Navigating

The key feature of QtCreator is its *Locator*, which is located in the lower left corner. It is opened by clicking in or by pressing `Ctrl+K`.

## Searching for files

By simply typing away, it will try to find files in your project(s). You can use wildcards as well.

[[/images/qtcreator/locator.png|QtCreator Locator locating files]]

## Searching for code

By prefixing your search term, you can do various other things. E.g. by prefixing with "c " you can search for class-definitons. My prefixing with "m " you can search for functions.

[[/images/qtcreator/locator_functions.png|QtCreator Locator locating functions]]

## Mercurial integration

By prefixing with "hg ", you can issue mercurial commands. One of the most helpful is "hg log " and "hg annotate ", which shows mercurial annotations and logs inside QtCreator

[[/images/qtcreator/locator_annotate.png|QtCreator Locator annotate code]]

[[/images/qtcreator/annotation.png|QtCreator code annotation]]
