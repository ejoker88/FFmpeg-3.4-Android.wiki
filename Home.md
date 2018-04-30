# **FFmpeg 3.4 for Android**

I wanted to compile FFmpeg 3.4 Version for Android using latest Android NDK. After many unsuccessful attempts and after digging deep into Internet, finally I was able to achieve it. Basic aim of this repository is that nobody has to ever go through the same frustrating efforts and one should be able to save their development time. I have used Android NDK r16b Stable (x86_64) on Ubuntu 16.04 (64-bit). For 32-bit Ubuntu OS, the below process will not work as latest NDK is available only for 64-bit and Google has discontinued their support for 32-bit Linux. So, I would suggest you to ™look for other options.
**NOTE:** Please do not attempt to compile it on Windows, your efforts will be in vain. There were many articles saying the same thing. But, I tried anyway as I did not want to setup VM and now I absolutely agree with, what people are saying out there on Internet.

# **Prerequisite:**
With Android NDK r16b, now it is very easy to create Android Standalone Toolchain for compilation of libraries. For that, we will need “Python” to run “make_standalone_toolchain.py” file present inside NDK folder. Generally, Python ships along with Ubuntu OS, but in case it is not available, then please install it.
By pressing “Ctrl + Alt + Del”, you can open terminal windows and then type “python” and hit enter. If it shows details about Python (e.g. version) like shown in below image, then it means, it is installed on your system.

![](https://github.com/ejoker88/hello-world/blob/master/1.png)
