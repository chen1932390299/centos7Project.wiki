# ## ### Welcome to the centos7 wiki!
1.how to establish linux server
iso mirror :阿里下载64bit镜像：http://mirrors.aliyun.com/centos/7.6.1810/isos/
Workstation 15.1.0 Pro-windows 云盘下载地址：
链接：https://pan.baidu.com/s/1TDNyjSG_xQLrH-ocVHhjcw 
提取码：o0t9 
搭建教程：
安装：
1、双击“VMware-workstation-full-14.0.0-6661328.exe”启动VMware Workstation-15Pro安装程序；
在弹出的“欢迎”窗口中，点击“下一步”按钮进入下一步；
2.
在弹出的“最终用户协议”窗口中，勾选“我接受许可协议中的条款”复选框，然后点击“下一步”按钮进入下一步；
在这里插入图片描述

在弹出的“自定义安装”窗口中，可以点击“更改”按钮选择VMware Workstation的安装目录（本教程中采用默认目录）。选定安装位置后，勾选“增强型键盘驱动程序”，然后点击“下一步”按钮进入下一步；
在这里插入图片描述

在弹出的“用户体验设置”窗口中，去掉“启动时检查产品更新”和“帮助完善VMware Workstation Pro（H）”复选框前的勾，然后点击“下一步”按钮进入下一步；
在这里插入图片描述

在弹出的“快捷方式”窗口中，直接点击“下一步”按钮进入下一步；
在这里插入图片描述

在弹出的“已准备好安装VMware Workstation Pro”窗口中，点击“安装”按钮开始安装；
在这里插入图片描述

等待VMware安装完毕后，在弹出的“安装向导已完成”窗口中，点击“完成”按钮完成安装；
在这里插入图片描述
在这里插入图片描述

在弹出的“系统重启提示”窗口中，点击“是”按钮重启系统（这里也可以点击“否”按钮，等激活VMware Workstation 14 Pro后再重启。）；
在这里插入图片描述

双击桌面上的“VMware Workstation Pro”图标，在弹出的“VMware Workstation 14激活”窗口中，输入许可证“YC592-8VF55-M81AZ-FWW5T-WVRV0”（解压VMware-workstation-full-14.0.0目录下的Crack.zip,打开解压后的_keys.txt,可以见到所有可用的许可证），然后点击“继续”按钮请求激活；
在这里插入图片描述

在弹出的“激活成功”窗口中，点击“完成”按钮完成软件激活;
在这里插入图片描述

软件成功激活之后，可以见到VMware Workstation 14 Pro的主界面。在该界面中，可以点击帮助菜单中的“关于”菜单，查看软件的激活信息；
在这里插入图片描述

3、CentOS安装

打开VMware Workstation 14
在这里插入图片描述

点击创建新的虚拟机
在这里插入图片描述

选择自定义（高级）（C）选项，点击“下一步（N）>”
在这里插入图片描述

选择好centos7的镜像文件后，点击“下一步（N）>”
在这里插入图片描述

虚拟机名称（V）：HadoopMaster，点击浏览，选择安装位置
在这里插入图片描述

处理器配置，可以更改几核cpu(注：这个占用的是你计算机实际的cpu，注意搭配，推荐1)
在这里插入图片描述

内存配置，推荐1G（注，占用计算机的实际内存）
在这里插入图片描述

网络配置，选择NAT(一般为默认推荐选项)
在这里插入图片描述

接下来的三步直接点击下一步即可，都是一些推荐配置，直接下一步

磁盘容量配置，默认20G,可以根据自己需求和实际硬盘盘符情况进行更改 点击“下一步（N）>”如下所示：
在这里插入图片描述
点击下一步（N）
在这里插入图片描述

这是刚刚配置的硬件信息，可以自定义硬件进行重新定义,点击下一步，如下所示
在这里插入图片描述

点击完成后，如下所示
在这里插入图片描述

接着点击第一个CD/DVD(IDE)，所下所示
在这里插入图片描述

点击确定后，回到如下界面
在这里插入图片描述

11.接着点击开启虚拟机，便开始安装了，如下所示
在这里插入图片描述

然后用鼠标点击到该系统里，会发现鼠标箭头不见了，那就说明鼠标已经移动到里面的centos7系统里了，然后点击键盘的上下键，进行选择第一个install CentOS Linux 7，选择后点击回车键，就开始安装了，鼠标想回到windows界面的话按 ctrl + alt 键就可以了。如下所示
在这里插入图片描述

可以选择centos7系统语言，在此，taozi选择安装的是Engilist,(英语)，因为觉得这样可以高大上一点！！！选择continue
在这里插入图片描述

点击选择安装的硬盘
在这里插入图片描述

如下所示，点击选择刚才创建的30g的虚拟硬盘存储
在这里插入图片描述

选择30g的虚拟硬盘
在这里插入图片描述

点击Done后，如下所示
在这里插入图片描述

点击DATE & TIME进行配置时间，选择Asia/Shanghai
在这里插入图片描述

返回如下，可以发现已经更改了时区
在这里插入图片描述

现在进行选择LANGUAGE SUPPORT,更改语言设置成简体中文，如下所示
在这里插入图片描述

返回发现已经更改成了简体中文

在这里插入图片描述

默认是安装Minimal版，是命令行形式的，不是安装的桌面版的，现在点击SOFTWARE SELECTION，会出现下面的选项，选择GUI服务的即可
在这里插入图片描述
链接网络设置
在这里插入图片描述

点开后，将右上角的开关点开，会自动链接网络
在这里插入图片描述

选择完桌面版，如下所示
在这里插入图片描述

点击Begin Installation
在这里插入图片描述

设置root密码（随意设置，但要记住）
在这里插入图片描述

设置完root密码后，如下所示
在这里插入图片描述

点击USERCREATION创建lyu用户，密码也是lyu（随意，但要记住）
在这里插入图片描述

28.创建完lyu用户后如下所示，等待安装完成
在这里插入图片描述

点击Reboot重启，完成安装
在这里插入图片描述

重启后发现还要进行一些设置
在这里插入图片描述

勾选同意
在这里插入图片描述

返回后发现已经accept license了
在这里插入图片描述

接着点击FINISHCONFIGURATION
在这里插入图片描述

登陆系统，至此，CentOS7系统安装完毕。
在这里插入图片描述

Windows中安装xshell和xftp传输软件
1、下载xshell和xftp，一路点击“NEXT”安装完成，在windows桌面上会看到如下图的快捷方式。

在这里插入图片描述

在这里插入图片描述

怎么查虚拟机IP地址
在这里插入图片描述

进入下图
在这里插入图片描述
在这里插入图片描述











<span>每日学习</span></h4>		<ul>
											<li>
					<a href="https://www.linuxcool.com/fdformat">fdformat命令 &#8211; 对指定的软碟机装置进行低阶格式化</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/sfdisk">sfdisk命令 &#8211; 硬盘分区工具</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/losetup">losetup命令 &#8211; 设置循环设备</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/mdel">mdel命令 &#8211; 删除 MSDOS 格式的档案</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/rgrep">rgrep命令 &#8211; 查找文件里符合条件的字符串</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/mdir">mdir命令 &#8211; 显示MS-DOS目录</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/patch">patch命令 &#8211; 修补文件</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/split">split命令 &#8211; 文件分割</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/ncftp">ncftp命令 &#8211; 传输文件</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/mcopy">mcopy命令 &#8211; 复制 MSDOS 格式文件到Linux中</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/cfdisk">cfdisk命令 &#8211; 用于磁盘分区</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/mkdosfs">mkdosfs命令 &#8211; 建立DOS文件系统</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/lndir">lndir命令 &#8211; 连接目录内容</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/talk">talk命令 &#8211; 用于与其他使用者对谈</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/e2fsck">e2fsck命令 &#8211; 检查使用 Linux ext2档案系统的partition是否正常工作</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/mkfs">mkfs命令 &#8211; 在特定分区上建立文件系统</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/compress">compress命令 &#8211; unix档案压缩命令</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/samba">samba命令 &#8211; 控制Samba服务器</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/mesg">mesg命令 &#8211; 设置终端机的写入权限</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/uulog">uulog命令 &#8211; 显示UUCP记录文件</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/telnet">telnet命令 &#8211; 远端登入</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/uux">uux命令 &#8211; 在远端的UUCP主机上执行命令</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/getty">getty命令 &#8211; 用于设置终端机模式</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/quotaoff">quotaoff命令 &#8211; 关闭磁盘空间限制</a>
									</li>
											<li>
					<a href="https://www.linuxcool.com/arpwatch">arpwatch命令 &#8211; 监听网络上ARP的记录</a>
									</li>
					</ul>
		</div>    <!-- #sidebar -->
  </aside>
  
</div>
<!-- /.ht-container -->
</div>
<!-- #primary -->

<!-- #footer-widgets -->
<!-- /#footer-widgets -->

<!-- #site-footer -->
<footer id="site-footer" class="clearfix" role="contentinfo">
  <div class="ht-container">

    

  <small id="copyright">
          <p style="text-align: center;">京ICP备16058923号</p>
<p style="text-align: center;">推荐用书：《<a href="https://www.linuxprobe.com/" target="_blank" rel="noreferrer noopener" aria-label="Linux就该这么学（在新窗口打开）">Linux就该这么学</a>》</p>
<p style="text-align: center;">真正好用的Linux命令在线查询手册</p>      </small>
 
</div>
