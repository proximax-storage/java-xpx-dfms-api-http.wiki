Welcome to the java-xpx-dfms-api-http wiki!

### Key facts on the use of api

`drive/add` operation adds on a path. That means upload of directory/file renames that directory to be available on given path. That means 

* upload of directory 'bar` to path `foo` will make that directory content available on path `foo/bar`
* upload of file 'bar` to path `foo` will make that file available on path 'foo'
* original file/directory name is lost so make sure that you preserve file extension etc.
* upload of directory to existing path will fail (i.e. content of uploaded directory is not merged to existing directory)

Upload to non-existent directory results in cryptic BrokenPipe exception. use `makeDir` to create directory for upload.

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

### Test against localhost DFMS instance

  * checkout https://github.com/proximax-storage/xpx-testnet and follow readme to start up local chain node
  * run `docker run --rm --name=dfms --network=proximax-net -p 6366:6366 proximax/sirius-storage-dfms:v0.6.4.1 dfms --test --ledger-addr=http://rest-api.proximax.com:3000`
  * now you can connect the dfms api client to localhost:6366