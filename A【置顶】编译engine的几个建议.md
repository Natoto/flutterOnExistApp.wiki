经过两周实践，总结一些小小的建议，事先查看熟悉可以避免编译过程中不少的坑

flutter 安装 https://flutter.io/setup-macos/

前置条件，安装下载配置flutter 0.9.4 ，下载链接
https://flutter.io/sdk-archive/#macos

手把手编译教程 
https://github.com/Natoto/engine/blob/master/CONTRIBUTING.md

1.0 编译教程

官方 https://github.com/flutter/flutter/wiki/Setting-up-the-Engine-development-environment

备份 https://github.com/Natoto/flutterOnExistApp/wiki/1.0-Setting-up-the-Engine-development-environment

已经失传的编译教程0.9.4

https://github.com/Natoto/flutterOnExistApp/wiki/0.9.4-%E7%BC%96%E8%AF%91engine%E7%9A%84%E6%AD%A5%E9%AA%A4

同步了最新的engine
设置ssh
fork engine 到自己git仓库

常用的编译命令
https://github.com/Natoto/flutterOnExistApp/wiki/%E5%B8%B8%E7%94%A8%E7%BC%96%E8%AF%91%E5%91%BD%E4%BB%A4 


以iOS编译为例 


-----


### iOS (cross-compiling from Mac)

* Make sure you have Xcode 9.0+ installed.
* `git pull upstream master` in `src/flutter` to update the Flutter Engine repo.
* `gclient sync` to update dependencies.
* `./flutter/tools/gn --ios --unoptimized` to prepare build files for device-side executables (or `--ios --simulator --unoptimized` for simulator).
  * For a discussion on the various flags and modes, [read this discussion](https://github.com/flutter/flutter/wiki/Flutter's-modes).
  * This also produces an Xcode project for working with the engine source code at `out/ios_debug_unopt`
* `./flutter/tools/gn --unoptimized` to prepare the build files for host-side executables.
* `ninja -C out/ios_debug_unopt && ninja -C out/host_debug_unopt` to build all artifacts (use `out/ios_debug_sim_unopt` for Simulator).
    * For Googlers, consider also using the option `-j 1000` to parallelize the build using Goma.

Once the artifacts are built, you can start using them in your application by following these steps:
* `cd /path/to/flutter/examples/hello_world`
* `../../bin/flutter run --local-engine-src-path /path/to/engine/src --local-engine=ios_debug_unopt` or `--local-engine=ios_debug_sim_unopt` for simulator
  * If you are debugging crashes in the engine, you can connect the `LLDB` debugger from `Xcode` by opening `ios/Runner.xcworkspace` and starting the application by clicking the Run button (CMD + R).
  * To debug non crashing code, open Xcode with `ios/Runner.xcworkspace`, expand Flutter->Runner->Supporting Files->main.m in the Runner project. Put a breakpoint in main() then set your desired breakpoint in the engine in [lldb](https://lldb.llvm.org/tutorial.html) via `breakpoint set -...`.
  * Note that this will set a `$LOCAL_ENGINE` variable in your `Generated.xcconfig` file for the Flutter application.  This variable will be set until you run `flutter run` again with either a different `--local-engine` option, or with none at all (which will unset it).  This is important to note if you plan to re-run your Flutter `Runner.xcodeproj` directly from Xcode.

---
 


* fork之后，记得回滚到到flutter对应的engine提交版本去，然后才开始编译

*  ！！！！ 一定不要使用gclient sync，要用`gclient sync --with_branch_heads —with_tags` 代替。 这个命令防止重新去远端重新更新最新的代码导致编译编译不过，或代码不一致。

* 第一次编译的时机最久了，大概几个小时，这个工作最好在晚上下班后执行，干其他的事情去吧

* 只需要编译一种模式，不需要编其他的，如模拟器sim，release等，即可开始工作(运行测试的时候在对应的模式下操作)

* 不能提交代码，否则commit号变了，跟flutter里面规定的engine.version不一致，就会报版本不一致，启动加载dartvm 和 isoland的时候无法分配内存导致启动失败

* 仅仅ios一种模式八千个文件，编译出来两个小时，其他模式总的编译出来，总文件大概十多个G，特别费内存空间和计算资源，机器不好的就麻烦了

* 使用nijia  ninja -C out/ios_debug_unopt && ninja -C out/host_debug_unopt  编译完后记得替换ios/flutter.framework


* ！！！ 一定要保持flutter和engine版本一致，如果有做过flutter更新操作，请撤销，或重新下过flutter的版本

* 断点调试方法，xcode 添加symbol breadpoint，随便设置engine里面的某一个方法，如FlutterDartProject.mm 里面的  initWithFlutterAssets：dartMain:packages:

*  ！！！ 同步最新的代码之后 git pull upstream master,,src目录中，回滚到当天的提交,在flutter工程 `flutter/bin/internal/engine.version`
       git reset --hard af454a046be29cc4b8a3f810a925ac60dd27f84f 为了防止最新的代码在旧的flutter中不可用
       gclient sync --with_branch_heads --with_tags

查看flutter当前版本
flutter --version
回滚到指定的版本
git reset –hard 8ff24a6803173208f3e606e32dfcf82db9ac84d8
查看当前版本号
 git rev-parse HEAD



问题排查
2018-10-25 18:23:17.899367+0800 Runner[3364:962482] flutter: ══╡ EXCEPTION CAUGHT BY WIDGETS LIBRARY ╞═══════════════════════════════════════════════════════════
2018-10-25 18:23:17.906354+0800 Runner[3364:962482] flutter: The following NoSuchMethodError was thrown building IconTheme(IconThemeData#2abdc(color:
2018-10-25 18:23:17.906385+0800 Runner[3364:962482] flutter: Color(0xdd000000))):
2018-10-25 18:23:17.906400+0800 Runner[3364:962482] flutter: The getter 'languageCode' was called on null.
2018-10-25 18:23:17.906413+0800 Runner[3364:962482] flutter: Receiver: null
2018-10-25 18:23:17.906426+0800 Runner[3364:962482] flutter: Tried calling: languageCode



flutter和engine版本不一致的问题，准确的说是engine版本更新，需要回滚当指定的commit，并且使用`gclient sync --with_branch_heads —with_tags` ，使用 examples 里面的例子跑，详细gclient sync命令[查阅](https://www.chromium.org/developers/how-tos/get-the-code/working-with-release-branches)(感谢@williamwen1986 提醒)

 