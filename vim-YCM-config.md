# Install YCM on my Computer (Year 2020)
    This wiki helps learning steps of intalling YCM for clickhouse and golang projects
## prerequre
   we use source code installtion. so gcc g++ 
   clickhouse require dev tool chain 9+ which means gcc9 g++9 to compile.
but we are not tend to compile code on my machine, because it really need huge resource
RAM CPU. here we just want to write codes.
```
sudo apt-get install gcc g++
```
## Install python3 dev
    YCM requre vim support python3
```
sudo apt-get install python3.5-dev
```
## Install vim
    uninstall old version vim (Optional)
```
dpkg -l | grep vim
## if has vim-common or vim-tiny THEN:
sudo apt remove vim-common vim-tiny
```
    We are in Year of 2020. Since YCM require vim 8+ we download the source code and install it.
```
git clone https://github.com/vim/vim.git

./configure --with-features=huge --enable-python3interp=yes --enable-fontset=yes  --enable-cscope=yes --enable-multibyte --disable-gui --enable-fail-if-missing  --prefix=/usr/local --with-compiledby='Professional operations'

sudo make && make install

```
run `vim --version ` if can not find vim or vim version no right. create softlink of /usr/local/bin/vim /usr/bin or fix the relatvie PATH

## vim config
   mv the config to home dir
## Install golang
  we install it to /usr/local
```
wget https://dl.google.com/go/go1.14.4.linux-amd64.tar.gz
tar xzvf go1.14.4.linux-amd64.tar.gz -C /usr/local
```
.bashrc
```
export GOROOT=/usr/local/go
export GOPATH=~/.gopath:~/mygo
export PATH=$PATH:$GOROOT/bin
```

## Intall pullgins
need went to golang.org download packets
set VPN

PC01 http proxy server (which connet out of GW) permit sharding (sharing 127.0.0.1 address no works)
VM-ubuntu bridge to Host machine  and set `export http_proxy=http://PC01-ipaddre:port`

THEN
vim switch to command mode

this command defined in vim plugins 
```
:PlugInstall
```
waiting a long time ......

## golang tools for coding
VPN still needed

vim switch to command mode

this command defined in vim plugins 
```
:GoInstallBinaries
```
waiting a long time ......

ps: sometime we need went to .vim/plugged/vim-go and run make install (OPTIONAL)

Now YCM we just download YCM code using plugin management tool, not install it yet
if you run vim show error:
`The ycmd server SHUT DOWN (restart with ':YcmRestartServer'). YC...M before using it. Follow the instructions in the documentation.`

Install YCM. YCM compile require cmake, but clickhouse also require cmake3.12+. we install newest cmake directly 

## NEWest cmake
```
wget https://github.com/Kitware/CMake/releases/download/v3.18.0-rc1/cmake-3.18.0-rc1.tar.gz
tar czvf cmake-3.18.0-rc1.tar.gz
cd cmake-3.18.0-rc1/
./configure
sudo make && make install
cmake --version
```

## Install YCM
```
cd ~/.vim/plugged/YouCompleteMe
(OPTIONAL)      git submodule update --init --recursive
(for golang)    python3 install.py --go-completer
(for c family)  python3 install.py --clang-completer

```

## YCM C++ configuration
```
===========
let g:ycm_global_ycm_extra_conf = "~/.vim/bundle/YouCompleteMe/third_party/ycmd/cpp/ycm/.ycm_extra_conf.py"
let g:ycm_global_ycm_extra_conf = "~/.vim/bundle/YouCompleteMe/third_party/ycmd/.ycm_extra_conf.py"
==========
```
## Install clang 8+
new shell may not support version8 or version 9 use new version number
```
wget https://apt.llvm.org/llvm.sh
chmod +x llvm.sh
sudo ./llvm.sh <version number>
./llvm.sh 9
```

==========

clickhouse

YCM generator use clang fake compile to generate ycm config
support cmake but not support ninja

change clickhouse Preload.cmake comment set(CMAKE_GENERATOR "Ninja" CACHE INTERNAL "" FORCE)