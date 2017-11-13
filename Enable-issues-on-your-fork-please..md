Hey guys, could you please go to your fork settings and enable the checkbox next to Issues?
I have an issue to submit.

2017-11-13 13:56:46 [Master]    [PoolSpawner] Fork 2 died, spawning replacement worker...
2017-11-13 13:56:46 [Switching] [Setup] (Thread 4) Loading last proxy state from redis
2017-11-13 13:56:46 [Pool]      [bitcoin gold] (Thread 4) Share processing setup with redis (127.0.0.1:6379)
/home/alex/btg/z-nomp-bitcoin-gold/node_modules/bs58check/index.js:46
  if (!payload) throw new Error('Invalid checksum')
                ^

Error: Invalid checksum
    at Object.decode (/home/alex/btg/z-nomp-bitcoin-gold/node_modules/bs58check/index.js:46:23)
    at Object.fromBase58Check (/home/alex/btg/z-nomp-bitcoin-gold/node_modules/bitcoinjs-lib-zcash/src/address.js:8:27)
    at Object.exports.createGeneration (/home/alex/btg/z-nomp-bitcoin-gold/node_modules/stratum-pool/lib/transactions.js:75:42)
    at new BlockTemplate (/home/alex/btg/z-nomp-bitcoin-gold/node_modules/stratum-pool/lib/blockTemplate.js:36:35)
    at JobManager.processTemplate (/home/alex/btg/z-nomp-bitcoin-gold/node_modules/stratum-pool/lib/jobManager.js:141:32)
    at /home/alex/btg/z-nomp-bitcoin-gold/node_modules/stratum-pool/lib/pool.js:587:66
    at itemFinished (/home/alex/btg/z-nomp-bitcoin-gold/node_modules/stratum-pool/lib/daemon.js:155:36)
    at /home/alex/btg/z-nomp-bitcoin-gold/node_modules/stratum-pool/lib/daemon.js:169:17
    at parseJson (/home/alex/btg/z-nomp-bitcoin-gold/node_modules/stratum-pool/lib/daemon.js:85:17)
    at IncomingMessage.<anonymous> (/home/alex/btg/z-nomp-bitcoin-gold/node_modules/stratum-pool/lib/daemon.js:95:17)
2017-11-13 13:56:46 [Master]    [PoolSpawner] Fork 3 died, spawning replacement worker...
