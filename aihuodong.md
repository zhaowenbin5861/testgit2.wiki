### tu ###
<graphviz>
digraph G{

	size = "40,40";//图片大小
	webmobile[shape=box];/*形状*/

	webmobile->servicebase;
	webmobile->web;
        web->servicebase;
        servicebase->mq;
        servicebase->dao;
        servicebase->rpcim_common;
        servicebase->rpcuser_common;
        servicebase->rpcmessage_common;
        servicebase->rpctrade_common;
        servicebase->lbslib;
mq->common;
dao->common;

	rpc_users->nosql;
	rpc_users->dao;
        rpc_users->mq;
        rpc_users->rpcuser_common;

        trade_rpc->rpctrade_common;

        rpc_message->nosql;
        rpc_message->rpcmessage_common;
 
        imrpc->nosql;
        imrpc->rpcim_common;
        imrpc->dao;
   
        serverstat->servicebase;
     
        webmanage->web;
       
}
</graphviz>


###  das ###