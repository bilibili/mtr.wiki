## MAC 安装使用
### 编译环境准备

    brew install automake

### 下载源码

    git clone https://github.com/Bilibili/mtr

### 编译安装

    cd mtr
    ./bootstrap.sh && ./configure --without-gtk --disable-ipv6 --with-biliip && make -j4 && chmod +s mtr && sudo bash -c 'cp mtr /usr/local/bin && mkdir -p /usr/share/BiliIP && wget http://wsdownload.hdslb.net/BiliIP.dat.gz -O - | gzip -dc > /usr/share/BiliIP/BiliIP.dat'

### Show一把
#### 原生

    sudo mtr www.bilibili.com

#### 扩展

    sudo mtr -R www.bilibili.com

#### 截图

![MAC运行截图](http://photo.weibo.com/1690007225/wbphotos/large/mid/3875095627433380/pid/64bb76b9gw1ev01oyul45j20pd0b441o)