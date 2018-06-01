# 思科数据中心(DC)学习解决方案暨CCIE考试指南
### 祝贺YESLAB的同学们在DC2.0的CCIE各版本考试中连续取得一次PASS的佳绩

本解决方案包括：

• 学科简述，【概述】，【课程对象】，【入学要求】，【学习后能力具备】

• 课程体系，【大纲】，【课表】，【学习流程】，【《课程家》助力】

• 考试指南，【考试介绍】，【DC1全真环境】，【DC2全真环境】，【备考介绍】

• 优势分析，【值得参考的宝典】，【值得依赖的流程】，【值得拥有的课程】，【值得信任的老师】

![](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/DC_more_innovation.png)

* ## 学科概述

【简述】

在当今社会向数字化迈进的大潮下，网络领域涌现了大量创新，包括软件定义网络、网络功能虚拟化、模型驱动编程、覆盖网络、开放API、云管理、编排和分析等等。为了发挥这些创新在提高运营效率和支持数字应用方面的潜力，各行各业都急需掌握数据中心技术的专家型人才。

【课程对象】

本课程适合对SDN有浓厚兴趣，想知道自动化如何改变网络世界，想了解思科ACI架构以及APIC-DC数据中心级自动化解决方案的同学。同样适合不甘于寂寂无闻，一心想要出类拔萃，挑战高薪，把握未来，并有志于进入数据中心领域工作的在职工程师和在校大学生。

【入学要求】

• 有路由交换方向CCNA/CCNP的基础。

• 零基础的学员可先进行路由交换方向CCNA/CCNP的学习。

• 入学的同学需要能够熟练使用Vmware的vCenter、ESXi、Workstation等产品。

• 有相关领域工作经验的社会人士可直接跟班学习。

【学习后能力具备】

本课程设计能满足学员学习完成后考取思科DC CCIE认证的目标。

与此同时，完成思科DC大纲包含的所有知识的理论学习和实验练习后，能够理解：

1. 数据中心级网络解决方案。并掌握多种网络技术，包括传统大二层技术FabricPath，Overlay型大二层技术VXLAN，基于VXLAN的EVPN技术，实现数据中心互联的OTV技术等等。也能熟悉NEXUS交换机的高级特性。

2. 数据中心级存储网络解决方案。并掌握多种存储网络技术，包括FC/FCoE等各种常用的通信协议，VSAN/Zone等各种常用的部署方案，以及NPV/NPIV等各种常用的组网技术等等。也能熟悉NEXUS交换机的存储特性。

3. 虚拟化及自动化解决方案。并掌握多种虚拟化及自动化技术，包括虚拟交换机技术，虚拟设备上下文技术，软件定义网络技术，基于ACI架构的策略部署技术等等。也能熟悉NEXUS93/95以及APIC控制器的高级特性。

4. 数据中心级统一计算解决方案。并掌握多种统一计算设备的组件知识，包括FI，IOM，Blade，Rack Server等等。也能熟悉各种统一计算管理软件如UCS Manager，UCS Central，UCS Director等等的部署特性。

![](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/DC_current_gap.png)

* ## 课程体系

【大纲】

整个思科DC2.0的课程知识体系由三大部分构成，分别是基础部分（CCNA），高级部分（CCNP/CCIE），以及扩展部分（CCNP/CCIE）。

总共涉及9门必修课，分别是：

• 基础部分

SKSZ01：数据中心概述。核心内容：数据中心的发展趋势、规划设计、以及技术特性。

SKSZ02：网络及存储基础。核心内容：数据中心网络基础、存储基础、以及计算基础。

SKSZ03：虚拟化及自动化基础。核心内容：数据中心的虚拟化及部署、统一计算系统、自动化及编排。

• 高级部分

SKSZ04：数据中心技术架构。核心内容：Fabric的演变、单播和多播相关协议、以及OTV在DCI中的应用。

SKSZ05：VXLAN技术精讲。核心内容：VXLAN概念讲解及应用部署、VXLAN技术详解及EVPN实现、VXLAN的流程化及案例化展示。

SKSZ06：存储网络架构及服务。核心内容：存储架构（网络）、存储的统一架构、以及存储服务。

• 扩展部分

SKSZ07：虚拟化及自动化实现。核心内容：NEXUS系列产品架构、SDN技术入门、ACI技术入门。

SKSZ08：SDN/ACI技术精讲。核心内容：ACI架构分析、ACI设计与部署、ACI高级应用指南。

SKSZ09：数据中心统一计算部署。核心内容：UCS Manager部署及操作、UCS Central部署及操作、以及UCS Director部署及操作。

![](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/DC_strategy.png)

【课表】

• 课程安排如下

|课程|教材|实验|
----|----|--|
基础部分|（DC CCNA）
第一周<br>SKSZ01<br>数据中心概述|BRKCRT-1602（DC-CCNA概要）<br>BRKDCT-2218（数据中心网络设计）|Lab01-安装单机版的N9K模拟器
第二周<br>SKSZ02<br>网络及存储基础|DCICN6（数据中心网络入门）|Lab02-安装UCSPE
第三周<br>SKSZ03<br>虚拟化及自动化基础|DCICT6（数据中心技术入门）<br>BRKCCIE-3644（CCIE-DC）|Lab03-安装EVE，测试FabricPath<br>
高级部分|（DC CCNP/CCIE）
第四周<br>SKSZ04<br>数据中心技术架构|DCII6（数据中心技术架构）<br>BRKDCT-2378（vPC最佳实践）<br>BRKDCT-2134（OTV解决方案）<br>BRKIPM-1261（组播介绍）|Lab04-在EVE中搭建拓扑测试OTV
第五周<br>SKSZ05<br>VXLAN技术精讲（精华课程）|BRKDCT-2049（OTV技术原理）上周复习<br>BRKDCN-2404（VXLAN部署）<br>BRKDCN-2949（VXLAN及EVPN详解）|Lab05-在EVE拓扑中练习VXLAN部署
第六周<br>SKSZ06<br>存储网络架构及服务|LTRDCT-2223（VXLAN配置展示）<br>DCII6（数据中心技术架构）<br>BRKCCIE-3351（存储网络考点）|Lab06-在EVE拓扑中练习VXLAN-EVPN部署
扩展部分|（DC CCNP/CCIE）
第七周<br>SKSZ07<br>虚拟化及自动化实现|DCVAI6（数据中心虚拟化及自动化实现）<br>BRKARC-3470（N7K架构讲解）<br>BRKDCT-3640（N9K架构讲解）<br>BRKRST-1014（SDN入门）|Lab07-在DCLOUD上练习ACI的基本构建
第八周<br>SKSZ08<br>SDN/ACI技术精讲（精华课程）|BRKACI-1001（ACI入门）<br>BRKACI-2345（ACI部署实现）<br>BRKACI-3101（ACI深入讨论）|Lab08-在DCLOUD上完成ACI的高级实验
第九周<br>SKSZ09<br>数据中心统一计算部署|DCUCI6（数据中心统一计算部署）<br>BRKCOM-1001（UCS基础）<br>补充BRKINI-1005（UCS Architecture）<br>BRKINI-2205（UCS Central实现管理）|Lab09-在UCSPE上练习Service Profile的部署<br>Lab10-在DCLOUD上练习UCS Director的部署
IE备考衔接阶段|（DC CCIE）
第十周<br>总复习|1，LAB考试分析<br>2，备考方式介绍<br>3，备考流程介绍

![](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/DC_automation_orchestration.png)

【学习流程】

• 1，参照下图的“入学基础”；

具备入学基础的学员到YESLAB报名入学，如未达到标准，建议先进行路由交换方向CCNA/CCNP的学习。

• 2，参照下图的“入学”；

办理报名入学后，登录《课程家》学习平台，进入思科DC精英班，领取入学礼包，下载资料。

• 3，参照下图的“初级课程CCNA”；

参加课程1/2/3的学习，上课方式为现场+线上直播，课前课后都可以在《课程家》里看到相应学习视频。

• 4，参照下图的“中级课程CCNP”；

和流程3一样，参加课程4/5/6/7/8/9的学习，可在Q群实时作课堂交流。需完成分解实验，提交实验报告。

• 5，参照下图的“高级课程CCIE”；

如图所述，学员根据流程指引，step by step地执行各阶段环节，阅读资料，强化练习，充分讨论。

• 6，参照下图的“毕业-在数据中心及IT前沿技术领域成为卓越的工程师和架构师”。

通过CCIE-DC的LAB考试之后，开启新篇章，此刻，你能：

 ** 对数据中心及网络自动化领域的技术有深刻理解；

 ** 在工程师或架构师岗位上都是卓越的人才；

 ** 勇于接受来自工作中的各种挑战；

 ** 对SDN/DNA、人工智能、大数据、云计算等前沿技术领域充满强烈求知欲。

![](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/思科DC课程设计.png)

【《课程家》助力】

• 《课程家》一体化的学习平台由YESLAB独家打造，打开微信就能开始你的学习之旅。

• 导航栏中有“我的课堂”，点击即可进入已经报名付费的班级，如“思科DC精英班”。

• 课程目录下分步骤列举了该班级的学习流程，如思科DC-新生进班等，每一步骤再对应有不同的学习任务。

• “思科DC欢迎礼包”这一学习任务中，就包括有本班级学员需要领取的学习资料，打开可看到下载链接。

• 预习复习、上课随堂这些任务中，分门别类包含有超过300+的课程视频，引导学员循序渐进地去学习。

• 完成实验作业是理解和掌握知识的最佳途径，“思科DC精英班”内就有针对考试设计好的10大实验。

• 思科DC-CCIE（高级）中有专用的备考任务，里面设计了考试位置预约指导等等环节。

• 备考任务内有100+的考试指导视频，导师能够掌握学员的学习进度，全程跟踪，并给予最专业的支持。

• 在导师的指导下，学员获取考试宝典，加入版本讨论群，并进行200+小时的强化训练。

• 历史累积的考试战报信息库，能帮助学员更精准备考，更快获取证书。

• 《课程家》确保学员在获取CCIE证书之外，能够拥有远远超乎证书所能证明的能力。

• 《课程家》帮助学员更好地完成自身知识体系的搭建，从而应对来自工作中的各种挑战。

• 《课程家》里将不断提供前沿技术选修课，SDN/DNA、人工智能、大数据、云计算等领域的知识应有尽有，满足广大发烧友对技术无止境的追求。

![](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/微信截图_kcj_sksz01.png)
![](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/微信截图_kcj_sksz02.png)
![](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/微信截图_kcj_sksz03.png)
![](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/微信截图_kcj_sksz04.png)

* ## 考试指南

【考试介绍】

• 考试分为两个阶段，阶段一是诊断部分（考试一小时），阶段二是配置排错部分（考试七小时）。

• 阶段一诊断部分具体为两个大场景，每个场景围绕给定的背景信息提供5条选择题。

• 阶段二配置排错部分分为5大题，具体如下：

 1，第一大题考核基于NXOS的二层和三层部署，重点是VXLAN。

 2，第二大题是考核ACI的应用部署能力。

 3，第三大题是考核UCS计算体系的搭建过程，使用的软件包括UCSM及UCSC，除此外，还需要对存储网络部分进行配置。

 4，第四大题考核数据中心的自动化及编排技术。要求用到Python脚本和UCSD编排工具。

 5，第五大题和第二大题一样是ACI部分，侧重于考核考生对APIC-DC的策略部署的理解。

![](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/KCJ_LAB_TOPO.png)

• 总的来说，阶段二要考核考生是否具备数据中心级别的部署能力和排错能力。其中数据中心1（简称DC1）考核对传统752架构和融合架构的掌握，所以有NEXUS7K-5K-2K等设备的同时，也有UCS-B-C系列的设备、UCS-C等软件。而数据中心2（简称DC2）考核对新型SDN管理下的ACI架构的掌握，所以有NEXUS9K等设备，搭建CLOS网络，也有APIC服务器，并且有SDN控制器和VCENTER的集成，并和L4-7层等应用设备如ASAV的集成。最后，两个数据中心要互通，实验跨站点的大二层通信，同时使用UCS-D作为云计算编排软件做策略下发，完成自动化部署的工作。

【DC1全真环境】

![](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/KCJ_LAB_DC1.png)

【DC2全真环境】

![](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/KCJ_LAB_DC2.png)

【备考介绍】

思科DC精英班内建有思科DC-CCIE备考任务（原C04-思科数据中心CCIE考试跟踪任务）。该任务的目标就是帮助学员摘取皇冠上的珍珠，内有六个阶段：

• 阶段一，本阶段含笔试预约指导，建议入学即作笔试预约，笔试资料已单独创建了学习任务，请联系课程顾问或者老余获取。在开始任务之前需确认自己是否都已经完成前文所述的基础理论课程的学习并交齐实验报告。

• 阶段二，本阶段含LAB位置预约指导，考试准备期一般为3个月，按链接指导进行LAB位置预约，预约成功并已付费后，发截图给老余，申请开通看版本视频权限。

• 阶段三，本阶段含完整的版本视频，版本视频共三十集，详细讲解了整个考试环节中各考题的需求以及对应解决方案，完成视频学习并确认交齐实验报告后找老余获取考试宝典。

• 阶段四，本阶段含新手操作视频，观看视频做好练习准备，确认了解必要的操作要领（特别是VCENTER环节）后，向老余申请进入考试攻略群，并于每周六中午12点开始申请下一周机时。

• 阶段五，本阶段含针对题2和5的ACI专项从零开始配置视频，配套文字资料已通过考试宝典发放，APIC上做好了相应的快照，第一次练习APIC的同学，可以随时恢复到特定快照中开始实验。

• 阶段六，本阶段含版本更新视频，以利于及时掌握战报动态，各位同学需密切留意考试攻略群，版本更新课的上课方式会不定期在群内发布。本阶段还提供了考前CHECKLIST自查表以帮助确认准备完成。

• 附:

  1,笔试预约指导：

  http://g.eqxiu.com/s/KUBZM6Cl

  2,北京考场付费说明链接：
  
  https://www.cisco.com/c/zh_cn/training-events/career-certification/career-paths/ccie/payment.html

![](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/DC_more_advantages.png)

* ## 优势分析

【值得参考的宝典】

聚师生之力，精心打造，不断迭代：

• 历次考试信息的累积，助你了解IE考试题型、了解IE考试流程、了解IE完整的LAB考题及解法、了解IE解题思路。

• 更通过不断优化，从而涵盖考试预配、错点分析、细节处理，让你事半功倍，掌握操作方式、验证方式、排错和应变技巧。

• 配套100+的考试指导视频，让你可以反复琢磨，不受时间和空间的制约及影响。

![](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/微信截图_kcj_sksz05.png)

【值得依赖的流程】

瞄准CCIE取证，通过流程来保障目标达成：

• 通过YESLAB独家打造的学习解决方案平台-《课程家》助力，从学习到备考，全程跟踪。

• 全真机架24小时运行，为学员提供超过200+小时的强化练习。

• 两大讨论群（上课Q群和版本微群）营造了可通宵达旦钻研技术细节的场所，让知识框架在不断的智慧碰撞中快速构建完成。

【值得拥有的课程】

知识不断推陈出新，网工也要尽快拥抱自动化技术：

• 所有课程均是精心设计，含完整的教材资料，实验手册（完善中），课后可在线观看随堂视频。

• 300+的课程视频向思科全新的DC2.0考试大纲，9门必修课，做到考点全覆盖。

• 前沿技术选修课，SDN/DNA、人工智能、大数据、云计算等领域的知识应有尽有，满足广大发烧友对技术无止境的追求。

![](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/DC_aci_automation.png)

【值得信任的老师】

跟着精英老师团队，让你更快证明自我价值，完成蜕变：

• YESLAB-老余，DC1.0/2.0考试均为一次PASS，DC2.0的考试在国内考场首先取得突破。

• 同时也是思科面向数据中心级别以及面向企业应用级别SDN培训的指定讲师（深刻理解并掌握ACI架构及DNA架构）。

• 融会贯通各个厂家的DC解决方案，更是国内首批华为DC-HCIE的拥有者（承担大量思科华为官方专业教材的编著和审校工作）。

![](https://github.com/yeslabss/ss/blob/master/Cisco-DC/images/laoyu.jpg)

【联系我们】

联系电话：400-004-8626

官网网址：[www.yeslab.net](www.yeslab.net)







