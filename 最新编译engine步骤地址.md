
https://github.com/flutter/flutter/wiki/Setting-up-the-Engine-development-environment

If you've already built the engine and have the configuration set up but merely need a refresher on actually compiling the code, see Compiling the engine.
Make sure you have the following dependencies available:
Linux, macOS, or Windows.
Linux supports cross-compiling artifacts for Android, but not iOS.
macOS supports cross-compiling artifacts for Android and iOS.
Windows doesn't support cross-compiling artifacts for either Android or iOS.
git (used for source version control).
An IDE. Android Studio with the Flutter plugin is our flagship IDE. You can use whatever IDE you feel most comfortable with. See also the section at the bottom of this page for advice on setting up autocomplete with a tool called cquery.
An ssh client (used to authenticate with GitHub).
Chromium's depot_tools (make sure it's in your path). We use the gclient tool from depot_tools.
Python (used by many of our tools, including 'gclient').
On macOS and Linux: curl and unzip (used by gclient sync).
On Windows: Visual Studio (required for non-Googlers only).
On macOS: the latest Xcode.
Recommended for Googlers: Goma for distributed builds.
You do not need Dart installed, as a Dart tool chain is automatically downloaded as part of the "getting the code" step. Similarly for the Android SDK, it's downloaded by the gclient sync step below.
Run the following steps to set up your environment:
Fork https://github.com/flutter/engine into your own GitHub account. If you already have a fork, and are now installing a development environment on a new machine, make sure you've updated your fork so that you don't use stale configuration options from long ago. Do not clone this repo locally, scripts will take care of that for you.
If you haven't configured your machine with an SSH key that's known to github then follow the directions here: https://help.github.com/articles/generating-ssh-keys/.
Create an empty directory for your copy of the repository. For best results, call it engine: some of the tools assume this name when working across repositories. (They can be configured to use other names too; this isn't a strict requirement. It just makes things easier.)
Create a .gclient file in the engine directory with the following contents, replacing <your_name_here> with your GitHub account name:
solutions = [ { "managed": False, "name": "src/flutter", "url": "git@github.com:<your_name_here>/engine.git", "custom_deps": {}, "deps_file": "DEPS", "safesync_url": "", }, ]
cd engine (Change to the directory in which you put the .gclient file.)
gclient sync This will fetch all the source code that Flutter depends on. Avoid interrupting this script, it can leave your repository in an inconsistent state that is tedious to clean up. (This step automatically runs git clone, among other things.)
cd src/flutter (Change to the flutter directory of the src directory that gclient sync created in your engine directory.)
git remote add upstream git@github.com:flutter/engine.git (So that you fetch from the master flutter/engine repository, not your clone, when running git fetch et al.)
cd .. (Return to the src directory that gclient sync created in your engine directory.)
If you're on Linux, run: sudo ./build/install-build-deps-android.sh
If you're on Linux, run: sudo ./build/install-build-deps.sh
If you're on Mac, install Oracle's Java JDK, version 1.7 or later.
If you're on Mac, install ant: brew install ant
If you're on Windows, install Visual Studio (non-Google developers only).
If you're planning on working on the buildroot repository as well, and have a local checkout of that repository, run the following commands in the src directory to update your git remotes accordingly:
git remote rename origin upstream git remote add origin git@github.com:<your_name_here>/buildroot.git
Next steps:
Compiling the engine explains how to actually get builds, now that you have the code.
The flutter tool has a section explaining how to use custom engine builds.
Editor autocomplete support
cquery is a highly scalable C/C++/Objective-C language server that supports IDE features like go-to-definition, call hierarchy, autocomplete, find reference etc that works reasonably well with our engine repo.
It supports editors like VSCode, emacs, vim etc.
To set up:
Install cquery
brew install --HEAD cquery on osx or
Build from source
Generate compile_commands.json which our GN tool already does such as via src/flutter/tools/gn --ios --unoptimized
Install an editor extension such as VSCode-cquery
VSCode-query requires the compile_commands.json to be at the project root. Copy or symlink src/out/compile_commands.json to src/ or src/flutter.
Follow Setting up the extension to configure VSCode-query.
​