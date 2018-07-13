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

and some moniter apis
```

After the web module optimization is removed, it is stable enough that there is no need to use multiple processes to increase stability.

##1. Enforce cli commands

We have enhanced the cli command for the mine pool, which can be used to interfere with the operation of the mine pool without restarting the pool.

###Usage: execute node ./scripts/cli.js [command] [param1] [param2]

The cli command currently supported is as follows:

1) addMoniter: Add a listener to the suspect address.When you want to listen for low-level activity on an addres,type `node cli.js addMoniter UbHPPtzVu37yfuVvm1jKTozkkyGQDHKpYz`,Your front-end routing `/Moniter` is then activated,You can monitor all the underlying activities of the address through this.(One at a time,You'd better remove the current address before monitoring another one)

![screen](https://www.u1pool.com/screen.png)

2) removeMoniter:remove moniter for an address.Example: `node cli.js removeMoniter UbHPPtzVu37yfuVvm1jKTozkkyGQDHKpYz`.

3) addBlackMember: block the share submission under this address. When you think there is a ghost miner, this is your weapon. Example: `node cli.js addBlackMember UbHPPtzVu37yfuVvm1jKTozkkyGQDHKpYz`.

4) removeBlackMember: remove the address from the blacklist. The node cli.js removeBlackMember UbHPPtzVu37yfuVvm1jKTozkkyGQDHKpYz.

In the development...
