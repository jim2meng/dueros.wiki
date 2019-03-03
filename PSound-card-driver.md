# PSound card 2-Mics Pi HAT
#  1. 系统配置与驱动安装
## step 1. 把PSound Card 2-Mics Pi HAT插入到Raspberry Pi

把 PSound Card 2-Mics Pi HAT 插入到 Raspberry Pi, 确保插入Raspberry Pi的时候针脚对齐。

Note

不要在上电的时候，热插拔PSound Card 2-Mics Pi HAT.

## step 2. 烧录系统，登陆，换源

因为当前的Pi内核目前不支持wm8960编解码器，所以我们需要手动构建。

1. 确保您正在您的Pi上运行最新的Raspbian操作系统（debian 9）。 （更新于2018.06.27），您可以用etcher进行系统烧录

2. 您可以用 VNC或者PUTTY连接树莓派，但之前请配置好wifi

3. 在安装驱动之前，请根据以下流程切换源到清华。

pi@raspberrypi ~ $ sudo nano /etc/apt/sources.list

用#注释掉原文件内容，用以下内容取代：

deb http://mirrors.tuna.tsinghua.edu.cn/raspbian/raspbian/ stretch main non-free contrib

deb-src http://mirrors.tuna.tsinghua.edu.cn/raspbian/raspbian/ stretch main non-free contrib

## step 3. 驱动下载并安装 运行下面命令

sudo apt-get upgrade

git clone https://github.com/respeaker/seeed-voicecard.git

cd seeed-voicecard #下载声卡驱动

sudo ./install.sh #安装声卡驱动

reboot  #重启

## step 4. 检查声卡名称是否与源代码seeed-voicecard相匹配.

pi@raspberrypi:~/seeed-voicecard $ aplay -l

**** List of PLAYBACK Hardware Devices ****

card 0: ALSA [bcm2835 ALSA], device 0: bcm2835 ALSA [bcm2835 ALSA]

  Subdevices: 8/8

  Subdevice #0: subdevice #0

  Subdevice #1: subdevice #1

  Subdevice #2: subdevice #2

  Subdevice #3: subdevice #3

  Subdevice #4: subdevice #4

  Subdevice #5: subdevice #5

  Subdevice #6: subdevice #6

  Subdevice #7: subdevice #7

card 0: ALSA [bcm2835 ALSA], device 1: bcm2835 ALSA [bcm2835 IEC958/HDMI]

  Subdevices: 1/1

  Subdevice #0: subdevice #0

card 1: seeed2micvoicec [seeed-2mic-voicecard], device 0: bcm2835-i2s-wm8960-hifi wm8960-hifi-0 []

  Subdevices: 1/1

  Subdevice #0: subdevice #0

 

pi@raspberrypi:~/seeed-voicecard $ arecord -l

**** List of CAPTURE Hardware Devices ****

card 1: seeed2micvoicec [seeed-2mic-voicecard], device 0: bcm2835-i2s-wm8960-hifi wm8960-hifi-0 []

  Subdevices: 1/1

  Subdevice #0: subdevice #0

pi@raspberrypi:~/seeed-voicecard $

# 2. 录音播放测试

step 1. 录播测试 可以用arecord录制，然后用aplay播放：(不要忘记插耳机或者喇叭):

pi@raspberrypi:~ $ arecord -f S16_LE -r 16000 record.wav        #开始录音,停止录音按CTRL+C

pi@raspberrypi:~ $ aplay record.wav                             #播放录制的声音 

也可以通过audacity软件测试。打开Audacity后，选择 seeed-2mic-voicecard和2通道 作为输入，seeed-2mic-voicecard 作为输出来测试：

$ sudo apt update

$ sudo apt install audacity

$ audacity                      // 运行 audacity

# 3. 安装python和虚拟环境

这样是是为了隔离SDK与系统Python包关系。

pi@raspberrypi:~ $ cd /home/pi

pi@raspberrypi:~ $ git clone https://github.com/respeaker/4mics_hat.git

pi@raspberrypi:~ $ cd /home/pi/4mics_hat

pi@raspberrypi:~/mics_hat $ sudo apt install python-virtualenv          # 安装 python2 虚拟环境工具

pi@raspberrypi:~/mics_hat $ virtualenv --system-site-packages ~/env     # 建立虚拟环境，命名位env,放在~目录下

pi@raspberrypi:~/mics_hat $ source ~/env/bin/activate                   # 激活虚拟环境

(env) pi@raspberrypi:~/mics_hat $ pip install spidev gpiozero           # 安装需要的工具包
