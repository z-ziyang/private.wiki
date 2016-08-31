各位评委好!我是张紫阳,是华中科技大学软件学院研二研究生。今年6月份很荣幸的能在云计算部门CPU普哥的

微服务项目组实习，导师是许天锡，天锡哥。下面我将会从下面四个方面来汇报本次答辩的主要内容。
首先是学习篇，此次实习所学一系列相关知识始终围绕微服务展开的，容器化Docker方面学习知识主要包括：

基础部分包括镜像、容器、registry仓库还有dockfile知识还有docker数据卷挂载与跨主机网络通信，以及如

何完整构建一个应用。Kubernetes这块主要的学习内容主要包括核心服务组件像apiserver、schedule、

controller-manager这类，k8s操纵关键对象pod rc service daemonset 这类，网络配置技术，还调研了k8s相

关的常见存储技术和这个k8s开发API接口知识。之后学习与k8s密切相关的ETCD存储搭建和使用知识以及去学习

如何构建一个完整的微服务。
之后是任务篇，实习阶段接受到第一个主要任务是关于Mithra中Kubernetes RESTful接口调用开发。Mithra初

版compute模块中与Kubernetes交互对服务容器操控，由Kubernetes的命令 Kubectl 操作，这样的操作带来的

效率较低，因为kubectl 命令操作在最终也是要调用k8s的API接口。直接调用Kubernetes的APi RESTful 接口

这样效率更快。
，，，，，照着读。。。
 Kubernetes API是 集群系统中的重要组成部分，各部件之间通过该API接口实现解耦合
 API 符合标准的HTTP REST格式，同时Kubernetes 也为某些非标准的REST行为实现了附加的API接口，如：

Watch某个资源的变化
 Kubernetes同时也使用swagger-ui提供API在线查询功能
对Mithra需要的关键对象RC DS POD等操作接口调用开发已完成，最终由冰姐和锡哥帮忙调整，协助解决相关

bug, 现已投入Mithra环境中，基本上满足现在项目的需求。

由于工作环境的需求， Kubernetes由之前的1.2升级到1.3。而1.3 新特性的原因导致一些操作出现问题，例如

DS 删除 ,pods的 状态watch 监控等 最终由冰姐和锡哥帮忙分析，调研分析kubectl 操作对象的流程设计， 

调整代码逻辑并将其解决。