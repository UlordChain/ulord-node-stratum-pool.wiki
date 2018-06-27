##0. Optimize the front-end module

We have updated the master branch on the front part of the updated part includes/libs/web. Js, / libs/apiEx js, / web.

Where /libs/web.js and /libs/apiEx.js redefine the logic of the API part and achieve front-end separation.The files under the web folder are static files on the front end packaged using react.js.
Hera are new apis for fontend:
```
/api/chartsDataPool     //The main chart data of the mining pool recorded the calculating force of the ore pool in recent period

/api/poolStats      //Operation: the whole mine pool minerCounts workerCounts, networkDiff, networkSols, totalHashrate, hashrateAverage

/api/blockList?index=[pageNum]    //Get the information of today's blocks，pageNum beginning of 0

/api/minerList?index=[pageNum]    //Get miners information: miner address, number of mining machines, current block submission shares, invalid shares, hashrate.With whole workerCount and minerCount behind,pageNum beginning of 0

/api/minerStats?address=[address]&index=[pageNum]    //Gets the state of the mining machine in the address: hashrate, the name of the mining machine, whether it is online, the last submission time, difficulty，pageNum beginning of 0

/api/chartsDataAddress?address=[address]    //Gets the chart coordinate information for the address

/api/paymentsData?address=[address]?index=[pageNum]    //Get the transaction information on the address: transaction amount, transaction id, transaction time,pageNum beginning of 0
```

After the web module optimization is removed, it is stable enough that there is no need to use multiple processes to increase stability.

##1. Enforce cli commands

We have enhanced the cli command for the mine pool, which can be used to interfere with the operation of the mine pool without restarting the pool.

###Usage: execute node ./scripts/cli.js [command] [param1] [param2]

The cli command currently supported is as follows:

1) getConnectios: query the real number of mining machines under this address (there may be an error, but the error is not large, considering the situation of reconnection), examples: The node cli.js getConnections UbHPPtzVu37yfuVvm1jKTozkkyGQDHKpYz. This command will be generated under the logs folder UbHPPtzVu37yfuVvm1jKTozkkyGQDHKpYz two log files. The log and UbHPPtzVu37yfuVvm1jKTozkkyGQDHKpYz_moniter log, respectively record the number of mill on the address of each process and delivery address of shares.

2) addBlackMember: block the share submission under this address. When you think there is a ghost miner, this is your weapon. Example: the node cli.js addBlackMember UbHPPtzVu37yfuVvm1jKTozkkyGQDHKpYz.

3) removeBlackMember: remove the address from the blacklist. The node cli.js removeBlackMember UbHPPtzVu37yfuVvm1jKTozkkyGQDHKpYz.

In the development...

####2.Remove some old apis

We removed some old methods that might cause problems that were previously used to interact with cpumulti.
