# Openwrt端配置

下载集成补丁的 dnsmasq安装包，请根据自己的设备类型、系统版本选择（有问题请留言）：

* Chaos Calmer 15.05: \
    [dnsmasq_2.73-1_ar71xx.ipk](https://github.com/autovpn4openwrt/autovpn-for-openwrt/blob/master/packages/dnsmasq_2.73-1_ar71xx.ipk) (适用于基于Atheros：AR7xxx/AR9xxx的路由器，理论上支持所有使用mipseb类型CPU的路由器，以tp-link、水星等品牌为主) \
    [dnsmasq_2.73-1_ramips_24kec.ipk](https://github.com/autovpn4openwrt/autovpn-for-openwrt/blob/master/packages/dnsmasq_2.73-1_ramips_24kec.ipk)（适用于基于ralink：RT3x5x/RT5350的路由器，理论上支持所有使用mipsel类型CPU的路由器，以MTK（Ramips）解决方案的品牌为主）

* Barrier Breaker 14.07: \
    [dnsmasq_all-in-one-14.07_2.71-4_ar71xx.ipk](https://github.com/autovpn4openwrt/autovpn-for-openwrt/blob/master/packages/dnsmasq_all-in-one-14.07_2.71-4_ar71xx.ipk) (适用于基于Atheros：AR7xxx/AR9xxx的路由器，理论上支持所有使用mipseb类型CPU的路由器，以tp-link、水星等品牌为主) \
    [dnsmasq_all-in-one-14.07_2.71-4_ramips_24kec.ipk](https://github.com/autovpn4openwrt/autovpn-for-openwrt/blob/master/packages/dnsmasq_all-in-one-14.07_2.71-4_ramips_24kec.ipk) （适用于基于ralink：RT3x5x/RT5350主板的路由器，理论上支持所有使用mipsel类型的路由器，以使用MTK（Ramips）解决方案的品牌为主）

* Attitude Adjustment 12.09: \
    [dnsmasq_all-in-one-12.09_2.71-4_ar71xx.ipk](https://github.com/autovpn4openwrt/autovpn-for-openwrt/blob/master/packages/dnsmasq_all-in-one-12.09_2.71-4_ar71xx.ipk) (适用于基于Atheros：AR7xxx/AR9xxx的路由器，理论上支持所有使用mipseb类型CPU的路由器，以tp-link、水星等品牌为主) \
    [dnsmasq_all-in-one-12.09_2.71-4_ramips_24kec.ipk](https://github.com/autovpn4openwrt/autovpn-for-openwrt/blob/master/packages/dnsmasq_all-in-one-12.09_2.71-4_ramips_24kec.ipk) （适用于基于ralink：RT3x5x/RT5350主板的路由器，理论上支持所有使用mipsel类型的路由器，以使用MTK（Ramips）解决方案的品牌为主）

上传到openwrt路由器/tmp/下，进行安装： 
```
rm /tmp/opkg-lists/*
opkg remove dnsmasq
opkg install /tmp/xxxxx.ipk #请替换成您使用的包名
```
生成密钥对并上传至服务器：
```
mkdir /root/.ssh
dropbearkey -t rsa -s 1024 -f /root/.ssh/id_rsa|sed -n '/Public key portion is:/{n;p}' >/root/.ssh/id_rsa.pub

#注意替换下面命令中的<PORT> <SSH_SERVER>
cat /root/.ssh/id_rsa.pub |ssh -p <PORT> root@<SSH_SERVER> "mkdir ~/.ssh;cat >>~/.ssh/authorized_keys;chmod 700 ~/.ssh;chmod 600 .ssh/*"
```
登录 LUCI（openwrt web配置界面） 进入 Network（网络）->Interface(接口) 页面，按下图步骤新建VPN接口：
![1](https://github.com/autovpn4openwrt/autovpn-for-openwrt/raw/master/images/1.png)
![2](https://github.com/autovpn4openwrt/autovpn-for-openwrt/raw/master/images/2.png)
![3](https://github.com/autovpn4openwrt/autovpn-for-openwrt/raw/master/images/3.png)
![4](https://github.com/autovpn4openwrt/autovpn-for-openwrt/raw/master/images/4.png)
![5](https://github.com/autovpn4openwrt/autovpn-for-openwrt/raw/master/images/5.png)
# 服务器端配置
ssh server 上启用源地址转换（SNAT），执行以下代码，并加入/etc/rc.local文件：
```
iptables -t nat -A POSTROUTING -s 10.0.0.0/8 -j MASQUERADE
```
启用路由功能:
```
echo "net.ipv4.ip_forward=1" >>/etc/sysctl.conf
sysctl -p
```
安装ppp包：
```
#debian、ubuntu 服务器执行下面命令安装
apt-get install ppp
#centos服务器执行下面命令安装
yum install ppp
```
如想客户端连接服务器时使用普通用户，请参看这篇文章 [《ppp over ssh（普通用户）服务器端配置》](https://github.com/autovpn4openwrt/autovpn-for-openwrt/wiki/PPPoS_nonroot)
# 新增翻墙域名
_**（此步为可选，有需要可参考下述操作）**_

如让域名 autovpn-for-openwrt.googlecode.com 翻墙:
```
echo "server=/autovpn-for-openwrt.googlecode.com/8.8.8.8" >>/etc/autovpn/vpn.conf
/etc/init.d/dnsmasq restart
```
让所有 *.googlecode.com 子域名翻墙:
```
echo "server=/googlecode.com/8.8.8.8" >>/etc/autovpn/vpn.conf
/etc/init.d/dnsmasq restart
```
排除子域名 xxxx.googlecode.com:
```
echo "server=/xxxx.googlecode.com/#" >>/etc/autovpn/vpn.conf
/etc/init.d/dnsmasq restart
```
# 添加路由

_**（此步为可选，有需要可参考下述操作）**_

在VPN接口配置页面中添加：IP/Net route to this network 配置可自己指定要翻墙的IP或网段