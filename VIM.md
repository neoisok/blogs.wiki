## How to install Vim plugins
1. You can install according to vim's official plugin install method
[VIM official doc github](https://github.com/vim/vim/blob/03c3bd9fd094c1aede2e8fe3ad8fd25b9f033053/runtime/doc/repeat.txt#L515)
2. Or package manager which make the install process easier than maintaining updates yourself.
## Manually(vim8 and above)
When you start Vim,it first processes your .vimrc file, and then it scans all directories in ~/.vim for plugins contained in pack/*/start.
By default your ~/.vim directory has no such file structure, so set that up with:

`$ mkdir -p ~.vim/pack/vendor/start`

than they'll automatically load when you launch Vim.
For example,try installing NERDTree

`$ git clone --depth 1 https://github.com/preservim/nerdtree.git \
  ~/.vim/pack/vendor/start/nerdtree`

Launch Vim and type this command:

`:NERDTree`
A file tree will open along the left side of your Vim window.
## Using a Vim package manager(any Vim version)

[vim-plugins](https://github.com/junegunn/vim-plug)


After install vim-plug your .vim directory will looks like
![vim directory](https://github.com/fulj/blogs/blob/master/images/vim/vim-plug_diresctory.jpg)

## Some useful plugins
文本对齐工具
[vim-easy-align](https://github.com/junegunn/vim-easy-align)

[YCM-Generator](https://github.com/rdnetto/YCM-Generator)

[NERDTree](https://github.com/preservim/nerdtree)
[常用配置](https://segmentfault.com/a/1190000015143474)

[VIM教程](https://danielmiessler.com/study/vim/)
## vim-plug 安装YouCompleteMe(这玩意目前还hold不住，以后有机会再尝试)
### 安装依赖
* Python3或Python2
* Clang
### clone
vim-plug管理器中中加入Plug 'valloric/youcompleteme'，输入命令:PlugInstall。  
重启VIm，然后输入指令，重启YCM服务器：:YcmRestartServer~
### 用YCM自带的一键脚本编译安装相关依赖
进入刚刚克隆的源码目录，执行install.py执行最简单的安装  
```
cd .vim/plugged/youcompleteme 
./install.py--clang-completer
```
