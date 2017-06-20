1. 首先按阿里云定义好的要求装好编译环境如boost 或者你根据编译出错的信息自己补齐你的系统所需要的库存
1. 下载code
1. 在examle目录下 执行make static=1


* 此code可以直接在debian下编译
* Linux 3.16.0-4-amd64 #1 SMP Debian 3.16.36-1+deb8u2 (2016-10-19) x86_64 GNU/Linux(Debian GNU/Linux 8 )
* 通过
* 前提是按阿里云要求装好需要的库
* 依赖了第三方的库有
* restclient-cpp-master



服务端可以是任一语言只要能接受http请求