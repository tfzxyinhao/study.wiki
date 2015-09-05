本文主要讲解如何使用apm提供的信息从内存,cpu使用,响应速度等方面优化nodjes应用  
适用于定位于刚刚使用nodejs开发后台的读者

## 本文你可看到以下内容

* [为什么要使用apm](#为什么要使用apm)
* [apm优化实例](#apm优化实例)

## 为什么要使用apm

1. 作为初次开发nodejs应用的时候由于缺乏nodejs的全面认识以及知识的不全面会将大量的时间用在开发功能上,所以开发的功能必将留下一些坑,为了填补这些坑,首先你得能找到这些坑.  
2. 对于长期运行的后台服务,有可能比较明显的问题可以及时的去解决,但是类似内存泄漏,数据库查询慢等需要长期运行才能发现的问题需要一个比较两个时刻的数据对比才能发现  
3. 随着业务请求量的提升,你的应用可能会出现瓶颈,如何找到瓶颈所在.  

带着以上疑问,我们看看apm能给我们提供什么

1. 响应时间(Response time)

![输入图片说明](http://git.oschina.net/uploads/images/2015/0905/144740_f496149f_663.png "在这里输入图片标题")   

2. 性能指数(Apdex score)
Apdex是一个国际通用标准，是对用户体验满意度的量化值。 

![输入图片说明](http://git.oschina.net/uploads/images/2015/0905/144751_403035c3_663.png "在这里输入图片标题")

![输入图片说明](http://git.oschina.net/uploads/images/2015/0905/144726_00b7b030_663.png "在这里输入图片标题")

![输入图片说明](http://git.oschina.net/uploads/images/2015/0905/144707_66bb8f88_663.png "在这里输入图片标题")

![输入图片说明](http://git.oschina.net/uploads/images/2015/0905/144631_4f108eef_663.png "在这里输入图片标题")
3. 吞吐量(Throughput)    


4. web事物(Web transactions)


5. 数据库(Database)
![输入图片说明](http://git.oschina.net/uploads/images/2015/0905/144652_621fd9cf_663.png "在这里输入图片标题")


6. 外部服务(External Service)
![输入图片说明](http://git.oschina.net/uploads/images/2015/0905/144718_b75782e8_663.png "在这里输入图片标题")

## apm优化实例


[服务端Apdex]:  当前服务端设定的 Apdex T 值为0.5秒。这意味着响应时间小于0.5秒时，为满意状态，介于0.5秒到2秒之间为可容忍状态，2秒以上为不满意状态。  
[浏览器Apdex]:  当前浏览器设定的Apdex T值为2秒。 这意味着浏览器加载时间在2秒内是满意状态，介于2秒到8秒之间为可容忍状态，8秒以上为不满意状态。