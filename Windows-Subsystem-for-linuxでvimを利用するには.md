## Terminal
TerminalはCmderを使う。

* 展開場所はおそらく、```C:\Program Files\cmder```で良い。

* プロパティーから必ず権限者モードで実行するようにしておく。

* Settingsからフォントを変更しておく。[Myrica-MM](https://github.com/pomutemu/milly/blob/master/Myrica-MM.ttf)をWindowsにインストールしてMain console fontとAlternative fontを両方こちらに変更する。

* ```C:\Program Files\cmder\config\user_profile.cmd```を編集して```wsl.exe```を追記することで、起動後すぐにLinuxが立ち上がった状態にできる。

## .bashrc

WSLでは起動時に.bashrcを読みにいかない。.bashrcを読ませるには.bash_profile(こちらは読み込まれる)に以下のスクリプトを追加する必要がある。
```
if [[ -f ~/.bashrc ]] ; then
      . ~/.bashrc           
fi                          
```

## lang
言語はかならずexport LANG=en_US.UTF-8に設定する。（自分の.bashrcにも追記してある。）
 export LANG=ja_JP.utf8を設定するとvimの日本語表記がぶっ壊れる。

## Package Manager

[NeoBundle](https://github.com/Shougo/neobundle.vim#if-you-are-using-unixlinux-or-mac-os-x)を利用する。利用にあたっては先に```sh ./install.sh```を実行すること。

## 矢印キーの利用

WSL上のvimはなぜか矢印キーが使えない。（vim以外の動作では通常通り使用可能。）どうしても必要なら```set term=builtin_ansi```を.vimrcに追記すれば利用可能だが、その代わりairlineの表示がぶっ壊れる。

## Language Server Protocol

***セキュリティの観点から禁止されていないことを確認すること。***

この.vimrcではcoc.nvimを利用してLSPを使用している。

使用する言語別にこの後の作業が異なるが、Rubyの場合[solargraph](https://github.com/neoclide/coc-solargraph#install)のReadme.mdにあるように必ず、gemのインストールを行ったあと、vim側の設定を行う。

またcoc.nvimはvimの8以上かnvimが必要なので、プリインストールされているvimのバージョンにも注意すること。

## git cloneから適用

dotfilesをgit cloneしても、.bashrcや.vimrcはcd ~のディレクトリしか見に行かないので、dotfiles以下にあるファイルは参照されない。
代わりにシンボリックリンクを張って、cd ~直下にあるように見せかける。

```
ln -sf ~/dotfiles/.vimrc ~/.vimrc
ln -sf ~/dotfiles/.bashrc ~/.bashrc
```


