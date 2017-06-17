### ubuntu14.04 下安装 ffmpeg avconv

1. 安装FFmpeg

        sudo apt-get install python-software-properties
	  
        sudo apt-add-repository ppa:mc3man/trusty-media
	
        sudo apt-get update
	
        sudo apt-get install ffmpeg gstreamer0.10-ffmpeg

2. 安装avconv

        sudo add-apt-repository ppa:heyarje/libav-11 && sudo apt-get update
	
        sudo apt-get install libav-tools
	
        avconv 2>&1| grep version | awk '{print $3}'

> 参考文档：https://javablog.net/page/276/install-ffmpeg-ubuntu1404-under-avconv.html