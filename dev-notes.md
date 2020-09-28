### Gaps in API understanding

`drive/stat` response provides item cid as object with property `"/"`. What is that for and how should I handle it? Is it always `/` or can the property name change? Have not seen it change so I made static mapping

Contract field `duration` - number but what does it represent? do I expose it just as a number?

PublicKey -> Cid conversion requires some proximax codec. How does that work?

Which endpoints should be implemented by the java dfms http api? I see
* drive - 
* contract - I am not clear on implementation of 
* network

### Test against localhost DFMS instance

  * checkout https://github.com/proximax-storage/xpx-testnet and follow readme to start up local chain node
  * run `docker run --rm --name=dfms --network=proximax-net -p 6366:6366 proximax/sirius-storage-dfms:v0.6.4.1 dfms --test --ledger-addr=http://rest-api.proximax.com:3000`
  * now you can connect the dfms api client to localhost:6366

### Create new contract

1. checkout https://github.com/proximax-storage/xpx-testnet and follow readme to start up local chain node. Do not ever call `./generateNemesisBlock.sh` (see issue #8)
2. Decide on what contract you are to create (assuming 3 replicas meaning we need 3 replicators)
3. Start DFMS client and 3 replicator nodes (each replicator has different private key (with funds) specified via the `-k` argument
```sh
docker run --rm -d --name=dfmsc  --network=proximax-net -p 6366:6366 proximax/sirius-storage-dfms:v0.8.0-rc6  dfms  --test --ledger-addr=http://rest-api.proximax.com:3000 --k=ABCDEF1234567890ABCDEF1234567890ABCDEF1234567890ABCDEF1234567890
docker run --rm -d --name=dfmsr1 --network=proximax-net -p 6400:6466 proximax/sirius-storage-dfmsr:v0.8.0-rc6 dfmsr --test --ledger-addr=http://rest-api.proximax.com:3000 --k=BCDEF1234567890ABCDEF1234567890ABCDEF1234567890ABCDEF1234567890A
docker run --rm -d --name=dfmsr2 --network=proximax-net -p 6401:6466 proximax/sirius-storage-dfmsr:v0.8.0-rc6 dfmsr --test --ledger-addr=http://rest-api.proximax.com:3000 --k=CDEF1234567890ABCDEF1234567890ABCDEF1234567890ABCDEF1234567890AB
docker run --rm -d --name=dfmsr3 --network=proximax-net -p 6402:6466 proximax/sirius-storage-dfmsr:v0.8.0-rc6 dfmsr --test --ledger-addr=http://rest-api.proximax.com:3000 --k=DEF1234567890ABCDEF1234567890ABCDEF1234567890ABCDEF1234567890ABC
```
4. Connect all 3 replicators to the DFMS node (dfmsc logs the multiaddr)
```
POST http://localhost:6400/api/v1/net/connect?arg=%2Fip4%2F10.10.0.1%2Ftcp%2F63666%2Fp2p%2F12D3L7AV4YzCg2foDgWqFxqWoSs35JJem7Zo9t75UbQTSzZH1WZh
POST http://localhost:6401/api/v1/net/connect?arg=%2Fip4%2F10.10.0.1%2Ftcp%2F63666%2Fp2p%2F12D3L7AV4YzCg2foDgWqFxqWoSs35JJem7Zo9t75UbQTSzZH1WZh
POST http://localhost:6402/api/v1/net/connect?arg=%2Fip4%2F10.10.0.1%2Ftcp%2F63666%2Fp2p%2F12D3L7AV4YzCg2foDgWqFxqWoSs35JJem7Zo9t75UbQTSzZH1WZh
```
5. compose the contract
```
POST http://localhost:6366/api/v1/contract/compose?arg=1000000&arg=432000s&replicas=3
```

### Infrastructure info

outdated (yet likely still useful) openapi definition of the api
* https://app.swaggerhub.com/apis-docs/Wondertan/DFMS_API/1.0.0

reference implementation
* https://github.com/proximax-storage/go-xpx-dfms-api-http
* https://github.com/proximax-storage/go-xpx-dfms-api
* https://github.com/proximax-storage/go-xpx-dfms-drive

replicator nodes
* replicator-1: 54.179.139.207
* replicator-2: 54.169.42.125
* replicator-3: 54.254.169.143
* replicator-4: 54.254.253.62
* replicator-5: 54.254.207.136

### info from Shin

Bcstage1.xpxsirius.io has been updated to v0.5.1

I've deployed 3 dfmsr:

* stg-dfmsr1.xpxsirius.io
* stg-dfmsr2.xpxsirius.io
* stg-dfmsr3.xpxsirius.io

P2p port is 64666

API port 6466