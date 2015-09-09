本文主要讲解如何使用OneAPM提供的信息从内存,cpu使用,响应速度等方面优化nodjes应用  
适用于定位于刚刚使用nodejs开发后台的读者

## 本文你可看到以下内容

* [为什么要使用apm](#为什么要使用apm)
* [apm优化实例](#apm优化实例)

## 为什么要使用OneAPM

1. 作为初次开发nodejs应用的时候由于缺乏nodejs的全面认识以及知识的不全面会将大量的时间用在开发功能上,所以开发的功能必将留下一些坑,为了填补这些坑,首先你得能找到这些坑.  
2. 对于长期运行的后台服务,有可能比较明显的问题可以及时的去解决,但是类似内存泄漏,数据库查询慢等需要长期运行才能发现的问题需要一个比较两个时刻的数据对比才能发现  
3. 随着业务请求量的提升,你的应用可能会出现瓶颈,如何找到瓶颈所在.  

有了以上需求,我们看看OneAPM能给我们提供什么

* 响应时间(Response time)

![响应时间占比](http://git.oschina.net/uploads/images/2015/0905/144740_f496149f_663.png "响应时间占比")   

* 性能指数(Apdex score)    
[Apdex](http://martin91.github.io/blog/2015/03/28/the-correct-way-to-metric-server-response-time/)是一个国际通用标准，是对用户体验满意度的量化值。 

![性能指数](http://git.oschina.net/uploads/images/2015/0905/144652_621fd9cf_663.png "性能指数")

* 吞吐量(Throughput)    
![可用率](http://git.oschina.net/uploads/images/2015/0905/144726_00b7b030_663.png "可用率")

* web事物(Web transactions)
![Web事物](http://git.oschina.net/uploads/images/2015/0905/144707_66bb8f88_663.png "Web事物")

* 数据库(Database)
![数据库](http://git.oschina.net/uploads/images/2015/0905/181342_b54ea052_663.png "数据库")

* 外部服务(External Service)
![外部事物](http://git.oschina.net/uploads/images/2015/0905/181715_d9f60184_663.png "外部事物")


## apm优化实例

本文截图来自于在OneAPM上的内容发布系统的实例,在看到响应时间排行图中我们看到排在第一的是登录页面,用户使用的第一个页面就是登   录,这个页面就如此慢会让用户的第一印象就不好,我们来看看它到底慢在什么地方了.
![点响应列表](http://git.oschina.net/uploads/images/2015/0905/183547_9334e405_663.png "点响应列表")
点击如图所示的列表项,我们能看到OneAPM给我们列出了最近的慢事物列表
![web响应](http://git.oschina.net/uploads/images/2015/0905/183702_02b79220_663.png "web响应")
我们点击一个最近的列表进去能够买到OneAPM已给出了非常清晰的信息显示本次慢事物的耗时主要是在外部请求中
![慢事物详情](http://git.oschina.net/uploads/images/2015/0905/184841_66105573_663.png "慢事物详情")

由于本实例应用登录页面会调用第三方单点登录接口来实现登录,为了进一步确定是这个第三方登录接口比较缓慢,我们还要排除是由于自身请求量大导致的网络请求缓慢,此时可以使用OneAPM提供的si监控来查看应用所在的服务器的情况
![服务器网络](http://git.oschina.net/uploads/images/2015/0905/191519_83cab13c_663.png "服务器网络")

我们的服务器的带宽是100M的光钎,从si给出的带宽信息可以确认网络问题是出在第三方登录中.

#总结
对于初学者,尽管可以在开发初期借助本地spyjs就可以看到各种完整的call stack及其耗时,但是线上运行的应用的内存泄漏问题,以及慢事务是需要应用长期运行后才能发现的,所以APM的出现能极大的方便我们持续优化线上的应用