由于国内登录不上 Google Assisant ，所以使用在国内能连接的 Alexa 和 百度 DuerOs 作为语音引擎，开发出能让大多数人使用的语音互动系统。注意：以下我们使用百度语音识别。

# 1. 安装python和虚拟环境

这样是是为了隔离SDK与系统Python包关系。

pi@raspberrypi:~ $ cd /home/pi

pi@raspberrypi:~ $ git clone https://github.com/respeaker/4mics_hat.git

pi@raspberrypi:~ $ cd /home/pi/4mics_hat

pi@raspberrypi:~/4mics_hat $ sudo apt install python-virtualenv          # 安装 python2 虚拟环境工具

pi@raspberrypi:~/4mics_hat $ virtualenv --system-site-packages \~/env     # 建立虚拟环境，命名位env,放在\~目录下

pi@raspberrypi:~/4mics_hat $ source \~/env/bin/activate                   # 激活虚拟环境

(env) pi@raspberrypi:~/4mics_hat $ pip install spidev gpiozero           # 安装需要的工具包


# 2. 配置和DOA测试

## step 1. 配置 Voice engine

pi@raspberrypi:~ $ source ~/env/bin/activate                    # 激活Python虚拟环境, 如果已经激活，调到下一步。

(env) pi@raspberrypi:~ $ cd ~/4mics_hat

(env) pi@raspberrypi:~/4mics_hat $ sudo apt install libatlas-base-dev     # 安装 snowboy dependencies

(env) pi@raspberrypi:~/4mics_hat $ sudo apt install python-pyaudio        #安装pyaudio音频处理包

(env) pi@raspberrypi:~/4mics_hat $ pip install ./snowboy*.whl             # 安装 snowboy for KWS

(env) pi@raspberrypi:~/4mics_hat $ pip install ./webrtc*.whl              # 安装 webrtc for DoA

(env) pi@raspberrypi:~ $ cd ~/

(env) pi@raspberrypi:~ $ git clone https://github.com/voice-engine/voice-engine.git #write by seeed

(env) pi@raspberrypi:~ $ cd voice-engine/

(env) pi@raspberrypi: ~/voice-engine  $ python setup.py install

(env) pi@raspberrypi:~ /voice-engine $ cd examples

(env) pi@raspberrypi: ~/voice-engine/examples $ nano kws_doa.py

## step 2. 修改kws_doa.py的第14-21行，以适应 2-Mics：

![](http://ota.51chuanbo.vip/2mic-kws_doa.png)

然后保存退出。

## step 3. 运行

在虚拟环境下运行 python kws_doa.py。请用 snowboy 来唤醒，我们就可以看到方位的信息。

 ![](http://ota.51chuanbo.vip/2mic-kws_doa_test.png)

退出：Ctrl+Z

# 3. 百度中文语音互动或者alexa英文语音互动

## step 1. 配置和安装相关依赖

pi@raspberrypi:~ $ source ~/env/bin/activate                  # 激活虚拟环境，已经激活的请忽略

(env) pi@raspberrypi:~ $ cd ~/

(env) pi@raspberrypi:~ $ git clone https://github.com/respeaker/avs

(env) pi@raspberrypi:~ $ cd avs                                 # install Requirements

(env) pi@raspberrypi:~ $ python setup.py install                              

(env) pi@raspberrypi:~ $ sudo apt-get install libgstreamer1.0*

(env) pi@raspberrypi:~ $ sudo apt-get install gstreamer1.0-omx-generic*

(env) pi@raspberrypi:~/avs $ sudo apt install gstreamer1.0-plugins*

(env) pi@raspberrypi:~/avs $ sudo apt install python-gi gir1.2-gstreamer-1.0

(env) pi@raspberrypi:~/avs $ pip install tornado

 在虚拟环境下，默认python版本为2.7，如果pip install tornado报'tornado requires Python '>= 3.5' but the running Python is 2.7.13',  安装tornado后，运行dueros-auth如果报错，请先卸载tornado，再安装

(env) pi@raspberrypi:~/avs $ pip uninstall tornado

(env) pi@raspberrypi:~/avs $ pip install tornado


## step 2. 取得授权

在终端运行 运行 dueros-auth 获取百度的授权(alexa方法：alexa-auth ，然后登陆获取alexa的授权)。 授权的文件保存在/home/pi/.avs.json。

运行 dueros-auth后会弹出一个浏览器窗口，此时要把浏览器窗口先关闭掉，注意不要关闭命令终端框，然后重新打开一个浏览器窗口，然后在地址栏上输入127.0.0.1:3000 此时会弹出一个可以登录账号的窗口，选择百度或者（亚马逊），输入对应账号密码即可。注意这里需要注册百度账号：https://login.bce.baidu.com/  在此注册并添加语音识别接口。blob.png

完成后会有两个接口如下：

blob.png



URW(MI2MEMG53$]P4B]1]18.pngNote

如果我们在 alexa-auth 和 dueros-auth之间切换, 请先删除 /home/pi/.avs.json 。 这个是隐藏文件，请用 ls -la 显示文件。

## step 2. 配置

(env) pi@raspberrypi:~ $ cd /home/pi

(env) pi@raspberrypi:~ $ git clone https://github.com/respeaker/respeaker_v2_eval.git

(env) pi@raspberrypi:~ $ cd respeaker_v2_eval/alexa

(env) pi@raspberrypi:~/respeaker_v2_eval/alexa $ cp ~/4mics_hat/pixels.py ./pixels.py

(env) pi@raspberrypi:~/respeaker_v2_eval/alexa $ nano ns_kws_doa_alexa.py

按照下面的信息更新第15-50行的设置:

G{8]NUC)Q7_QAIE53C(DU$1.png

 另外，注意红色部分是自定义唤醒语音，可以自己到snowboy官网上录制自己的声音，下载文件后放到工程目录下即可。原本是snowboy，现在被我改成hey yahboom。如果还没自定义语音的，此处可不改。

录制网站：https://snowboy.kitt.ai/?tdsourcetag=s_pcqq_aiomsg （这里试过只有火狐和360浏览器可以登录进去添加语音模板，其他浏览器不行可以更换以上两个浏览器）

# step 3. 让我们High起来!

现在请在虚拟环境下运行 python ns_kws_doa_alexa.py ,

(env) pi@raspberrypi:~/respeaker_v2_eval/alexa $  python ns_kws_doa_alexa.py

我们会在终端看到很多 debug 的消息. 当我们看到 status code: 204 的时候, 请说 '小度小度'来唤醒 respeaker。接下来 PSound AI Card 上的 led 灯亮起来, 我们可以跟他对话, 比如问，"谁是最帅的?" 或者 "播放刘德华的男人哭吧哭吧不是罪"。小伙伴，尽情的 High 起来吧。

1[5U]M5%W@KAS({SQN{MI8K.png

如果是用百度的语音，是支持中文的，亚马逊的则不支持中文。

退出：Ctrl+z