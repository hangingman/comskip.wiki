# Build

- using ubuntu:20.04

```
 $ sudo apt-get update
 $ sudo apt-get install -y build-essential git autoconf yasm libx264-dev

 $ git clone https://github.com/hangingman/comskip.git
 $ cd comskip
 $ git submodule init
 $ git submodule update
 $ ./bootstrap
 
 // ffmpegのディレクトリに移動してビルドする
 $ cd ffmpeg
 $ ./configure --enable-gpl --enable-version3 --disable-stripping --enable-libx264 --enable-shared
 $ make && make install

 // comskip本体をビルドする
 $ cd ../
 $ ./configure
 $ make && make install

 # comskipのラッパースクリプトを用意しているので使ってみてください
 # 実行するとCMカット、分離、結合まで自動でできます
 $ cd misc/
 $ chmod +x comskip_wrapper.sh
 $ ./comskip_wrapper.sh comskip.ini kill_la_kill_#6.ts
```