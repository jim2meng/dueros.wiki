# PSound card 2-Mics Pi HAT
#  1. 系统配置与驱动安装
## step 1. 把PSound Card 2-Mics Pi HAT插入到Raspberry Pi

把 PSound Card 2-Mics Pi HAT 插入到 Raspberry Pi, 确保插入Raspberry Pi的时候针脚对齐。

Note

驱动只支持 Raspbian系统，如果不是Raspbin系统安装可能导致树莓派无法启动。

不要在上电的时候，热插拔PSound Card 2-Mics Pi HAT.

## step 2. 烧录系统，登陆

1. 确保您正在您的Pi上运行最新的Raspbian操作系统（debian 9）。

2. 您可以用 VNC或者PUTTY连接树莓派，但之前请配置好wifi

## step 3. 驱动下载并安装 运行下面命令

请不要修改树莓派原始的软件源，比如我们国内一些玩家，可能会把源替换成国内的服务器，比如清华的，这样会导致，虽然驱动显示安装成功，

但是，重启后找不到设备的情况.因此如果要用到这个驱动，不能用国内的源，就算安装成功，如果换成国内的，执行sudo apt-get upgrade也会

导致找不到设备。

sudo apt-get update  //一定要执行

sudo apt-get upgrade //一定要执行

git clone https://github.com/respeaker/seeed-voicecard.git

cd seeed-voicecard #下载声卡驱动

sudo ./install.sh #安装声卡驱动，由于用的是原始源服务器在国外，更新可能会非常慢，请耐心等待，可能需要很长时间。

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

# 3. 安装python和虚拟环境和按键以及RGB灯的python库

安装虚拟环境这样是是为了隔离SDK与系统Python包关系，如果要使用RGB灯，可以先通过sudo raspi-config 使能SPI.

pi@raspberrypi:~ $ sudo apt install python-virtualenv           #安装 python2 虚拟环境工具

pi@raspberrypi:~ $ virtualenv --system-site-packages  \~/env    #建立虚拟环境，命名env,放在~ 目录下

pi@raspberrypi:~ $ source ~/env/bin/activate                    #激活虚拟环境

(env) pi@raspberrypi: $ pip install spidev gpiozero             #安装需要的工具包,控制灯和按键
