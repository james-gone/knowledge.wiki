### virtualbox
```
chmod +x virtualbox.run
sudo ./virtualbox.run
```
### update  upgrade
```
sudo apt-get update
sudo apt-get upgrade
```
### git git-2.9.3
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
### chromium 
```sudo apt-get install chromium-browser```

### focxit 在图形的langue设置内添加fcitx的支持 重新登录后可以使用。
```
~~sudo apt-get install fcitx fcitx-table fcitx-ui-classic fcitx-frontend-all fcitx-config-common fcitx-config-gtk fcitx-config-gtk2 fcitx-tools fcitx-module-dbus fcitx-libs-qt libopencc1~~
```
```
~~sudo apt-get install fcitx fcitx-googlepinyin~~  谷歌拼音没有起效
```
在安装 fcitx-sunpinyin 后从配置内添加， 取消勾选 Only show current language 后搜索选择 fcitx-sunpinyin添加。


### amd gpu driver  amd还没有支持R7 M370 在linux 的驱动
```
sudo apt-get install build-essential linux-headers-$(uname -r)
```
download amdgpu-pro_16.30.3-315407.tar.xz  
from https://www2.ati.com/drivers/linux/amdgpu-pro_16.30.3-315407.tar.xz
```
tar -Jxvf amdgpu-pro_16.30.3-315407.tar.xz

```
### vim
```sudo apt-get install vim```
- Janus: Vim Distribution
```curl -L https://bit.ly/janus-bootstrap | bash```

### ssh-key
```sssh-keygen -t rsa -C "gz5@qq.com"```
查看 /home/james/.ssh/id_rsa.pub内容
添加 ssh pub key 到git.oschina.net内

### 配置git注释显示中文，不显示UTF数字
```
git config --global core.quotepath false
```
### ruby  按照gitlab官方文档安装

```
mkdir /tmp/ruby && cd /tmp/ruby
curl --remote-name --progress https://cache.ruby-lang.org/pub/ruby/2.3/ruby-2.3.1.tar.gz
echo 'c39b4001f7acb4e334cb60a0f4df72d434bef711  ruby-2.3.1.tar.gz' | shasum -c - && tar xzf ruby-2.3.1.tar.gz
cd ruby-2.3.1
./configure --disable-install-rdoc
make
sudo make install
```
- Install the Bundler Gem:
```
sudo gem install bundler --no-ri --no-rdoc
```

- update rubygem
```
sudo apt-get remove rubygems
git clone https://github.com/rubygems/rubygems.git
cd rubygems/
git clone https://github.com/bundler/bundler.git
sudo ruby setup.rb
gem -v
2.6.6
```

- Modify gem source
```
gem source -l
gem sources --remove http://rubygems.org
gem sources --add https://gems.ruby-china.org/
```
- rspec
`sudo gem install rspec`
### smplayer
- golum
`gem install gollum`
``` 
sudo apt-get install smplayer
```

### typora

http://www.typora.io/
```
# optional, but recommended
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys BA300B7755AFCFAE
# add Typora's repository
sudo add-apt-repository 'deb https://typora.io linux/'
sudo apt-get update
# install typora
sudo apt-get install typora
```

### media play

```
sudo apt install gstreamer1.0-plugins-ugly
sudo apt install gstreamer1.0-plugins-ugly*
sudo apt install gstreamer1.0-plugin-bad-video*
sudo apt install gstreamer1.0-plugins-bad-video*
```
### tree 
`sudo apt install tree`
