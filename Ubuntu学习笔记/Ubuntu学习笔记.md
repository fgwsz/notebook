# Ubuntu学习笔记
## 下载
进入官网下载页:<https://cn.ubuntu.com/download>  
点击`下载Ubuntu桌面版`按钮  
![](data/20240516094331.png)  
进入后向下翻,找到`Ubuntu xx.yy.z LTS`  
点击`其他下载`  
![](data/20240516094453.png)  
进入后向下翻,找到`BitTorrent`  
点击`Ubuntu xx.yy.z LTS`栏下的`Ubuntu 桌面版(64位)`按钮  
此时会下载`ubuntu-xx.yy.z-desktop-amd64.iso.torrent`  
![](data/20240516095053.png)
下载完成之后,使用BT下载工具打开这个`torrent`文件下载即可.  
最终得到一个`.iso`文件.
### 选择其他下载的原因
如果点击`下载xx.yy.z`按钮会开始下载  
但Chinese国情原因,下载速度会很慢(`kb/s`级别 
而且如果下载过程中一旦出现了中断,会造成此次下载失败
## 安装
### 制作U盘启动盘
首先选择一个大容量U盘(容量高于8GB),下载`rufus`.

`rufus`官网:<https://rufus.ie/zh/>

下载`rufus`之后直接打开.然后选中U盘盘符和之前准备好的`.iso`文件.
点击开始制作启动盘.
注意:制作启动盘,会将U盘格式化.在此之前请将U盘重要数据存放到其他设备中.
等待制作完成即可.
### 使用U盘启动盘进入
查询一下电脑型号对应的进入`BIOS`的方式.
在进入`BIOS`之后,
将启动模式`Boot Mode`设置为`UEFI`
在`UEFI`启动栏中将`USB Device`的位置上移到最上面的第一位.
保存并退出之后,此时正式使用U盘作为启动盘开机.
启动`Ubuntu`系统  
选中第一项`Try or Install Ubuntu`并回车  
![](data/20240516152406.png)  
### 语言
进入`install`界面后  
在左侧的语言栏选择系统语言,这里我选择的是`English`  
然后点击右侧的`Install Ubuntu`按钮  
![](data/20240516152557.png)  
### 键盘布局
进入`Keyboard layout`界面  
选择键盘布局  
我的选择都是`English(US)`  
然后点击`Continue`按钮  
![](data/20240516152928.png)  
### 安装模式
进入`Updates and other software`界面选择安装模式  
有两个选项:`Normal installation`/`Minimal installation`  
在`Normal installation`中,将安装所有 GUI 相关的应用程序  
在`Minimal installation`中只会安装基本的应用程序  
我的选择是`Normal installation`  
注意到`Other options`选项中还有2个选项  
当需要安装所有更新和第三方图形软件和`wifi`驱动程序和额外的媒体格式时  
可以勾选这两个选项,否则保持它们为未勾选状态  
最后,点击右下角的`Continue`按钮  
![](data/20240516153417.png)  
### 安装类型
进入`Installation type`界面选择安装类型  
勾选`Something else`  
点击右下角的`Continue`按钮  
![](data/20240516154146.png)  
### 磁盘分区
#### 新建一个磁盘分区并设置
进入`Installation type`磁盘分区窗口  
右下角的`New Partition Table`按钮用于创建一个新的磁盘分区  
![](data/20240516160631.png)  
点击`Continue`按钮,创建一个新的磁盘分区`free space`  
![](data/20240516160929.png)  
选中刚刚创建的磁盘分区`free space`  
然后点击`+`按钮即可对此分区进行设置  
![](data/20240516161230.png)  
#### 磁盘分区配置
给出一个案例来进行参考  
首先明确一下我的系统可用磁盘空间大概是`200GB`  
`/boot`  2GB  
`/home`  98GB  
`/`      98GB  
`/swap`  2GB  
1. `/boot`  
![](data/20240516162202.png)  
2. `/home`  
![](data/20240516162510.png)  
3. `/`  
![](data/20240516162644.png)  
4. `/swap`  
![](data/20240516162853.png)  
配置完成后,点击`Install Now`按钮开始安装  
![](data/20240516163107.png)  
弹出如下提示  
![](data/20240516163420.png)  
于是重新增加一个`EFI`分区(`(100,250MB]`MB,设置为500MB有备无患)  
![](data/20240516163648.png)  
配置完成后,点击`Install Now`按钮开始安装  
弹出如下提示  
![](data/20240516164101.png)  
于是重新增加一个`BIOS Boot`分区(`>=1MB`)  
![](data/20240516164309.png)  
配置完成后,点击`Install Now`按钮开始安装  
![](data/20240516164530.png)  
点击`Continue`按钮开始安装  
![](data/20240516164600.png)  
### 选择时区
进入`Where are you?`界面  
选择东8区的`Shanghai`  
点击`Continue`按钮  
![](data/20240516164743.png)  
### 账号密码
进入`Who are you?`界面  
输入如下信息  
`Your name`:名字  
`Your computer's name`:电脑名称  
`Pick a username`:普通用户名称(必须全部使用小写字母)  
`password`:密码  
勾选`Require my password to log in`按钮  
点击`Continue`按钮开始安装  
![](data/20240516165121.png)  
至此等待系统安装完成即可  
![](data/20240516170558.png)  
点击`Restart Now`按钮重启系统  
## 使用
### 打开终端
桌面右键单击  
点击`Open in Terminal`按钮  
![](data/20240516220107.png)  
此时终端已打开  
![](data/20240516220157.png)  
### 重启
点击右上角菜单栏  
点击`Power Off/Log Out`按钮  
点击`Restart`按钮  
![](data/20240516221541.png)  
### 安装中文输入法
首先安装一个超好用的ibus输入法:`Rime`
```bash
sudo apt install ibus-rime
```
点击右上角的`Settings`选项  
![](data/20240516214126.png)  
向下翻找到`Region & Language`选项卡  
点击右侧的`Manage Installed Languages`按钮  
![](data/20240516214333.png)  
点击`Install/Remove Languages`按钮  
![](data/20240516214628.png)  
勾选`Chinese(simplified)`选项  
点击`Apply`按钮  
![](data/20240516214726.png)  
`Language for menus and windows:`栏下出现`汉语(中国)`字样  
设置`Keyboard input method system:`栏为`IBus`  
点击`Close`按钮  
![](data/20240516214929.png)  
点击`Keyboard`选项卡  
点击`Input Sources`栏下`+`按钮  
![](data/20240516215256.png)  
点击`Chinese`按钮  
![](data/20240516215445.png)  
点击`Chinese(intelligent pinyin)`按钮  
点击`Add`按钮  
![](data/20240516215554.png)  
此时`Input Sources`栏下出现`Chinese(intellient pinyin)`  
点击右侧的按钮  
点击`Move up`按钮将中文输入法置顶  
![](data/20240516215758.png)  
打开终端,输入如下命令  
```bash
ibus-setup
```
此命令的作用:打开`ibus`管理页面  
点击`Input Method`选项卡下的`Add`按钮  
![](data/20240516220504.png)  
点击`Chinese`按钮  
![](data/20240516220615.png)  
点击`Intelligent Pinyin`按钮  
点击`Add`按钮  
![](data/20240516220712.png)  
切换到`General`选项卡下  
点击`Next input method:`右侧的`...`按钮  
![](data/20240516220957.png)  
#### 设置切换中英文输入法的快捷键为`Ctrl+Space`
> 注意:这是切换中文/英文2个输入法的快捷键  
> 不是中文输入法切换中/英输入的快捷键  
> 中文输入法切换中/英输入的快捷键是`shift`键  

取消勾选`Super`  
勾选`Control`  
点击`Apply`按钮  
点击`Close`按钮  
![](data/20240516221154.png)  
点击`Close`按钮  
![](data/20240516221343.png)  
重启系统  
开机后发现右上角菜单栏出现`中`字样按钮  
至此中文输入法安装成功  
![](data/20240516221810.png)  
启动`ibus`设置界面,
```bash
ibus-setup
```
点击`Input Method`标签栏下的`Add`按钮,  
添加`Chinese`下的`Rime`  
其他的设置和上述一开始的`Intelligent Pinyin`输入法一样  
可以在系统设置的`Keyboard`标签栏下添加新的中文输入法  
然后管理输入法的优先级顺序  
`Rime`默认的中文输出方式是中文繁体,在打字弹出输入框的情况下  
按`F4`可以切换到`明月拼音 简化字`即可输出中文简体  
### 安装/配置`Git`
#### 安装`Git`
```bash
sudo apt-get install git
git --version
```
#### 配置`Github`账号信息
```bash
git config --global user.name "your name"
git config --global user.email youremail@example.com
git config --list
```
#### 生成`ssh`密钥
```bash
ssh-keygen -t rsa -C "youremail@example.com"
gedit ~/.ssh/id_rsa.pub
```
把`~/.ssh/id_rsa.pub`里的全部内容复制到剪切板  
#### 连接到`github`
登录`github`账号  
点击`Settings`按钮  
![](data/20240516225837.png)  
切换到`SSH and GPG keys`栏  
点击`New SSH key`按钮  
![](data/20240516225951.png)  
`Title`输入标题  
`Key type`选择`Authentication Key`  
`Key`栏粘贴`~/.ssh/id_rsa.pub`里的全部内容  
![](data/20240516230339.png)  
至此添加`ssh`到`github`成功  
![](data/20240516230459.png)  
测试一下是否可以`ssh`到`github`  
```bash
ssh -T git@github.com
```
如下图所示,证明配置成功  
![](data/20240516231223.png)  
### 更换`apt`软件源
用`root`权限编辑`/etc/apt/sources.list`修改为如下内容:  
文件内容来自清华大学开源软件镜像站:
<https://mirrors.tuna.tsinghua.edu.cn/help/ubuntu/>  
以及阿里云镜像:
<https://developer.aliyun.com/mirror/ubuntu>  
```txt
# ============================================================================
# 清华源
# ============================================================================
# 默认注释了源码镜像以提高 apt update 速度,如有需要可自行取消注释
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-updates main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-updates main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-backports main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-backports main restricted universe multiverse

# 以下安全更新软件源包含了官方源与镜像站配置,如有需要可自行修改注释切换
deb http://security.ubuntu.com/ubuntu/ jammy-security main restricted universe multiverse
# deb-src http://security.ubuntu.com/ubuntu/ jammy-security main restricted universe multiverse

# 预发布软件源,不建议启用
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-proposed main restricted universe multiverse
# # deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-proposed main restricted universe multiverse
# ============================================================================
# 阿里云源
# ============================================================================
deb https://mirrors.aliyun.com/ubuntu/ jammy main restricted universe multiverse
deb-src https://mirrors.aliyun.com/ubuntu/ jammy main restricted universe multiverse

deb https://mirrors.aliyun.com/ubuntu/ jammy-security main restricted universe multiverse
deb-src https://mirrors.aliyun.com/ubuntu/ jammy-security main restricted universe multiverse

deb https://mirrors.aliyun.com/ubuntu/ jammy-updates main restricted universe multiverse
deb-src https://mirrors.aliyun.com/ubuntu/ jammy-updates main restricted universe multiverse

# deb https://mirrors.aliyun.com/ubuntu/ jammy-proposed main restricted universe multiverse
# deb-src https://mirrors.aliyun.com/ubuntu/ jammy-proposed main restricted universe multiverse

deb https://mirrors.aliyun.com/ubuntu/ jammy-backports main restricted universe multiverse
deb-src https://mirrors.aliyun.com/ubuntu/ jammy-backports main restricted universe multiverse
```
执行`sudo apt update`即可看到上述软件源更新的信息.  
但是可能会因为前期/软件配置一些原因,  
会发现一些没有写在`/etc/apt/source.list`里面的软件源信息,  
那么这些软件源信息保存在哪里呢?  
答案是在`/etc/apt/source.list.d/`这个文件夹里.  
### 安装`Vim/GVim 8.2`
1.方式一
打开`Ubuntu Software`  
![](data/20240517112556.png)  
搜索`GVim`然后点进去点击`install`按钮即可  
![](data/20240517112741.png)  
2.方式二
```bash
sudo apt install vim
sudo apt install vim-gtk3
```
### 删除无用的应用图标
系统图标:`/usr/share/applications`  
用户应用:`~/.local/share/applications`  
进入上述文件夹之后使用`grep`/`vim`的高亮查找功能锁定对应的文件,删除即可.  
### AppImage包如何使用
AppImage包本身是一个可执行文件  
但是需要先安装FUSE  
然后赋予可执行权限  
最后执行即可  
```bash
sudo apt-get install fuse
chmod +x ./xxx.AppImage
./xxx.AppImage
```
### 修改`gnome`显示样式
```bash
sudo apt install gnome-tweaks
gnome-tweaks
```
### 配置`ibus-rime`输入法
#### 设置横排显示候选项
```bash
gvim ~/.config/ibus/rime/build/ibus_rime.yaml
```
修改该文件的如下内容(#标注的)  
```yaml
style:
  cursor_type: insert
  horizontal: true #横排显示候选项
  inline_preedit: true
  preedit_style: composition
```
#### 使用`shift`切换的时候清除已输入字符
```bash
gvim ~/.config/ibus/rime/build/default.yaml
```
修改该文件的如下内容(#标注的)  
```yaml
ascii_composer:
  good_old_caps_lock: true
  switch_key:
    Caps_Lock: clear
    Control_L: noop
    Control_R: noop
    Eisu_toggle: clear
    Shift_L: clear #inline_ascii
    Shift_R: clear #commit_text
```
#### 重新配置`ibus-rime`
鼠标左键单击右上角的语言栏`ibus`图标  
鼠标左键单击选中`Chinese(Rime)`  
鼠标左键单击选中`部署`  
等待一会儿会显示提示`Rime is ready`  
至此重新配置ibus-rime成功  
### 使用`ripgrep`替换`grep`
安装  
```bash
sudo apt install ripgrep
rg --version
```
替换:在`~/.bashrc`中输入如下内容  
```bash
alias grep='rg'
```
注意:`rg`的命令行功能和`grep`并不完全相同,
有些`bash`脚本中调用`grep`命令还是推荐使用原版的`grep`.
### 更换`DNS`服务器
```bash
sudo gvim /etc/systemd/resolved.conf
```
添加如下内容并保存:  
```txt
DNS=8.8.8.8 114.114.114.114
FallbackDNS=8.8.8.8
```
然后依次执行如下命令:  
```bash
sudo systemctl restart systemd-resolved
sudo systemctl enable systemd-resolved
sudo mv /etc/resolv.conf /etc/resolv.conf.bak
sudo ln -s /run/systemd/resolve/resolv.conf /etc/
```
再查看/etc/resolv.conf文件就可以看到新的dns信息已经写入其中了.  
```bash
sudo gvim /etc/resolv.conf
```
`etc/resolv.conf`文件发现如下内容:  
```txt
nameserver 8.8.8.8
nameserver 114.114.114.114
```
此时更换DNS服务器完成  
### 修复`Grub` `Windows11`引导项
```bash
sudo gvim /etc/default/grub
```
设置默认启动项为第一个  
设置显示菜单  
设置停留时间为10秒  
```txt
GRUB_DEFAULT=0
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=10
```
保存上述更改,执行如下指令  
```bash
sudo update-grub
```
重启计算机即可解决
### 修复`Ubuntu`启动显示`SGX disable by BIOS`问题
```bash
sudo gvim /etc/default/grub
```
设置不使用`SGX`  
```txt
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash nosgx"
```
保存上述更改,执行如下指令  
```bash
sudo update-grub
```
重启计算机即可解决
### 修复`Ubuntu`开机时间长问题
打印启动时间信息  
打印启动时服务占比最多的10个服务  
```bash
systemd-analyze 
systemd-analyze blame | head -n 10
```
运行结果如下  
```txt
Startup finished in 4.429s (kernel) + 55.235s (userspace) = 59.665s 
graphical.target reached after 55.125s in userspace
31.520s plymouth-quit-wait.service
22.053s e2scrub_reap.service
15.839s snapd.seeded.service
14.751s snapd.service
13.303s networkd-dispatcher.service
11.637s udisks2.service
10.939s dev-sda6.device
 8.390s systemd-journal-flush.service
 7.438s grub-common.service
 7.416s NetworkManager-wait-online.service
```
关闭一些不必要的开机启动服务  
```bash
sudo systemctl stop plymouth-quit-wait.service
sudo systemctl stop e2scrub_reap.service
sudo systemctl stop snapd.seeded.service
sudo systemctl stop snapd.service
sudo systemctl disable plymouth-quit-wait.service
sudo systemctl disable e2scrub_reap.service
sudo systemctl disable snapd.seeded.service
sudo systemctl disable snapd.service
```
重启计算机  
遇到的问题:尝试上述操作之后,耗费时间的开机启动服务仍然开机启动,并没有被关闭
### 安装`spark-store`
进入官网下载页:<https://www.spark-app.store/download_latest>  
点击`软件本体`下的`点击下载`  
此时会弹出一个安装说明Q&A界面,点击界面右下角的`开始下载`按钮  
此时会跳转到gitee的界面,点击`下载`下的其中一个`spark-store_xxxx_amd64.deb`  
开始下载,下载完成之后,输入如下指令  
```bash
cd ~/Download
sudo dpkg -i spark-store_xxxx_amd64.deb # xxxx填下载的软件包的版本号
# 提示缺少一些软件依赖
sudo apt --fix-broken install
sudo dpkg -i spark-store_xxxx_amd64.deb # xxxx填下载的软件包的版本号
```
### 安装`wine`版微信
打开安装好的`spark-store`  
可以使用如下命令  
```bash
spark-store
```
在搜索框里面搜索`微信`  
找到`微信(wine)`应用点击安装`Download and Install`按钮即可开始安装  
安装完毕之后在开始菜单中点击对应的应用图标即可打开应用  
### 安装微信`linux`官方发布版本
微信`linux`官网:<https://linux.weixin.qq.com/>  
安装方式:  
下载`X86`版本下的`deb`安装包,然后使用如下指令进行安装:  
```bash
sudo dpkg -i WeChatLinux_x86_64.deb
```
如果安装时出现如下的错误:  
```txt
dpkg: error processing archive WeChatLinux_x86_64.deb (--install):
 trying to overwrite '/usr/share/applications/wechat.desktop', which is also in package electronic-wechat-icons-atzlinux 1.0.5
```
请使用如下的指令进行修复并重新安装:  
```bash
sudo apt remove electronic-wechat-icons-atzlinux
sudo dpkg -i WeChatLinux_x86_64.deb
```
启动方式:  
```bash
/usr/bin/wechat
```
注意:当微信`linux`官方版本正在运行的时候,使用上述指令无效(即不会打开第二个).  
### 安装`wine`
安装方式参考:<https://mirrors-i.tuna.tsinghua.edu.cn/help/wine-builds/>  
首先启用32位架构  
```bash
sudo dpkg --add-architecture i386
```
之后信任来自<https://dl.winehq.org/>的公钥  
```bash
sudo wget -nc -O /usr/share/keyrings/winehq-archive.key https://dl.winehq.org/wine-builds/winehq.key
```
注意:如果获取公钥提示错误,那么请使用如下命令重新获取  
```bash
sudo rm -rf /usr/share/keyrings/winehq-archive.key
sudo wget -nc -O /usr/share/keyrings/winehq-archive.key https://dl.winehq.org/wine-builds/winehq.key
```
注意:这里有一个不知道真伪性的方式,为了解决下载时的仓库冲突,我删除了如下文件  
这个文件的产生来源于`wine`官网的安装教程<https://wiki.winehq.org/Ubuntu_zhcn>  
上述官网教程网址请使用`OpenDNS`解析打开  
但是由于我国国情原因,无法连接到<https://dl.winehq.org>进行下载  
于是方式使用`wine`官网的安装方式,但是尝试之后会生成如下文件,为了避免干扰,  
索性直接删除  
```bash
sudo rm -rf  /etc/apt/sources.list.d/winehq-jammy.sources
```
新增`/etc/apt/sources.list.d/winehq.list`,内容为
```txt
deb [arch=amd64,i386 signed-by=/usr/share/keyrings/winehq-archive.key] https://mirrors.tuna.tsinghua.edu.cn/wine-builds/ubuntu/ jammy main
```
通过以下命令安装`winehq`  
```bash
sudo apt update
sudo apt install --install-recommends winehq-stable
```
安装完成之后,查看版本信息  
```bash
wine --version
```
至此`wine`安装完成  
### 安装`obs`
`obs`官网安装教程:<https://obsproject.com/download#linux>  
`obs`安装方式  
```bash
sudo add-apt-repository ppa:obsproject/obs-studio
sudo apt update
sudo apt install ffmpeg obs-studio
```
查看`obs`版本信息  
```bash
obs --version
```
启动`obs`  
```bash
obs
```
至此`obs`安装完毕  
### 设置`obs`进行`bilibili`直播推流
打开obs  
```bash
obs
```
#### 分享整个屏幕(声音采集电脑音频,不会采集麦克风和外部输入)
在最下方的`Source`面板下选择`+`按钮  
然后选择`Screen Caputure(PipeWire)`  
此时会弹出一个`Screen Share`窗口  
选中`Bulit-in display`按钮,然后点击`Share`按钮  
也可以选择`Screen Caputure(XSHM)`  
此时会弹出一个`Create/Select Source`窗口  
点击右下角的`OK`按钮即可  
#### 获取`bilibili`直播间串流密钥
进入bilibili官网:<https://www.bilibili.com/>  
登录个人帐号,然后点击个人头像,点击`个人中心`>>`直播中心`>>`我的直播间`  
快捷网址:<https://link.bilibili.com/p/center/index#/my-room/start-live>  
选择一个`直播分区`的标签  
然后点击`开始直播`  
然后将`串流密钥`复制到剪切板  
#### 开始直播推流
选中`obs`最上方菜单栏的`File`>>`Settings`>>`Stream`  
进入`Stream`设置界面  
`Service`选择`Bilibili Live - RTMP`  
`Server`选择`Chinese Mainland - Backup`  
`Server`也可以选择`Default`  
`Stream Key`中粘贴获取到的`bilibili`直播间串流密钥  
点击`OK`和`Apply`按钮  
然后点击`obs`右下角的`Controls`面板上的`Start Streaming`  
即可开始推流  
#### 关闭直播的方式
首先点击`obs`右下角的`Controls`面板上的`Stop Streaming`  
关闭推流  
然后进入<https://link.bilibili.com/p/center/index#/my-room/start-live>  
点击`关闭直播`按钮  
### 设置性能模式
#### 设置电源性能模式
打开控制中心  
```bash
gnome-control-center
```
选择`Power`面板  
在`Power Mode`面板下选择  
`Performance`高性能模式  
`Balanced`平衡模式  
`Power Saver`省电模式  

注意:

**性能模式**和**平衡模式**的核心区别在于 **CPU 的频率调度策略(即"调速器",
Governor)** 和 **硬件响应速度**.

简单来说:**性能模式追求"时刻满血",平衡模式追求"随用随给".**

1. 核心机制:CPU 频率调度策略

这是两者最本质的差别:

-   **性能模式**:将 CPU 调速器强制锁定为 **`performance`**.
这意味着 CPU 会**始终运行在最高可用频率**上,即使系统完全空闲,也不会降频.
系统不会为了省电而让 CPU"休息".

-   **平衡模式**:将 CPU 调速器设置为 **`schedutil`** 或 **`ondemand`**
(取决于内核版本).这意味着 CPU 频率会**动态缩放**.
当你在打字或浏览静止页面时,频率降到最低以省电;
当你点击应用或编译代码时,频率在**几毫秒内**迅速拉升到最高以应对负载.

2. 实际体验上的差异(感知层面)

| 对比维度 | 🚀 性能模式 (Performance) | ⚖️ 平衡模式 (Balanced) |
| :--- | :--- | :--- |
| **响应速度** | **极致顺滑**.点击图标|切换窗口|打开大文件时几乎零延迟,因为 CPU 随时待命. | **略有延迟**.在点击重载任务(如打开 Chrome 或 IDE)时,会有极其细微的"等 CPU 提频"的过程(约 10-50ms),虽然不明显,但重度用户能感知. |
| **功耗与续航** | **耗电巨大**.笔记本电池续航可能缩短 **20%~30%**,因为空闲时也在全速耗电. | **省电明显**.空闲时大幅降频,是笔记本脱离电源时的首选,能显著延长使用时间. |
| **发热与风扇** | **温度较高**.CPU 持续发热,风扇会频繁高速转动,噪音较大. | **温度平稳**.大部分时间处于低温状态,风扇安静,只有在高负载瞬间才会短暂启动. |
| **跑分性能** | **基准测试分数最高**(如 Geekbench 多核分数可达上限). | **跑分略低**(约 5%~10% 差异),但在长时间持续高负载(如视频渲染)下,两者最终完成时间差距并不大,因为平衡模式在检测到持续负载后也会拉满频率. |

3. 背后的硬件限制(重要)

需要注意的是,这两个模式都受到 **功耗墙(TDP)** 和
 **温度墙(Thermal Throttling)** 的限制:

-   在**性能模式**下,CPU 会优先触及"温度墙".一旦温度过高(如 90°C+),
系统为了物理安全依然会强制降频(触发降频保护),此时性能模式的效果会大打折扣.
因此,**性能模式在散热良好的台式机上效果最明显,在轻薄本上则容易被发热抵消优势.**

-   在**平衡模式**下,系统会优先避开"温度墙",通过主动降频来保持凉爽.

4. 我应该怎么选?

-   **首选"平衡模式"**(日常 90% 的情况):插着电源写代码|看网页|看视频时,
平衡模式足够流畅,且能让电脑保持安静凉爽,对硬件寿命更友好.
-   **切换到"性能模式"**(特定重载场景):当你在做
 **3D 渲染|大型游戏|大规模代码编译(如全量构建 Android/Linux 内核)**,
或者感觉系统明显卡顿时,切到性能模式可以榨干最后一滴性能,加快任务完成速度.

#### 查看`CPU`的当前管理模式  
```bash
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```
`scaling_governor`内容表示的含义:  
`performance`最高性能,最高频率,不考虑耗电  
`interactive`一开始使用最高频率,然后根据`CPU`负载慢慢降低  
`powersave`省电模式,通常以最低频率运行,系统性能会受到影响  
`userspace`可以在用户空间手动调节频率  
`ondemand`定时检查负载,根据负载来调节频率,负载低的时候降低`CPU`频率,
负载高的时候提高`CPU`频率  
`*`的意思表示匹配`CPU`编号  
#### 设置`CPU`性能模式
首先安装`cpufrequtils`  
```bash
sudo apt-get install cpufrequtils
```
安装完成后,可以使用如下命令来查看`CPU`的个数和实时频率信息  
```
cpufreq-info
```
注意:重要的一点是此命令可以查看`CPU`支持设置的性能模式  
```txt
analyzing CPU 0:
  driver: intel_pstate
  CPUs which run at the same hardware frequency: 0
  CPUs which need to have their frequency coordinated by software: 0
  maximum transition latency: 4294.55 ms.
  hardware limits: 400 MHz - 4.40 GHz
  available cpufreq governors: performance, powersave
```
上述`CPU`只支持设置为`performance`和`powersave`  
然后可以暂时设置一下性能模式(以设置`performance`模式为例)(重启会失效)  
```bash
sudo cpufreq-set -g performance
```
然后安装`sysfsutils`  
```bash
sudo apt-get install sysfsutils
```
使用管理员权限编辑`/etc/sysfs.conf`  
```bash
sudo gvim /etc/sysfs.conf
```
在文件的最后面增加如下内容(以设置`performance`模式为例)  
```txt
devices/system/cpu/cpu0/cpufreq/scaling_governor = performance
devices/system/cpu/cpu1/cpufreq/scaling_governor = performance
devices/system/cpu/cpu2/cpufreq/scaling_governor = performance
devices/system/cpu/cpu3/cpufreq/scaling_governor = performance
devices/system/cpu/cpu4/cpufreq/scaling_governor = performance
devices/system/cpu/cpu5/cpufreq/scaling_governor = performance
#按照上述语句的格式可以继续填写,语句的条数取决于计算机的CPU数量
```
也可以通过一个bash脚本来完成上述内容(请使用`root`账户来执行该脚本)  
```bash
#!/bin/bash
# 获取当前系统的cpu数量
cpu_count=$(nproc)
# 向/etc/sysfs.conf尾部增加语句
for ((i=0; i<cpu_count; i++)); do
    echo "devices/system/cpu/cpu$i/cpufreq/scaling_governor = performance" >> /etc/sysfs.conf
done
```
上述操作完毕之后,重启计算机,重启之后使用如下命令查看是否生效  
```
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
cpufreq-info
```
至此设置`CPU`性能模式结束  
除了上述的终端设置方式,还可以采用`GUI`窗口操作设置的方式  
安装`cpupower-gui`  
```bash
sudo apt-get install cpupower-gui
```
然后在开始菜单找到此应用的图标点击即可运行,
操作方式和上述设置方式类似,不再赘述.  
注意:这个`cpupower-gui`应用安装之后会将它自带的默认设置应用到计算机,
可能会覆盖掉终端方式设置的`CPU`性能模式,最好自己设置一下再使用.  
性能模式推荐:  
`ondemand`指的是平时以低速方式运行,当系统负载提高时候自动提高频率.
以这种模式运行不会因为降频造成性能降低,同时也能节约电能和降低温度.  
`performance`指满速运行(超频),即使系统负载非常低,`CPU`的频率也为最高频率,
性能很好,但是电量消耗较快,温度也高一些,这可能会对`CPU`和其他硬件造成损害,
从而降低硬件的使用寿命.  
#### 关于`CPU超频`(`Overclocking`)
这里引入`CPU超频`(超越基础时钟频率)的知识:  
首先可以在终端查一下计算机的`CPU`型号  
```bash
sudo apt-get install neofetch
neofetch
```
列举一个具体案例:  
例如查看到如下的`CPU`信息  
```txt
CPU: Intel i5-9400 (6) @ 4.100GHz 
```
我们可以通过`bing`搜索引擎来查看一下该型号`CPU`的基础频率信息  
```txt
2.90 GHz (4.10 GHz)
CPU核心数与基础频率 Intel Core i5-9400 有 6 个核心
Intel Core i5-9400 的时钟频率为 2.90 GHz (4.10 GHz)
```
也就是说我们的`CPU`的实时运行频率只要超过基础时钟频率(2.9GHz)
就属于`CPU超频`了.  
`performance`模式下`CPU`用最大运行频率(4.10GHz)运行属于`CPU超频`.  
已设置`performance`模式的`Intel Core i5-9400 CPU`的某一时刻的运行频率如下  
```bash
grep 'cpu MHz' /proc/cpuinfo
```

```txt
cpu MHz         : 800.000
cpu MHz         : 4066.256
cpu MHz         : 4046.383
cpu MHz         : 4048.137
cpu MHz         : 4076.363
cpu MHz         : 800.000
```
至此关于`CPU超频`的论述结束.  
### 设置应用为开机启动
打开开机启动设置界面  
```bash
gnome-session-properties
```
在这个界面上进行`Add`,`Remove`,`Edit`即可  
例如添加一个开机启动项目:开机启动`gvim`  
点击`Add`按钮会打开一个`Add Startup Program`界面  
在`Name:`中输入该启动项的名字`gvim`  
在`Command:`中输入执行该启动项的`bash`命令`gvim .`  
在`Comment:`中撰写该启动项的注释说明  
填写完毕之后点击窗口右下角的`Add`按钮  
至此一个开机启动项目添加成功  
注意:开机启动项目成功不代表会生效,
不难注意到每个开机启动项目前面都有一个勾选框,如果此勾选框被勾选,
则说明该开机启动项目是生效的  
根据需要编辑完成之后,点击窗口右下方的`Close`按钮关闭窗口  
至此,设置开机启动项结束  
上面讲了设置开机启动项需要应用的`bash`命令.  
但是怎么得到已经安装了的应用(可以在开始菜单中看到)的`bash`调用命令呢?  
1. 打开`System Monitor`(资源管理器)查看正在运行的应用的  
属性页中的`Command Line`就得到了这个应用的`bash`调用命令.  
2. 从源头解决问题:进入如下目录`/usr/share/applications/`  
查找你要找的应用的`.desktop`文件,使用文本编辑器打开这个文件进行查看.  
找到如下的一行.  
```bash
Exec=
```
`Exec=`后面的就是这个应用的`bash`调用命令.  
### 在桌面上显示键盘事件
安装`screenkey`  
```bash
sudo apt-get install screenkey
```
使用`screenkey`  
```bash
screenkey
```
设置`screenkey`  
打开`screenkey`之后会在屏幕最右上角的状态栏显示一个小图标(键盘图案)  
鼠标单击此图标,点击`Perferences`按钮进入设置界面  
#### 设置信息显示位置
设置界面的功能显示非常清晰,按照需求选择即可  
有一个比较麻烦的功能设置在此记录一下  
点击`Position`下的`Select window/region`即可开始选择显示信息的区域  
在合适的位置选中一个矩形框  
鼠标左键第一次点击的位置是矩形的左上角  
鼠标左键松开的位置是矩形的右下角  
至此设置显示信息区域完毕  
注意:不管字体字号设置如何,都不会超出显示区域的范围,
因此显示区域的宽度和高度尤为重要  
### 屏幕跟随鼠标光标位置放大/缩小(Zoom)
打开设置  
```bash
gnome-control-center
```
在`Keyboard`面板下滑动到最下方  
点击`Keyboard Shortcuts`面板下的`View and Customize Shortcuts`按钮  
在搜索框中搜索`Zoom`  
会显示如下搜索结果  
`Turn zoom on or off`设置`Zoom`功能打开/关闭  
`Zoom in`放大  
`Zoom out`缩小  
点击这三个搜索结果后面的快捷键即可重新设置该功能的全局快捷键  
为了使用方便,我设置了如下的快捷键组合:  
`Turn zoom on or off`设置`Ctrl+Space`  
`Zoom in`设置`Ctrl+8`  
`Zoom out`设置`Ctrl+/`  
注意:`Zoom`放大的区域中默认是以屏幕最中央为中心点放大的,
并不是以鼠标光标所在的点为中心点,
但是可以通过移动鼠标光标的位置来使得`Zoom`放大区域的矩形跟随鼠标光标移动.  
### 当操作系统版本信息不正确时如何还原
修改如下的两个文件:  
将`/etc/lsb-release`修改为如下内容:  
```txt
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=22.04 LTS
DISTRIB_CODENAME=jammy
DISTRIB_DESCRIPTION="Ubuntu 22.04 LTS"
```
将`/etc/os-release`修改为如下内容:  
```txt
PRETTY_NAME="Ubuntu (linux) 2022.04 LTS"
NAME="Ubuntu"
VERSION_ID="22.04 LTS"
VERSION="22.04"
VERSION_CODENAME=jammy
ID=ubuntu
ID_LIKE=Debian
HOME_URL="https://cn.ubuntu.com"
OS_LIKE="Ubuntu"
```
修复`Grub`引导项中的操作系统版本信息  
编辑文件`/etc/default/grub`  
将`GRUB_DISTRIBUTOR`这一行修改为如下内容
```txt
GRUB_DISTRIBUTOR=`lsb_release -i -s 2> /dev/null || echo Ubuntu`
```
然后重新生成`Grub`配置文件,以应用修改  
```bash
sudo update-grub
```
重新启动计算机,以使修改生效  
如果此时还是没有识别到正确的操作系统信息,
请直接编辑`/boot/grub/grub.cfg`的内容来进行手动修改引导项中操作系统信息  
重新启动计算机,以使修改生效  
### 修改`Grub`引导菜单界面的颜色
编辑`/boot/grub/grub.cfg`的这两行  
下面的第一行是设置菜单的字体颜色和背景颜色  
下面的第二行是设置正在选中的菜单项的字体颜色和背景颜色  
```txt
set menu_color_normal=white/black
set menu_color_highlight=yellow/blue
```
修改完成之后,重新启动计算机,以使修改生效  
### 安装缺失的字体
查看系统已安装的全部字体  
```bash
fc-list
```
查找已安装的字体  
```bash
fc-list | grep [regex] # 这里[regex]指的是正则表达式
```
建立一个文件夹(以`my-fonts-dir`为例)
用于存放已经下载好的系统缺失的字体文件(`.ttf`)  
```bash
#复制字体文件夹到/usr/share/fonts/目录下
sudo cp -r my-fonts-dir /usr/share/fonts/
cd /usr/share/fonts/my-fonts-dir/
#生成字体索引信息
sudo mkfontscale
sudo mkfontdir
#更新字体缓存
fc-cache
```
### 升级`nodejs`和`npm`到最新版本
如果已经安装过`nodejs`,请使用如下命令删除:  
```bash
sudo apt-get purge nodejs
sudo apt remove libnode-dev
sudo dpkg --remove --force-remove-reinstreq libnode-dev
sudo dpkg --remove --force-remove-reinstreq libnode72:amd64
```
删除之后,使用如下命令安装最新版`nodejs`和`npm`  
```bash
sudo apt update
sudo apt install curl
# 下面的18指的是nodejs的大版本号,填入你需要的最新版版号即可
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
```
最后输入如下命令查看一下安装好的`nodejs`和`npm`的版本信息  
```bash
node -v
npm -v
```
### 安装`Steam`
进入`Steam`官网下载页面<https://store.steampowered.com/about/>  
点击`安装 STEAM`按钮开始下载`steam_latest.deb`  
下载完成之后,在终端进入`steam_latest.deb`的所在目录,输入如下命令:  
```bash
sudo dpkg -i steam_latest.deb # 安装steam
steam # 运行steam
```
至此`Steam`安装完成.
### 文件管理器文件显示视频缩略图
```bash
sudo apt install gstreamer1.0-libav
sudo apt install ffmpegthumbnailer
```
输入上述命令,重新打开文件管理器,就能看到视频文件的缩略图.  
### 增大`gnome`显示字体
```bash
gnome-control-center
```
输入上述命令打开设置.  
然后选中`Accessibility`>>`Seeing`>>`Large Text`按钮,点击打开.  
至此,增大`gnome`显示字体完成.  
### 安装flash
安装`flash`  
```bash
sudo apt-get update
sudo apt install flash
flash --version
```
`Edge`浏览器安装`flash`插件  
打开`Edge`浏览器的插件商店,搜索并安装`Ruffle-Flash Emulator`插件.  
### 安装`GBA`模拟器`mGBA`
`mGBA`模拟器官网下载地址:<https://mgba.io/downloads.html>  
选择对应的`Ubuntu`版本下载安装包即可.  
下载下来之后是`***.tar.xz`压缩包.  
使用归档管理器解压缩会得到3个`.deb`安装文件.  
右键点击其中的`mgba-qt.deb`选择`Open With Software Install`左键单击,  
如果没有没有上述的右键菜单选项,可以使用两种方式解决.  
1. 选择`Open With Other Application`选项左键单击,  
然后选择`Software Install`选项,点击`Select`按钮.  
2. 选择`Properties`选项左键单击,  
选中`Open With`选项卡,选中`Software Install`,然后点击`Set as default`按钮.  
(更改文件拓展名的默认打开应用)  

打开之后会有一段等待的时间,然后会打开应用商店跳转到`mGBA`应用页面,  
点击`Install`按钮,会跳出一个输入用户密码的页面,输入完用户密码,  
等待安装完毕即可.  
安装完毕之后,使用如下命令运行.  
```bash
mgba-qt
```
### 查看攻击者的`ip`地址
查看用户登录的ip地址.  
```bash
last --ip
```
查看日志条数  
```bash
wc -l /var/log/auth.log
```
查看日志中密码验证失败的条数  
```bash
grep "Failed password" /var/log/auth.log | wc -l
```
查看日志中密码验证失败的日志行  
```bash
grep "Failed password" /var/log/auth.log
```
### 使用`Epson Scan2`连接网络打印机(`Epson`打印机)进行纸质文件扫描
安装`avahi-browse`(查找局域网网络打印机的工具)  
```bash
sudo apt-get install avahi-utils
```
安装完之后,使用如下命令来搜索可用的网络打印机  
```bash
avahi-browse --all -t -r
```
将搜索到的网络打印机的`ip`地址记录下来,后面要用到.  
下载`Epson Scan2`  
下载网址:<https://support.epson.com.cn/linux/en/epsonscan2.php>  
进入之后根据操作系统进行选择即可.  
下载完成之后会是一个`xxx.tar.gz`  
使用归档管理器解压缩之后,会发现是一个文件夹,进入这个文件夹,  
运行里面的`install.sh`即可完成`Epson Scan2`的安装.  
使用如下命令来打开`Epson Scan2`  
```bash
epsonscan2
```
进入之后会发现,有一个打印机的驱动选择界面,如果没有找到打印机驱动,  
那么会显示一个`Add`按钮,双击这个`Add`按钮,  
在`Address`栏输入上面使用`avahi-browse`获取到的网络打印机的`ip`地址,  
然后点击`OK`即可开始和网络打印机进行连接,  
稍微等待一会儿,等待连接完成,会弹出一个打印机`Information`窗口,  
在这个窗口中进行扫描设置,将纸质文件放到打印机的扫描平台上,  
设置完毕之后,点击右下角的`Scan`按钮,即可开始扫描,  
也可以先点击左下角的`Preview`按钮,进行扫描结果的预览,然后重新调整设置等等,  
至此设置完毕,开始愉快地扫描吧.  
### 永久关闭错误弹窗
在`Ubuntu`使用过程中,有时会经常弹出提示框"检测到系统程序出现问题",怎么回事?  
原因:这是`Ubuntu`中的系统错误弹窗,一旦有一个程序崩溃了,  
你就会看到"检测到系统程序出现问题"的弹窗.  
解决办法:  
想要不再弹出`Ubuntu`中的上述弹窗,需要将`Apport`禁止,  
并且彻底地摆脱`Ubuntu`系统中的程序崩溃报告,  
具体做法是编辑`/etc/default/apport`文件最后一行,  
把`enabled=1`改为`enabled=0`,然后保存并关闭该文件.  
### `dpkg`错误`E: Sub-process /usr/bin/dpkg returned an error code (1)`
在使用`sudo apt-get install`的时候出现如下错误:  
```bash
dpkg: error processing package shim-signed (--configure):
 installed shim-signed package post-installation script subprocess returned error exit status 127
Errors were encountered while processing:
 shim-signed
E: Sub-process /usr/bin/dpkg returned an error code (1)
```
解决方式:  
```bash
sudo mv /var/lib/dpkg/info /var/lib/dpkg/info.bak
sudo mkdir /var/lib/dpkg/info
sudo apt-get update
sudo apt-get install shim-signed
sudo mv /var/lib/dpkg/info/* /var/lib/dpkg/info.bak/
sudo rm -rf /var/lib/dpkg/info
sudo mv /var/lib/dpkg/info.bak /var/lib/dpkg/info
```
由此引出一个更加通用的解决方案:专门针对`dpkg`返回错误代码`(1)`  
```bash
#!/bin/bash
sudo mv /var/lib/dpkg/info /var/lib/dpkg/info.bak
sudo mkdir /var/lib/dpkg/info
sudo apt-get update
sudo apt-get -f install
sudo mv /var/lib/dpkg/info/* /var/lib/dpkg/info.bak/
sudo rm -rf /var/lib/dpkg/info
sudo mv /var/lib/dpkg/info.bak /var/lib/dpkg/info
```
### 安装`NDS`模拟器`melonDS`
安装并生成执行文件:  
```bash
sudo apt install cmake extra-cmake-modules libcurl4-gnutls-dev libpcap0.8-dev libsdl2-dev libarchive-dev libenet-dev libzstd-dev
sudo apt install qt6-base-dev
sudo apt install qt6-base-private-dev
sudo apt install qt6-multimedia-dev
sudo apt install libqt6svg6-dev
cd ~/Downloads
git clone https://github.com/melonDS-emu/melonDS
cd melonDS
cmake -B build
cmake --build build -j$(nproc --all)
```
生成的可执行文件的路径:`~/Downloads/melonDS/build/melonDS`  
运行`melonDS`模拟器:  
```bash
~/Downloads/melonDS/build/melonDS
```
### 安装`7-zip`
```bash
sudo apt-get install p7zip-full
```
### 安装`Vim/GVim 9.1`
安装方式来自于`Vim`官方发布的`vim-appimage`仓库的`releases`页:  
<https://github.com/vim/vim-appimage/releases/tag/v9.1.0995>
```bash
wget -O ~/Downloads/gvim.appimage https://github.com/vim/vim-appimage/releases/download/v9.1.0995/GVim-v9.1.0995.glibc2.29-x86_64.AppImage
wget -O ~/Downloads/vim.appimage https://github.com/vim/vim-appimage/releases/download/v9.1.0995/Vim-v9.1.0995.glibc2.29-x86_64.AppImage
chmod +x ~/Downloads/gvim.appimage
chmod +x ~/Downloads/vim.appimage
```
安装完成之后,需要将老版本的`Vim/GVim 8.2`的命令行启动方式替换掉.  
在`.bashrc`中进行如下修改:  
```bash
alias gvim='~/Downloads/gvim.appimage'
alias vim='~/Downloads/vim.appimage'
```
存在的问题:  
1. `GVim 9.1`无法使用中文输入法;  
2. `GVim 9.1` `Netrw` `x`打开文件的功能无效.  

综上还是继续使用`Vim/GVim 8.2`好了.  
此外还有一个未尝试的待选项`vim-gtk3 9.1`.  
### 关闭`IBus`在应用窗口中启用内嵌编辑模式
关闭`IBus`在应用窗口中启用内嵌编辑模式功能,  
有助于解决一部分应用程序中无法使用`IBus`来输入非英文文字的问题.  
使用如下命令来打开`IBus`设置界面:  
```bash
ibus-setup
```
点击`General`选项卡,取消勾选`Embed preedit text in application window`选项.  
重启计算机,应用生效.  
### 解决输入法悬浮框无法弹出问题
输入法悬浮框突然间无法弹出了,这是怎么一回事呢?  
有可能是`IBus`运行异常退出导致的.  
使用如下命令来重启`IBus`,看是否可以解决上述问题:  
```bash
ibus-daemon -r -d -x
```
### 解决使用`ssh`连接`Github`的端口`22`时出现连接超时的问题
在使用`git pull`的时候弹出如下报错信息:  
```txt
ssh: connect to host github.com port 22: Connection timed out
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
```
解决方式:  
在`~/.ssh/`文件夹下新建一个文件名为`config`的文本文件,输入如下内容:  
```txt
Host github.com
User 这里填写你注册github帐号时使用的邮箱地址
Hostname ssh.github.com
PreferredAuthentications publickey
IdentityFile ~/.ssh/id_rsa
Port 443
```
然后测试一下是否可以正常使用`ssh`连接到`github`.  
```bash
ssh -T git@github.com
```
弹出如下的提示信息:  
```txt
The authenticity of host '[ssh.github.com]:443 ([20.205.243.160]:443)' can't be established.
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:1: [hashed name]
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```
输入`yes`即可,弹出如下的提示信息:  
```txt
Warning: Permanently added '[ssh.github.com]:443' (ED25519) to the list of known hosts.
Hi fgwsz! You've successfully authenticated, but GitHub does not provide shell access.
```
看来现在已经可以使用`ssh`正常连接`github`了,  
不过是将原先访问的`22`端口改为了访问`443`端口.  
### 解决系统无法发出声音的问题
安装`pavucontrol`工具:  
```bash
sudo apt install pavucontrol
```
运行`pavucontrol`工具:  
```bash
pavucontrol
```
在最上方的菜单栏选中`Configuration`选项,  
选择`Built in Audio`的`Profile`文件,  
选择`Digital Stereo(HDMI) Output`,  
这时可以打开一首歌曲,看一下此时系统能不能发出声音.  
可以发出声音的话,配置完毕.  
### 更新`GCC`版本到`13.1.0`
```bash
#!/bin/bash
sudo apt install build-essential # gcc-11 g++-11
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt install gcc-13 g++-13 libgcc-13-dev libstdc++-13-dev -y
# 出现依赖冲突运行如下注释的2行
#sudo apt --fix-broken install
#sudo apt install gcc-13 g++-13 libgcc-13-dev libstdc++-13-dev -y
# 移除旧配置
sudo update-alternatives --remove-all gcc
sudo update-alternatives --remove-all g++
sudo rm /etc/alternatives/gcc /etc/alternatives/g++  # 删除残留符号链接
# 重新注册(明确指定路径和优先级)
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 130 \
                         --slave /usr/bin/g++ g++ /usr/bin/g++-13
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-11 110 \
                         --slave /usr/bin/g++ g++ /usr/bin/g++-11
# 切换版本
sudo update-alternatives --config gcc
gcc -v
g++ -v
```
### 解决`2025.08.20`开始大陆强制关闭国外站点`443`端口的问题
#### `github.com`的`443`端口无法访问的问题
`ssh`连接`Github`的端口`22`时出现连接超时的问题
在使用`git pull`的时候弹出如下报错信息:  
```txt
ssh: connect to host github.com port 443: Connection timed out
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```
解决方式:  
在`~/.ssh/`文件夹下新建一个文件名为`config`的文本文件,输入如下内容:  
```txt
Host github.com
User 这里填写你注册github帐号时使用的邮箱地址
Hostname ssh.github.com
PreferredAuthentications publickey
IdentityFile ~/.ssh/id_rsa
Port 22
```
然后测试一下是否可以正常使用`ssh`连接到`github`.  
```bash
ssh -T git@github.com
```
弹出如下的提示信息:  
```txt
The authenticity of host 'ssh.github.com (20.205.243.160)' can't be established.
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:1: [hashed name]
    ~/.ssh/known_hosts:4: [hashed name]
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```
输入`yes`即可,弹出如下的提示信息:  
```txt
Warning: Permanently added 'ssh.github.com' (ED25519) to the list of known hosts.
Hi fgwsz! You've successfully authenticated, but GitHub does not provide shell access.
```
看来现在已经可以使用`ssh`正常连接`github`了,  
不过是将原先访问的`443`端口改为了访问`22`端口.  
### 关闭`Wayland`使用`X11`
编辑GDM配置文件,输入以下命令以编辑GDM的配置文件:
```bash
sudo gvim /etc/gdm3/custom.conf
```
禁用Wayland找到以下行并取消注释(删除前面的#),然后确保设置为false:
```bash
WaylandEnable=false
```
保存并退出
重启系统,输入以下命令以重启系统:
```bash
sudo reboot
```
验证切换结果,系统重启后,运行以下命令检查当前显示服务器:
```bash
echo $XDG_SESSION_TYPE
```
### 安装截图软件`Snipaste`
进入`Snipaste`官网:<https://zh.snipaste.com/>

选择`免费下载/安装`栏目下的`下载 Snipaste 2 桌面版`中的`Linux AppImage(x86_64)`

下载完成之后,可以使用如下命令运行截图软件,下面的`XXX`指的是下载的软件的版本号:
```bash
chmod +x ./Snipaste-XXX-x86_64.AppImage # 赋予可执行权限
./Snipaste-XXX-x86_64.AppImage # 执行即可
```
可以将上述对应的命令设置为开机启动.

`Snipaste`的截图快捷键默认是`F1`,
全屏截图选择是`Alt + A`,
将当前框选范围作为图像复制到剪切板是回车键`Enter`,
退出截图是`Esc`.
### 安装`QQ`
进入`QQ`官网下载页:<https://im.qq.com/linuxqq/index.shtml>

选择对应的`x86版下载`下面的`.deb`下载.
下载完成之后,
使用如下命令进行安装:

下面的`XXX`指的是下载的软件的版本号
```bash
sudo dpkg -i QQ_XXX.deb
```
### 安装`Edge`浏览器
进入`Edge`官网下载页:<https://www.microsoft.com/zh-cn/edge/download>

选择对应的`Linux(.deb)`下载.
下载完成之后,
使用如下命令进行安装:

下面的`XXX`指的是下载的软件的版本号
```bash
sudo dpkg -i microsoft-edge-stable_XXX_amd64.deb
```
### 修复`sudo:Name or service not known`提示
在使用`sudo`命令时出现了如下的提示:

其中XXX是计算机的名称
```bash
sudo: unable to resolve host XXX: Name or service not known
```
解决:
1. 编辑`/etc/hosts`文件

取消如下两行前的`#`,在下面的第一行的`localhost`后面添加上当前计算机的名称,
保存并退出
```txt
127.0.0.1   localhost XXX
::1         localhost
```
2. 执行如下命令
```bash
sudo systemctl restart NetworkManager
```
至此,再次使用`sudo`命令时发现不再弹出提示.
### 安装`WPS Office`
打开系统自带的应用商店,搜索`WPS Office 2019 - Multi-Language`,点击安装,
等待安装完毕即可.
### 使用`obs`录制视频
#### `obs`录制视频设置
点击最右下角的`[控件]`面板里的`[设置]`按钮进入设置页.
```txt
[输出]=>[录像]
    输出模式:高级
    录制格式:mkv
    音轨:1
    编码器:x264
    码率控制:VBR
    比特率:12000Kbps
    CRF:23
    关键帧间隔:0
        设置完毕,点击最下方的[应用]按钮
[视频]
    基础画布分辨率:1920x1080
    输出画布分辨率:1920x1080
    缩小方法:双立方
    常用FPS值:60
        设置完毕,点击最下方的[应用]按钮
[音频]
    采样率:48kHz
    声道:立体声
        设置完毕,点击最下方的[应用]按钮
```
#### `obs`录制视频具体流程
点击最右下角的`[控件]`面板里的`[开始录制]`按钮开始录制.

点击最右下角的`[控件]`面板里的`[结束录制]`按钮结束录制.
#### 设置`obs`录制视频快捷键
首先需要保证`obs`是打开的状态.
点击最右下角的`[控件]`面板里的`[设置]`按钮进入设置页.
```txt
[热键]
    开始录制:Control + Alt + R
    结束录制:Control + Alt + S
    暂停录制:Control + Alt + P
    恢复录制:Control + Alt + U
        设置完毕,点击最下方的[应用]按钮
```
此时使用热键进行录制和结束录制就非常方便了.
### 使用`brasero`刻录光盘数据
安装`brasero`:
```bash
sudo apt install brasero
```
运行`brasero`:
```bash
brasero
```
此时会打开一个图形界面.
单击`Data project`,点击`+`号添加需要刻录到光盘之中的文件.

选择要写入到光盘之中的文件,然后点击右下角的`Burn`按钮,即可进入下一步设置.

在点击`Burn`按钮之前可能会出现一些情况,导致无法选中光盘的盘符,
而是新建一个`brasero.iso`文件,而非写入光盘之中.

出现这种情况的根源在于有一些光盘是`CD/DVD+R`(支持多次刻录的是`CD/DVD+RW`),
它们只能刻录一次,已经刻录过之后,就无法再次刻录写入数据了,只能读取文件.

因此,当出现这种情况时,`brasero`会自动放弃写入光盘,转为新建一个`.iso`文件.

如果没有出现上述情况,接下来就是`Burn`设置页.

如果是只写入一张光盘的话,请直接点击右下角的`Burn`按钮即可.
如果是需要连续写入多张光盘的话,请点击下面中间的`Burn Serveral Copies`按钮.

之后等待刻录完成.刻录成功或者失败之后,会显示提示信息,然后弹出光盘.
### 修复中文字体形状显示异常(日文字形)
我们会发现在使用一些中文文字的时候,会发现字体的形状显示得很奇怪,
例如:`失`这个字的显示,看起来和其他字的宽度不同.

这种现象大概率是在使用`noto`字体,
`noto`默认字形优先级日文比中文要高,
所以字形会看起来怪怪的.
```bash
sudo gvim /etc/fonts/conf.d/64-language-selector-prefer.conf
```
编辑上述文件,
将`Noto Sans CJK SC`与`Noto Sans Mono CJK SC`的优先级置于`JP`或`TC`之前,
保存后即可恢复正确中文字形.

修改后的文件内容类似如下:
```xml
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "fonts.dtd">
<fontconfig>
	<alias>
		<family>sans-serif</family>
		<prefer>
			<family>Noto Sans CJK SC</family>
			<family>Noto Sans CJK TC</family>
			<family>Noto Sans CJK HK</family>
			<family>Noto Sans CJK JP</family>
			<family>Noto Sans CJK KR</family>
			<family>Lohit Devanagari</family>
			<family>Noto Sans Sinhala</family>
		</prefer>
	</alias>
	<alias>
		<family>serif</family>
		<prefer>
			<family>Noto Serif CJK SC</family>
			<family>Noto Serif CJK TC</family>
			<family>Noto Serif CJK JP</family>
			<family>Noto Serif CJK KR</family>
			<family>Lohit Devanagari</family>
			<family>Noto Serif Sinhala</family>
		</prefer>
	</alias>
	<alias>
		<family>monospace</family>
		<prefer>
			<family>Noto Sans Mono CJK SC</family>
			<family>Noto Sans Mono CJK TC</family>
			<family>Noto Sans Mono CJK HK</family>
			<family>Noto Sans Mono CJK JP</family>
			<family>Noto Sans Mono CJK KR</family>
		</prefer>
	</alias>
</fontconfig>
```
### 解决`sudo`命令出现找不到主机名问题
错误提示如下:  
```txt
sudo: unable to resolve host Computer: No address associated with hostname
```
输入的命令进行解决:  
```bash
# 获取当前主机名并自动添加到 hosts 文件
echo "127.0.1.1 $(hostname)" | sudo tee -a /etc/hosts
```
### 解决`/home`空间不够用的时候,将部分文件转存到`/`下的方法
```bash
# 在`/`新建一个空文件夹
sudo mkdir /extra_space
# 在`/home`新建一个空文件夹
mkdir ~/RootExtraSpace
# 使用绑定操作绑定两个文件夹
sudo mount --bind /extra_space/ ~/RootExtraSpace
# 赋予名为[用户名]的用户`/extra_space`文件夹的root用户访问权限
# sudo chown -R [用户名]:[用户名] /extra_space
# 下面以[用户名]为fgwsz为例
sudo chown -R fgwsz:fgwsz /extra_space
```
在上述方法中,`mount --bind` 是临时挂载,重启后自然失效;

而 `chown` 修改的权限是持久的,但绑定丢失后,
`~/RootExtraSpace` 只是一个空目录(因为不再指向 `/extra_space`),
所以用户会觉得"没有访问权限"(实际上是目录为空或指向了原空目录).

#### 根本原因
- **绑定挂载** 只存在于当前内核的挂载表中,重启后需重新挂载.
- `/extra_space` 本身在根目录下,如果根分区和 `/home` 不是独立分区,
那么 `/extra_space` 实际上使用的还是根分区的空间,
**并没有额外增加可用空间**,只是多了一个入口.

#### 解决方案(持久化绑定)
将绑定挂载写入 `/etc/fstab`,让系统每次启动时自动挂载.

##### 步骤:
1. **编辑 fstab**  
   ```bash
   sudo gvim /etc/fstab
   ```
   添加以下行(将 `username` 替换为你的实际用户名):
   ```
   /extra_space   /home/username/RootExtraSpace   none   bind   0   0
   ```
   - 第一列:源目录(实际存储位置)
   - 第二列:目标挂载点(你 home 下的目录)
   - 第三列:文件系统类型 `none`
   - 第四列:选项 `bind`
   - 第五|六列:转储和检查参数,填 `0 0`

2. **确保挂载点存在**  
   ```bash
   mkdir -p /home/username/RootExtraSpace
   ```

3. **测试挂载**(无需重启)  
   ```bash
   sudo mount -a
   ```
   这条命令会读取 `/etc/fstab` 并挂载所有未挂载的项,检查是否成功.

4. **调整权限**(一次性设置,重启后保留)  
   你已经执行过 `chown`,但如果将来重新创建了 `/extra_space`,可能需要再执行一次:
   ```bash
   sudo chown -R username:username /extra_space
   ```
### 设置`wine`的分辨率和画面缩放
使用如下命令调出`wine`配置程序`winecfg`:
```bash
winecfg
```
选中`Graphics`选项卡下的如下设置:
```txt
[O] Emulate a virtual desktop
    Desktop size: 1920 x 1080
Screen resolution:
    200 dpi
```
然后点击`Apply`和`OK`按钮.
至此设置完毕.
### 往可重复读写光盘追加内容（growisofs 版）

适用于 **DVD+RW / DVD-RW** 光盘。CD-RW 不能用 growisofs，需要换 `xorriso` 或 `wodim`。

---

#### 第一步：确认光盘类型

```bash
dvd+rw-mediainfo /dev/sr0
```

看 `Mounted Media` 一行：
- 显示 `DVD+RW`、`DVD-RW`、`DVD+R`、`DVD-R` → 可以用 growisofs
- 显示 `CD-RW`、`CD-R` → 不能用 growisofs

同时记下 `Free Blocks` 或剩余空间，确认够放新文件。

#### 第二步：确认光盘上已有文件系统

```bash
lsblk -f /dev/sr0
```

`FSTYPE` 显示 `iso9660` 或 `udf` → 盘上已有文件系统，可以用 `-M` 追加。

如果是空白盘（没有 FSTYPE），第一次写入要用 `-Z`，不能用 `-M`。

#### 第三步：追加数据

```bash
growisofs -M /dev/sr0 -J -R /要追加的文件或目录/
```

参数说明：

| 参数 | 作用 |
|---|---|
| `-M /dev/sr0` | 追加模式，把新内容合并进光盘已有文件系统，不覆盖旧数据 |
| `-J` | Joliet 扩展，Windows 下能看长文件名 |
| `-R` | Rock Ridge 扩展，Linux 下能看长文件名和权限 |
| 最后的路径 | 要追加的文件或目录，可以是多个 |

示例：

```bash
growisofs -M /dev/sr0 -J -R ./报告.pdf ./图片/
```

#### 第四步：验证

```bash
sudo mount /dev/sr0 /mnt
ls /mnt
sudo umount /mnt
```

能看到旧文件和新追加的文件，就说明成功。

---

#### 注意事项

1. **不要加 `-dvd-compat`**：它会封盘（写 lead-out），之后就不能再追加了。只有确定这张盘以后不再写入时才加。
2. **`-J -R` 要和第一次刻录时一致**：追加时用的 genisoimage 选项最好和首次写入相同，否则文件系统扩展可能不一致。
3. **`-M` 只能用于已有文件系统的盘**：空白盘第一次写入用 `-Z`：
   ```bash
   growisofs -Z /dev/sr0 -J -R /首次内容/
   ```
4. **容量要够**：追加前用 `dvd+rw-mediainfo /dev/sr0` 看剩余空间，确认新文件放得下。
5. **DVD-RW 有时需要先擦除**：如果 `-M` 报错，可能需要先 `dvd+rw-format -blank=full /dev/sr0` 完全擦除后重新用 `-Z` 写入。

---

#### 一句话模板

```bash
# 首次写入空白盘
growisofs -Z /dev/sr0 -J -R /首次内容/

# 之后每次追加
growisofs -M /dev/sr0 -J -R /新内容/
```

#### 编码问题：刻录中文，怎么规避光盘在追加写入时将原先的中文文件名变成 `__`

```bash
growisofs -M /dev/sr0 -J -joliet-long -R -input-charset utf-8 -output-charset utf-8 [你要追加写入的文件路径]
```

**说明：**

该命令用于向一张**已经初始化、尚未关闭、可多区段追加**的光盘追加写入文件，
并通过显式指定 UTF-8 字符集，避免 `growisofs/genisoimage` 在重建目录树时
把中文等非 ASCII 文件名误判为不可映射字符，从而替换成 `__`。

参数含义如下：

| 参数 | 作用 |
|---|---|
| `growisofs` | DVD/BD 刻录前端，负责调用底层 `genisoimage` 生成文件系统并写入光驱。 |
| `-M /dev/sr0` | 以多区段方式向已有光盘**追加合并**数据；`/dev/sr0` 是光驱设备，需按实际情况修改。空白盘初始化应使用 `-Z`，不是 `-M`。 |
| `-J` | 生成 Joliet 扩展，使 Windows 能正确显示中文和长文件名。 |
| `-joliet-long` | 放宽 Joliet 文件名长度限制，避免出现 `Joliet tree sort failed`。Joliet 长名仍有约 103 字符上限，超长仍可能回退。 |
| `-R` | 生成 Rock Ridge 扩展，使 Linux/Unix 保留长文件名、权限等信息。 |
| `-input-charset utf-8` | 告诉工具：源文件名按 UTF-8 解析，确保中文文件名被正确读入。 |
| `-output-charset utf-8` | 指定输出文件名字符集为 UTF-8，避免生成 ISO/Joliet 目录项时把中文替换为 `_`。 |
| `[你要追加写入的文件路径]` | 要追加的文件或目录。路径含中文、空格或引号时建议用双引号包裹，例如 `"./平原县“小角色大权限”整治工作.zip"`。 |

**原理：**

多区段追加写入时，`genisoimage` 需要重新生成新会话的目录树，
并把旧区段中的文件链接进来。如果字符集没有显式指定，
工具可能按默认字符集或系统 locale 处理文件名；
当中文无法映射时，就会用下划线 `_` 替代，导致文件名变成 `__`。

同时使用 `-J -R` 可兼顾 Windows 与 Linux 的显示需求，
`-joliet-long` 则避免中文长文件名触发表排序失败。
显式指定 `-input-charset utf-8 -output-charset utf-8`，
可以让源文件名读取和输出目录项使用统一的 UTF-8 编码，
降低追加写入时中文名被破坏的概率。

**注意事项：**

1. 该命令只能防止**本次追加及后续目录树重建时再次误编码**。如果旧区段中的中文名已经被写成 `__`，追加写入无法恢复原名；需要重新初始化整盘或换盘重刻。
2. 追加前确认光盘未挂载，例如可先执行 `udisksctl unmount -b /dev/sr0`；并确认盘片可追加、上次未关闭。可用 `dvd+rw-mediainfo /dev/sr0` 查看状态。
3. 建议系统 locale 为 UTF-8，可用 `locale` 检查；必要时临时设置 `export LANG=zh_CN.UTF-8` 或 `export LANG=en_US.UTF-8`。
4. 文件名不宜过长、目录层级不宜过深；超长名称仍可能回退到 ISO9660 规则而出现 `_`。
5. 若追加失败或盘片状态异常，先备份数据；可用 `genisoimage -J -joliet-long -R -input-charset utf-8 -output-charset utf-8 -o test.iso [路径]` 先生成镜像，再用 `isoinfo -J -l -i test.iso` 检查中文名，确认无误后再刻录。

**结论：** 该命令通过 `-J -joliet-long -R` 保证跨平台中文长文件名显示，
并通过显式 UTF-8 输入/输出字符集，
规避本次追加写入重建目录树时把中文文件名替换成 `__`；
但对已经写坏的旧区段无效。
