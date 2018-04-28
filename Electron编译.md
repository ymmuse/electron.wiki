# 获取源码
```shell
$ git clone -b dev-ymmuse https://github.com/ymmuse/electron.git
$ cd electron
```
## 编译Electron只需下面两步
获取源码后首先执行下面脚本初始化相关配置：
```shell
$ ./script/bootstrap.py -v --build_release_libcc
```
> 上面执行的命令大概需要4个小时左右才能完成。

```shell
$ ./script/build.py -v
```

# Electron编译

## Electron编译流程

1. 编译libchromiumcontent（libcc）
2. 编译Electron



## 编译libchromiumcontent

Electron的底层chromium依赖代码放在./vendor/libchromiumcontent

二次开发时该目录下有三个地方要重点关注：

* ./script

  > libchromiumcontent项目的编译脚本， 主要用到两个脚本build和update

* ./chromiumcontent

  > libcc编译文件的可配置项文件。控制libcc编译目标环境、控制libcc的一些功能

* ./src/third_party

  > 所有第三方库都在这儿。其中FFmpeg是我们重点关注的



### 流程

1. 执行update

```shell
python script/update -t x64 --skip_patches --skip_gclient --skip_depot_tools_update
```

当libcc里面的配置文件或者代码有变更的时候要执行update脚本。它最终生成ninja编译器的配置文件。（libcc用ninja编译）

>  如果只想编译本地代码需要在命令行添加三个参数项 ：
>
> --skip_patches --skip_gclient —skip_depot_tools_update
>
>  这样能加快编译速度。
>
> 通过./update -h 查看各参数用法
>
> ***注意***：
>
> 对于skip_gclient参数项：它会从远端库拉代码更新到本地，如果本地开发的代码未push，它会导致修改的代码被***覆盖***！



1. 用build编译

```shell
python script/build -t x64
```

build会对整个libcc项目进行编译。如果想针对某个模块进行编译，可以使用 -c 参数项：

```shell
python script/build -t x64 -c=ffmpeg
```

这样就只编译ffmpeg模块。



## 编译Electron

根目录下./script文件夹存放Electron项目编译脚本。

* bootstrap.py

  > 和libcc的编译思路一样，在编译Electron时要先执行该脚本。它通过gn配置文件生成ninja的编译文件。

* build.py

  > 编译Electron可执行文件



### 流程：

1. ```shell
   ./script/bootstrap.py -v --build_release_libcc
   ```

2. ```shell
   ./script/build.py -v
   ```



## 运行Electron

可以在命令行通过如下命令看看执行文件能否正常工作：

```shell
./electron/out/R/Electron.app/Contents/MacOS/Electron appsrc
```

* appsrc

  > appsrc是electron app代码。
  >
  > 可以从https://github.com/electron/electron-quick-start clone



##参考

* https://electronjs.org/docs/development/build-instructions-osx
* https://electronjs.org/docs/development/chromium-development
* https://electronjs.org/docs/development/upgrading-chromium