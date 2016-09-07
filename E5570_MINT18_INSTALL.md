1. virtualbox
```
chmod +x virtualbox.run
sudo ./virtualbox.run
```
2. update  upgrade
```
sudo apt-get update
sudo apt-get upgrade
```
3. git git-2.9.3
```
# Remove packaged Git
sudo apt-get remove git-core

# Install dependencies
sudo apt-get install -y libcurl4-openssl-dev libexpat1-dev gettext libz-dev libssl-dev build-essential

# Download and compile from source
cd /tmp
curl --remote-name --progress https://www.kernel.org/pub/software/scm/git/git-2.9.3.tar.gz
echo 'a252b6636b12d5ba57732c8469701544c26c2b1689933bd1b425e603cbb247c0  git-2.9.3.tar.gz' | shasum -a256 -c - && tar -xzf git-2.9.3.tar.gz
cd git-2.9.3/
./configure
make prefix=/usr/local all

# Install into /usr/local/bin
sudo make prefix=/usr/local install
```
4. chromium 
```sudo apt-get install chromium-browser```

5. focxit 在图形的langue设置内添加fcitx的支持 重新登录后可以使用。
```
sudo apt-get install fcitx fcitx-table fcitx-ui-classic fcitx-frontend-all fcitx-config-common fcitx-config-gtk fcitx-config-gtk2 fcitx-tools fcitx-module-dbus fcitx-libs-qt libopencc1
```
```
sudo apt-get install fcitx fcitx-googlepinyin  谷歌拼音没有起效
```

6. amd gpu driver  amd还没有支持R7 M370 在linux 的驱动
```
sudo apt-get install build-essential linux-headers-$(uname -r)
```
download amdgpu-pro_16.30.3-315407.tar.xz  
from https://www2.ati.com/drivers/linux/amdgpu-pro_16.30.3-315407.tar.xz
```
tar -Jxvf amdgpu-pro_16.30.3-315407.tar.xz

```
7. vim
```sudo apt-get install vim```

8. ssh-key
```sssh-keygen -t rsa -C "gz5@qq.com"```
查看 /home/james/.ssh/id_rsa.pub内容
添加 ssh pub key 到git.oschina.net内

9. 配置git注释不显示中文

```git config --global core.quotepath false
```
