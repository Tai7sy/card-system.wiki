
 - 环境为腾讯云CentOS7.2

***
## 安装BT面板
`yum install -y wget && wget -O install.sh http://download.bt.cn/install/install.sh && sh install.sh`
## 安装LAMP
选择 Apache2.4 PHP7.2 MySQL5.5
## 下载网站代码
```
cd /www/wwwroot/
git clone https://github.com/Tai7sy/card-system.git
```
## 新建数据库
进入面板, 数据库, 新建<br>
名称: card<br>
密码: pMepGetDBj<br>
新建完成后, 导入数数据库, 选择card.sql<br>
## 修改目录权限
```
cd card-system
chmod -R 777 storage/
chmod -R 777 bootstrap/cache/
chmod -R 777 app/Library/Pay/Aliqr/f2fpay/log/ #如果使用了支付宝当面付
chmod -R 777 app/Library/Pay/Wechat/logs/ #如果使用了微信支付
```
## 修改配置文件
```
cp .env.example .env
```
进入面板, 文件, 网站目录, 找到 .env, 进行编辑<br>
此处请根据自身情况进行修改(演示用不到邮件)
```
APP_NAME="A Simple Card System"
APP_URL=http://card.evil5.com
APP_URL_API=http://card.evil5.com

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=card
DB_USERNAME=card
DB_PASSWORD=pMepGetDBj

#不使用邮件功能
MAIL_SEND=false
```

## BT添加网站
域名 card.evil5.com<br>
根目录 /www/wwwroot/card-system<br>
保存<br>
点击刚才添加的网站 - 设置 - 网站目录<br>
关闭"防跨站攻击" 并 修改运行目录为/public
重启php, 网站正常访问

## Nginx说明
Nginx需要手动配置重写规则(伪静态)
```
location / {
    try_files $uri $uri/ /index.php?$query_string;
}
```

## 后台
默认账号密码 admin/admin, 请及时修改