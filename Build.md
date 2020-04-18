# Build

```
 $ git clone https://github.com/Hiroyuki-Nagata/comskip.git
 $ cd path/to/comskip/
 $ git submodule init
 $ git submodule update
 $ ./bootstrap
 
 // bootstrapでうまく行かなければ
 $ autoheader; aclocal; automake --add-missing; autoconf

 # ffmpegのディレクトリに移動してビルドする
 $ cd ffmpeg
 $ ./configure --enable-gpl --enable-version3 --disable-stripping --enable-libx264 --enable-shared
 $ make && make install

 # comskip本体をビルドする
 $ cd ../
 $ ./configure
 $ make && make install

 # comskipのラッパースクリプトを用意しているので使ってみてください
 # 実行するとCMカット、分離、結合まで自動でできます
 $ cd misc/
 $ chmod +x comskip_wrapper.sh
 $ ./comskip_wrapper.sh comskip.ini kill_la_kill_#6.ts
```