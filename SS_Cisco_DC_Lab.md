# Lab01 经验汇总

## 经验一 本实验对设备的性能要求
* 8G的本子真心不建议跑，还是建议用台式机跑，推荐16G及以上内存。
（作者：柳翔）
* N9k需要调用CPU的一些新特性，我的老IBM X3650就无法运行N9k，至少在EVE中是这样。
（作者：刘斌）

## 经验二 使用ESXi来做实验的注意点
* ESXi下运行N9K OVA注意防火墙放行串口使用网络策略，否则crt无法telnet。
（作者：刘斌）
* 由于笔记本性能不足装在了ESXi上，串行接口设置略有不同，具体可见[官方文档](http://www.cisco.com/c/en/us/support/docs/switches/nexus-9000-series-switches/210870-Configure-Serial-Port-Access-to-NX-OSv-9.html)。
（作者：葛晨龙）
* ESXi上对虚拟机进行配置，添加串行端口，选择“连接/使用网络/端口URI: telnet://x.x.x.x:2000",TELNET的时候连接到这个x.x.x.x的port 2000就OK，但是别忘了，ESXi上针对host的“配置”页面中，选中“安全配置文件”，要把“通过网络连接的虚拟机串行端口”这一项放行。
（作者：杜文阔）

## 经验三 使用WORKSTATION来做实验的注意点
* Nexus 9000v的虚机导入Workstation虚机平台后，不要点击：“升级此虚拟机” 选项。否则，会导致出现无法引导现象并进入loader状态。
（作者：邓浩）

## 经验四 如何登录到配置界面
* 正常情况下，OVA打开后是不能直接用命令行交互的，需要TELNET登录来运行。
（作者：黄海林）
* Workstation界面停留在image hash状态，这是正常情况。CLI界面只能通过TELNET(CRT)软件进入。
（作者：沈晖）
* 我发现我SECURECRT及PUTTY都是可以登录，piped设置的端口的。
（作者：卢勇）
* Putty在连接piped.exe的情况下，会把单次的回车按键转换成2次回车按键。所以在首次进入nxos CLI时通不过管理员密码设置，从而进入失败。
（作者：沈晖）
* Putty需要更改配置，取消telnet下“Return key sends Telnet New Line instead of ^M”。否则每次按回车键输入2次回车。
（作者：顾小艺）
* 命令行界面若出现字符输入重复显示的解决办法如下：打开SecureCRT软件，选项—全局选项—常规—默认的会话设置—编辑默认的设置—连接—右侧的协议选择为Telnet。在左侧，选择telnet，在右侧的高级框里“强制每次一个字符模式”勾上，确定。重启CRT。
（作者：多杰）
* Nexus 9000v虚机启动初期，SecureCRT上不会看到任何显示，直到虚拟机在虚机平台中的内存初始化完成后才会有启动滚动信息显示。
（作者：邓浩）
* Piped定义的端口号可:cdm -> nettat –ano|findstr 5001  5001自定义，若无显示则该端口无占用。
（作者：柳翔）

## 经验五 出现DHCP OFFER MISSING 0.0.0.0的解决办法
* 敲击回车键之后，停止POAP即可，不要进入强制安全密码，因为不知道8位密码。之后便可进入N9K全局配置命令界面。
（作者：陈志恒）

## 经验六 如何避免进入loader状态
* N9K的默认重启往往bin文件加载失败，会进入Loader>的界面，需要dir找到bin文件所在位置，并用boot bootflash:nxos.7.0.3.I5.2.bin手动 加载。
（作者：沈晖）
* 必须手工敲boot nxos命令，否则每次开机都需要手工boot一次。
（作者：康增洪）

## 经验七 关于NXOS配置的一些特性
* NX-OS系统和IOS系统有些不同之处，如要使用某功能，需要先开启feature （interface-vlan），方便之处是show run可以在任意位置。
（作者：杜文阔）
* 感受了一下N9K模拟器的模块化管理，例如ospf：先开feature再配置。
（作者：李先）

## 经验八 其他安装方式
* 由于EVE为Bare-Metal方式安装，启动速度快，期望减少ESXi或Workstation的资源占用。安装后加装EVE客户端或者直接telnet EVE的IP地址+端口即可打开设备Console，端口32769即是EVE里第一台设备，32770即第二台设备，以此类推。
（作者：王锐）

# Lab02 经验汇总

## 2.2.2版本下的登录前后界面（供稿：杜文阔）

* 登录入口
![登录入口](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/Lab02-1.png)

* 登录后
 ![登录后](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/Lab02-2.png)

## 3.1.2版本下的登录前后界面（供稿：杜文阔）

* 登录入口
![登录入口](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/Lab02-3.png)

* 登录后
 ![登录后](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/Lab02-4.png)

## UCSPE可以作Start-up Inventory的测试，用于模拟硬件选型（供稿：黄海林）

* 硬件选型
![硬件选型](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/Lab02-5.png)

## UCSPE启动后的CLUSTER完整性测试，用命令行界面来检查（供稿：黄海林）

* 集群检查
![集群检查](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/Lab02-6.png)

## 3.1.2版本中，使用了FI-6332-16UP，需要分块进行端口属性处理，而且是FC在左，ETH在右，和此前2.2版本相反（供稿：周超）

* 分块处理（补充by老余：详见“BRKINI-2025/UCS网络深化”这个文档的第16页）
![分块处理](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/Lab02-7.png)

## 本实验其他心得（作者：柳翔）
* 1）两个版本均需Java，只是UCS Manager 3.1.2版本可不用Java登陆
* 2）虚拟机常用快照功能，方便状态初始化和还原
* 3）内网环境（IP网段）有变化，管理IP也会变，需要同步添加Java白名单
* 4）两个版本UCS操作差异较大，建议练熟一个版本后再练习另一个版本

## UCS