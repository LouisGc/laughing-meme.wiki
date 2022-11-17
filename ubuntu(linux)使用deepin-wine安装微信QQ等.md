来源：https://blog.csdn.net/wanttifa/article/details/126599775  
### 一、安装方法
#### 1.添加仓库
首次使用时，你需要运行如下一条命令将移植仓库添加到系统中。  
`wget -O- https://deepin-wine.i-m.dev/setup.sh | sh`
  
#### 2.应用安装
自此以后，你可以像对待普通的软件包一样，使用apt-get系列命令进行各种应用安装、更新和卸载清理了。  
比如安装微信只需要运行下面的命令，  
` sudo apt-get install com.qq.weixin.deepin`  
将com.qq.weixin.deepin替换为下列包名，可以继续安装其他应用：  
应用	包名
微信	com.qq.weixin.deepin
QQ	com.qq.im.deepin
TIM	com.qq.office.deepin
钉钉	com.dingtalk.deepin
阿里旺旺	com.taobao.wangwang.deepin
QQ音乐	com.qq.music.deepin
QQ视频	com.qq.video.deepin
爱奇艺	com.iqiyi.deepin
### 二、常见问题
#### 1.没有应用图标  
登出-登入用户即可，可注销或重启。  
#### 2.字体相关问题
新版本的deepin-wine似乎已经能比较好地解决字体问题了，一般装上去就能用了。
字体问题集中讨论区讨论的是以前的版本，谨慎参考。
#### 3.QQ/微信托盘小图标显示异常
这和桌面环境有关，Linux发行版桌众多，面布局千奇百怪，并不是每一个都具有与【Windows系统托盘】对应的控件。
如果是Linux Mint的Cinnamon桌面环境，那基本能直接正常使用。（不过多显示屏情况下有些问题，需要把左侧显示屏的设置为主屏幕）
如果是Ubuntu的Gnome桌面环境，任务栏就很别扭，成了个悬浮对话框，可以安装Gnome Shell插件TopIcons Plus解决问题。
至于插件安装的方法，出门左转搜索引擎。比较快的一种方法是sudo apt-get install gnome-shell-extension-top-icons-plus gnome-tweaks，注销重新登录后在tweak工具中启用对应插件。
KDE之类，我没试过，请自行探索。
#### 4.没办法进行QQ远程/视频通话
小学二年级就应该教过，视频相关的功能对硬件和系统底层依赖很大，Wine又不是Windows，怎么可能尽善尽美，如果能100%完美模拟，微软怎么还没倒闭？

#### 5.安装依赖问题
依赖: xxxx 但是它将不会被安装
Depends: xxxx but it is not going to be installed
字面意思，这说明系统试图安装xxxx但是无法装上去，这一般是你已有的软件源配置问题、或者安装过了一些有冲突的东西。
那么，你应该试着安装xxxx，执行apt-get install -s xxxx（不需sudo，只是模拟，放心测试），它一般又会接着告诉你依赖: yyyy 但是它将不会被安装，说明更底层的错误出在了yyyy，不断尝试，找到罪魁祸首，然后去百度/google，不行的话提issue。

#### 6.卸载清理
卸载与清理按照层次从浅到深可以分为如下四个层级。
如果只是想清除APP账户配置啥的那么请按照1清理；如果你发现程序奔溃之类的，请按照1-2清理；如果需要卸载APP，按照1-2-3清理；如果你想把一切回到最初的起点，执行1-2-3-4清理。

#### 7.清理应用运行时目录
例如QQ/TIM会把帐号配置、聊天文件等保存~/Documents/Tencent Files目录下，而微信是~/Documents/WeChat Files，删除这些文件夹以移除帐号配置等数据。

#### 8.清理wine容器
deepin-wine应用第一次启动后会在~/.deepinwine/目录下生成一个文件夹（名字各不相同）用于存储wine容器（可以理解我一个“Windows虚拟机”），如果使用出了问题，可以试试删除这个目录下对应的子文件夹。

#### 9.卸载软件包
执行'sudo apt-get purge --autoremove <包名>' 命令把你安装过的包给移除。

#### 10.移除软件仓库
`sudo rm /etc/apt/preferences.d/deepin-wine.i-m.dev.pref \`
        `/etc/apt/sources.list.d/deepin-wine.i-m.dev.list \`
        `/etc/profile.d/deepin-wine.i-m.dev.sh`
`sudo apt-get update`