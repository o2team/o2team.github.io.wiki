[Aotu.io](http://aotu.io)现在托管在腾讯云上而不是github提供的静态服务器。

很多项目都有一个gh-pages分支来承载该项目的静态站点。比如[Athena](https://github.com/o2team/athena)的gh-pages分支对应的静态站点是[athena.aotu.io](http://athena.aotu.io)。

于是会存在一个问题：『当我们提交代码到gh-pages分支时，我们还需要跑去腾讯云服务器上拉下最新的代码，站点才能最终生效』。这是一个重复的操作，且项目越多时其重复度便会越高~

当遇到『Repeat』的时候我们要考虑怎么『DRY』，所以必须考虑Aotu.io相关子站点、目录的自动化部署，也就是：『当gh-pages分支发生更新操作时，腾讯云这边的代码需要能够同步更新』，范化一下便是：

- 当Github上项目源码发生变更时，能够自动执行目标服务器上某个Shell脚本
- 抑或当Github上项目源码发生变更时，能够调用目标服务器上面某个web接口服务

如何实现？

## webhook

Github提供了[webhook](https://developer.github.com/webhooks/)的服务，它的核心功能简单理解下就是『当某个仓库发生Git相关操作时，能够调用指定的接口服务』，刚好可以实现上述的自动化部署的目的。

问题来了，我们需要在目标服务器（这里是腾讯云）部署一套web接口服务，用来接收github webhook的请求，并做相应的后续处理，如执行某个Shell脚本、调用某个git命令等等。

幸运的是Github上已经有一些很不错的开源webhook接口服务可供选择，我们需要做的是选择一个合适的进行配置和部署而用不着自己去开发实现怎么接收github webhook的请求以及后续的调度处理。本大大下面给大家精选推荐两个。

### adnanh/webhook

这是一个Go语言开发的webhook服务，功能强大配置简单，部署的时候需要在服务器上安装Go语言运行时环境。想学习Go语言开发web服务的童鞋可以参考下它的源码。

项目地址是：https://github.com/adnanh/webhook

### camme/webhook-deployer

如果你暂时对Go没兴趣，刚好又熟悉NodeJS，那么我推荐你使用`webhook-deployer`。这个webhook服务目前只支持对Github项目进行操作处理，功能单一比不过上一个。如果你关心的只是Github源码的同步拉取更新，`webhook-deployer`也足够用了。

项目地址是：https://github.com/camme/webhook-deployer
