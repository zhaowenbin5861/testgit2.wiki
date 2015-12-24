#爱活动的项目:


## 数据层:

|-----dao

   --- bean

   --- dao

   ---mapper

   ---xml

## 业务层:

|-----service

   --- serverstat

   --- servicebase


## 逻辑层:

|-----controller

   ---  web

   ---  webmobile

-------------------------------------

### 子模块之间的依赖关系 ###
### common ###
<graphviz>
digraph G{

	size = "4, 4";//图片大小
	common[shape=box];/*形状*/

	dao->common[style=bold, label="依赖关系"];//依赖的关系
	imprc->common;
    itask->common;
	lbslib->common;
    mq->common;
	nosql->common;
    dao->common;
	imprc->common;
    qiniu-java-sdk ->common;
    rpc ->common;
    serverstat ->common;
    servicebase ->common;
    web ->common;
    webmobile->common;
}
</graphviz>
### web(controller)###
<graphviz>
digraph G{

	size = "4, 4";//图片大小
	web[shape=box];/*形状*/

	webmobile->web[style=bold, label="依赖关系"];//依赖关系
}
</graphviz>
### service ###
<graphviz>
digraph G{

	size = "4, 4";//图片大小
	serverstat[shape=box];/*形状*/

	servicebase->serverstat[style=bold, label="依赖关系"];//依赖关系
}
</graphviz>
### rpc ###
|----rpc

    |---rpc-im
    |---rpc-message
       |---prc-message-common
    |---rpc-user  
    |---rpc-order

### mq  ###
    |---mq
    	|---rabbitmq
### lbslib ###
    |---lbslib
### quartz ###
    |---itask




### 系统的整体的架构图 ###

![系统架构图](http://i.imgur.com/lBVnU14.jpg)

### 各个项目###
**RPC**

|------- rpcim-common

	|--- rpcim

com.ihotdo.rpc.im.rpc.ImRpcService.Iface.insertUsers(ImRpcUser) : 插入用户

com.ihotdo.rpc.im.rpc.ImRpcService.Iface.insertUsers(ImRpcUser) : 删除用户

com.ihotdo.rpc.im.rpc.ImRpcService.Iface.updateUserNamePwd(ImRpcUser):更新用户名和密码

com.ihotdo.rpc.im.rpc.ImRpcService.Iface.updateUserToken(String, String, String):更新token

com.ihotdo.rpc.im.rpc.ImRpcService.Iface.importUserData(int) : 导入用户信息和用户组信息到新im

com.ihotdo.rpc.im.rpc.ImRpcService.Iface.updateGroupMessageBlock(String, String, int) : 设置离线是否推送群消息	

|------- rpcmessage-common

	|--- rpcmessage

com.ihotdo.rpc.message.RpcRemindService.Iface.insertRemind(RpcUserRemind) : 新增提醒

com.ihotdo.rpc.message.RpcRemindService.Iface.getRemindSetting(int) :获取提醒设置

com.ihotdo.rpc.message.RpcRemindService.Iface.getUserRemind(RpcRemindSearchIn) : 分页查询用户提醒

com.ihotdo.rpc.message.RpcRemindService.Iface.operateUserRemind(int, int, boolean, String) : 操作提醒

com.ihotdo.rpc.message.RpcRemindService.Iface.getUserRemindById(int) : 更具ID获取到提醒

|------- rpctrad-common

	|--- rpctrad

com.ihotdo.trade.common.RpcTradeService.Iface.countDetailByActivityId(int) :  查询活动订单

com.ihotdo.trade.common.RpcTradeService.Iface.getActivityOrder(int, int) : 获取活动报名订单

com.ihotdo.trade.common.RpcTradeService.Iface.getOrderList(GetOrderListInBean) : 获取到订单列表

com.ihotdo.trade.common.RpcTradeService.Iface.getUserPayStatus(int, List<Integer>) : 获取活动订单状态

com.ihotdo.trade.common.RpcTradeService.Iface.confirmActivityOrder(int, int, String) : 确认活动订单验证码

com.ihotdo.trade.common.RpcTradeService.Iface.getOrderInfo(String) : 订单详情

com.ihotdo.trade.common.RpcTradeService.Iface.setActivityFinished(int) : 设置活动结束状态
 	

|------- rpcuser-common

	|--- rpcuser

com.ihotdo.rpc.user.UserRpcService.Iface.getUserRelBySearchIn(RpcUserRelSearchIn) : 获取好友关系

com.ihotdo.rpc.user.UserRpcService.Iface.getUserRelTypes(int, List<Integer>) : 获取用户和指定用户的类型

com.ihotdo.rpc.user.UserRpcService.Iface.getCountByUserIdRelType(int, int) : 查询用户的粉丝、关注、好友数量


com.ihotdo.rpc.user.UserRpcService.Iface.addFollowAll(int, List<Integer>) : 一键关注

### 一些问题 ###
