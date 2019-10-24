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

By holding "Ctrl" and clicking with you mouse on the commit-ID, you can then inspect that specific commit in detail.

## Navigating in the files

You can in general do "Ctrl+Left click" on almost everything (variables, functions, types, included headers, ...) to get to its definition. Sometimes you have to click twice or three times to get to where you want, though.

"Ctrl+Left click" can even parse multiple overloads (e.g. for a virtual function on a variable of the base-class type), and lets you choose which definition you want to see:

[[/images/qtcreator/follow_symbol_overloads.png|QtCreator follow symbol overloads]]

You can also navigate back and forth like in a browser, by either your 4. and 5. mouse button, or by "Alt+Left/Right", or by clicking the yellow arrows in the upper left corner of the file.


# Configuring your project

## Fixing missing / wrong includes

QtCreator manages files and paths to search for header-files very simple: Text files. They are created upon creation of your project, with your project-name + ".includes" or ".files". If you ever want to edit minor things (add one file, add include-paths), just open these files from within QtCreator, edit them and save. QtCreator will automatically reload.

Missing/wrong includes are shown by underlining them.

[[/images/qtcreator/missing_includes.png|QtCreator missing includes]]

[[/images/qtcreator/missing_includes_fix.png|QtCreator Fix missing includes]]

## Adding defines/flags

QtCreator automatically shadows out code segments that are within an ifdef, where the condition is false. But many of these get defined during compilation, which QtCreator knows nothing about.

So to define some yourself, simply go to the file "<Projectname>.config" and add your define there:

[[/images/qtcreator/define.png|QtCreator Add defines]]


# Start debugging

There are multiple ways to debug Firefox with QtCreator.

All of those are found under `Debug → Start debugging → ...`

## Attachting to remote debug server

This is in principle a very cool way to debug remotely, but I couldn't get it to work reliably for Firefox. In principle. you start on your remote machine firefox inside `gdbserver` on a specific port (e.g. `gdbserver :1234 /path/to/firefox --your-options`).

Then you copy the remote binary to your local machine. Then you give all the info to QtCreator, which attaches to the remote gdbserver, reads the local binary and local sources and lets you debug the remotely running Firefox.

For FF I found a VNC-session easier overall (if the connection is good enough).


The remaining options assume you are "local" (either you debug directly on your machine or you are in a VNC-session).


## Attaching to a running process

The quickest, with no additional config required is to start Firefox in a terminal with `./mach run`, get the process ID and let QtCreator attach to that by going to `Debug → Start debugging → Attach to running application`.

## Starting Firefox as an external application

In the same Menu you can select `Start and debug external application`, to let QtCreator start Firefox for you. I wouldn't recommend this, as I find the next option far easier.

## Debug your project

The recommended version is to let QtCreator know about the firefox-binary and manage everything for you. You only have to set it up once.

For this, click on the left pane on the "Projects" button.

The new window is split in two. The left part lets you choose "Build" and "Run" , the right part lets you define how to do that.

---

You can define multiple toolchains here (Kits), with different compilers, and so on.

Usually, you just use "Desktop" as is.

---

Remove the pre-defined "Build steps" and "Clean steps".

You can define as a custom build-step `./mach build`, and as a custom clean step `./mach clobber`, but I would advice against it. Building takes very long and accidentally triggering a build can be annoying. I just leave them empty, so "Building" is a no-op.


Click on "Run" in the left pane and let QtCreator start a "Custom Executable". Check out, how `./mach run` starts firefox and copy those thing into QtCreator.

For me, the firefox-binary is in `../obj/dist/bin/firefox` and the arguments are `--no-remote --profile ../obj/tmp/profile-default` while setting the working dir to your mozilla mercurial repo (or use absolute paths).

[[/images/qtcreator/project_run.png|QtCreator Setting up Project to run]]

Now you can normally start Firefox, or start it in a debug-session by either clicking the green triangle or the green triangle with a bug on it on the left pane.

[[/images/qtcreator/start_debugging.png|QtCreator Start debugging session]]

# Debugging

Once you started debugging, QtCreator automatically switches to the debug-pane, which is identical to the editor, with additional overlays.

But one overlay is missing per default and that the Debugger output and command overlay. To activate that, right click on the top corner of the bottom Debug-pane where it says "Application started".

Then activate "Debugger Log".

[[/images/qtcreator/debugger_log.png|QtCreator Open debugger log]]

In the newly opened upper pane you can read gdb-output and issue gdb-commands

[[/images/qtcreator/debugging_print_cmd.png|QtCreator Issue gdb commands]]

On the right pane, you get the current variables and their values.

On the bottom pane, you get the current stack trace. Signals, such as Segfaults, are caught by QtCreator and you are notified with a breakpoint there:

[[/images/qtcreator/segfault.png|QtCreator showing a segfault]]

To add breakopints youself, simply click left on the line number. A red circle will appear


# Debugging gtests

One can also debug gtests in QtCreator. Simply running them is `./mach gtest`, but thats not really helpful.

To be able to debug a specific gtest, go to `Projects → Run`. Then under the headline "Run" you have defined your executable (see above).

Above your executable definition, there are several buttons. One of them says "Clone...". Click it and clone your firefox-definition. Name it to your liking (e.g. "gtest" )

Remove "Command line arguments" and replace them with `-unittest --gtest_death_test_style=threadsafe`

Then, further down under "Run Environment", add one or both of the following env-variables:

Set `MOZ_RUN_GTEST` to True

Set `GTEST_FILTER` to `ImageSurfacePipeIntegration.DeinterlaceDownscaleWritePixels` in order to run that specific testcase only

`GTEST_FILTER` allows you to run only certain tests (wildcards possible)

## Adjust working directory

Some tests load files (like icons) and need to be started from an appropriate directory. You can do this by setting under `Projects → Run → Run` the working directory (the 3rd option when defining your executable).

For the tests that load icons, it was for me: `obj/_tests/gtest/`. I don't know if this applies universally.

You may have to have a look into the test, what its doing / loading, then search for that file in your dir-structure and set the path accordingly.

## Break on failure

Another very useful feature of gtest is to create a breakpoint in failing asserts. To activate this, simply add another env variable to your "Run Environment":

`GTEST_BREAK_ON_FAILURE = True`

This will result in a forced segfault by gtest, that halts your debugger and you can comfortably step up to where the assert went wrong.


# gdbinit and pretty printers

Firefox classes are terrible to debug. Their content is usually very hard to get in human readable form. So there are various helpers for that inside the mozilla repo.

For these to work, you need to add to your `~/.gdbinit`:

```
add-auto-load-safe-path /path/to/your/mozilla-code # A very high parent directory is adivsable (e.g. ~/Documents/mozilla/devel)
```

In principle, gdb now should automatically load all functions and pretty printers. Mozillas gdbinit defines various functions to inspect nsString and others (most of them start with p, like pu, ps). These are located at the base of the repo in .gdbinit.


Unfortunately, for me importing pretty printers did not always work. For pretty printers in SpiderMonkey (everything within the namespace JS) I had to force-activate them in my `~/.gdbinit`:

```
python                                                                                                                                                                                       
import sys                                                                                                                                                                                   
sys.path.insert(0, "/home/msirringhaus/mozilla/devel/mozilla-esr68/js/src/gdb/")
import mozilla.autoload
end
```

Its still not really good, but better (although the pretty printers usually only work if one types "print xyz" into QtCreators Debugger Command.


# Other useful tips

## Disable e10s

With newer versions, firefox spawns for each tab (and other things) child-processes. This makes debugging even more difficult, as one needs to debug all children, too. Otherwise breakpoints might not work, as they only get triggered in a child, which is not followed.

One can activate "Debug all children" under `Tools → Options → Debugger → GDB Extended → Debug all child processes`, but for me the result was so slow that I couldn't wait until Firefox even started.

A workaround for this is to deactivate this feature, called Electrolysis (or short e10s). One can deactivate that with an env-variable `MOZ_FORCE_DISABLE_E10S = 1`

This can be done in QtCreator under the `Projects → Run → Run Environment` where one can simply add env-variables.

[[/images/qtcreator/env_variable.png|QtCreator Add Env-variable when running or building]]

## Optimization

I would recommend building with `-Og` which "optimizes for debugging". I had more values optimized out using `-O0` for some reason, so `-Og` seems better (set it as `CFLAGS` and as `ac_add_option --enable-optimize -Og -g` just to be sure)


# Working with sessions

Sessions can be used for basically two things: Work on different projects and work on different things within the same project.

## Separate projects

Lets say you have an elaborate debugging session set up for Firefox 60, where you define a project for each NSS, NSPR and Firefox. You open all 3 projects in your session that you may call "FF60".

Note: This is probably never necessary, unless you have to debug a bug in NSS that only manifests in Firefox or something like that. The simpler, more common setup would be to simply have 1 project in your sessions, namely Firefox (and maybe NSS and NSPR sources alongside that, but no separate project for them).

Now, Firefox 68 is released and you need to debug that. Create a new session, create and import the new code-streams of NSS, NSPR and Firefox68 into it.

To do this, go to `Files → Sessions → Manage...` to open the Session Manager. Then click on New, enter a fitting name (e.g. FF68) and hit "Create and open".

[[/images/qtcreator/sessionmanager.png|QtCreator Session Manager]]

Now you have a blank new session. No sources are imported, no files are open. Now you can jump to the beginning of this tutorial and import the new Firefox sources (`File → New File or Project, ....`).


Once set up, you can quickly switch between FF60 and FF68 development, keeping your breakpoints and open files, by simply going to `File → Sessions` and either quick switch from there directly or by opening the Session Manager and clicking "Switch to".

## Separate workflows

But you can have multiple sessions for the same code, too.

Imagine you work on a bug #1 in FF, debug it, set some breakpoints and some bookmarks to find your way around, you spent quite some time to find and open the relevant files.

Now the much more important bug #2 comes along and you have to postpone your work on bug #1, but don't want to loose your detective work.

Simply clone your current session and switch to it, by doing the same steps as above, but instead of clicking "New" in the Session Manager, you select the one you want to clone and hit "Clone".


Now you work on the same code, but you can open different files, work on a completely different part of the code, fix it and switch back to your bug #1 session, where you can pick up exactly where you left off.

*Note:*  This does *not* clone your repository, so when cloning a session, you take all actual code-changes with you, as you operate on the same files on the filesystem!
