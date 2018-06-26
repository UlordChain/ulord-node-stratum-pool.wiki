Here are some useful configuration tips
**config_example.json**

```
"clustering": {
        "enabled": true,
        "forks": 4
        // The number of threads of poolworker in the mine pool to deal with the connections of miners
 },
 "defaultPoolConfigs": {
        "blockRefreshInterval": 500,
        // Confirm the frequency of the block situation to the daemon via getBlockTemplate in milliseconds
        "jobRebroadcastTimeout": 55,
        // Update the time interval of the miner's working template in seconds
        "connectionTimeout": 600,
        // connectionTimeout for miners
        "emitInvalidBlockHashes": false,
        // Record invalid block
        "validateWorkerUsername": true,
        "tcpProxyProtocol": false,
        "banning": {
            "enabled": true,
             // IP blacklist (based on the percentage of invalid shares)
            "time": 600,
             // Banned the IP for how many seconds
            "invalidPercent": 50,
             // Percentage of invalid share(%)
            "checkThreshold": 50,
             // Shares sample's length
            "purgeInterval": 300
             // Blacklist scanning cycle
        },
        "redis": {
             // redis configurations
            "host": "127.0.0.1",
            "port": 6379,
            "password": ""
        }
   },


 ....
 ....
 **pool_configs/ulord.json**


 "enabled": true,
    "coin": "ulord.json",
    // pool address
    "address": "uWk22L1eVXCV4w3eCLDZpi5EVvn2gDFFST",
    // whether validate miniers' address
    "validateWorkerUsername": true,
    // When the payment module pays the miner, if an invalid address is found, this is the alternate address to replace the invalid address
    "invalidAddress": "uhpm1PFGb56G3aZxF4feueab98kQcbLixk",
    "walletInterval": 1,
    // Third party draw for per block(%)
    "rewardRecipients": {
        "uVvfixZ1rAXx7ktFCNuRgHrU5yWoDNurEy": 1.0
    },
    "tlsOptions": {
        "enabled": false,
        "serverKey":"",
        "serverCert":"",
        "ca":""
    },
    "paymentProcessing": {
	"minConf": 10,
        "enabled": true,
        "paymentMode": "pplnt",
         // Payment period, the time interval between each payment
        "paymentInterval": 3600,
         // The minimum transaction amount paid each time, less than that amount of transaction will be temporarily preserved by the mine pool
        "minimumPayment": 0.1,
        "daemon": {
            // Daemon configuration
            "host": "127.0.0.1",
            "port": 19889,
            "user": "ulordpool",
            "password": "ulordpool"
        }
    },
    "ports": {
        "7200": {
            "tls":false,
            // The initial difficulty of the port
            "diff": 0.05,
            "varDiff": {
                // This port has minimal difficulty
                "minDiff": 0.04,
                // This port has maxmum difficulty
                "maxDiff": 16,
                // Target value automatically adjusted for difficulty (submission interval for each share)
                "targetTime": 15,
                // The time period of adjust difficulty
                "retargetTime": 60,
                "variancePercent": 30
            }
        }
    },
    "daemons": [
	{   
            "host": "127.0.0.1",
            "port": 19889,
            "user": "ulordpool",
            "password": "ulordpool"
        }
    ],
```