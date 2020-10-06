<b>NOTICE</b> This page will eventually provide walk-through examples of complete feature-set. For now please refer to [integration tests](https://github.com/proximax-storage/java-xpx-dfms-api-http/tree/master/src/e2eTest) for working examples how to use the library.

See also [JavaDoc](https://proximax-storage.github.io/java-xpx-dfms-api-http/javadoc/) for SDK documentation.

## Central storage interface ##

SDK provides support for 2 types of nodes `DFMSClient` and `DFMSReplicator` which are then used to create instances of all the services provided by respective node type.

### Sample service retrieval

Here is example how to create some of the services of DFMSClient node
```java
// create instance of the client API
DFMSClient client = new DFMSClient(new URL("http://localhost:6366"));
// create instances of the services to access the resources
ContractRepository contractRepo = api.createContractRepository();
DriveRepository driveRepo = api.createDriveRepository();
NetworkRepository contractRepo = api.createNetworkRepository();
```

### Contract

Examples assume that `CONTRACT` constant is available for example as follows

```java
   private static final Cid CONTRACT = Cid.decode("baegbeibondkkrhxfprzwrlgxxltavqhweh2ylhu4hgo5lxjxpqbpfsw2lu");
```

## Contract operations

### Get contract (`contract/get`)

Retrieve information about specific contract

```java
Contract contract = contractRepo.get(CONTRACT).timeout(30, TimeUnit.SECONDS).blockingFirst();
```

### List contract IDs (`contract/ls`)

List all contract CIDs that are available on the node

```java
List<Cid> listedCids = contractRepo.list().timeout(30, TimeUnit.SECONDS).blockingFirst();
```

## Drive operations

All drive operations require specification of contract to use. Contract identifies virtual disk where data get placed. Data get placed on or retrieved from a specified path.

### Add content (`drive/add`)

Content is added on a specified path which means that the name of the file or directory is replaced by whatever is the path. Available `DriveContent` implementations are
* ByteArrayContent - data represented as byte array
* DirectoryContent - data represented as an arbitrary tree structure with named nodes. Children can be any `DriveContent` implementation
* FileSystemContent - file or directory defined by Path. Note that Path is resolved to data at the time when request is made to server. Referenced file/directory needs to exist at the time of request, not instantiation.
* InputStreamContent - data made available as input stream

```java
// prepare content referencing image on specified path
DriveContent content = new FileSystemContent(new File("my/favorite/image.png").toPath());
// now add the image as foo/bar. NOTE that this is file named bar in directory foo
drive.add(CONTRACT, "foo/bar", content).timeout(30, TimeUnit.SECONDS).blockingFirst();
```

### List contents of a directory (`drive/ls`)

Get list of items available on specified path.

```java
// list contents of the foo directory
List<DriveItem> items = drive.ls(CONTRACT, "foo").blockingFirst();
```

### Get information about item (`drive/stat`)

```java
// get info about the bar file
DriveItem item = drive.stat(CONTRACT, "foo/bar").blockingFirst();
```

### Get content (`drive/get`)

Content is retrieved as a `DriveContent` whose `InputStream` provides tar file with requested data.

```java
// get the directory content (tar containing the foo directory with its children)
DriveContent fooDirContent = drive.get(CONTRACT, "foo").timeout(30, TimeUnit.SECONDS).blockingFirst();
// get the file content (tar containing the file bar)
DriveContent barFileContent = drive.get(CONTRACT, "foo/bar").timeout(30, TimeUnit.SECONDS).blockingFirst();
```

See [test utilities](https://github.com/proximax-storage/java-xpx-dfms-api-http/blob/master/src/e2e/java/io/proximax/dfms/test/utils/DriveContentUtils.java) on example of how to store the data to disk and use Apache VFS2 to access the data.

### Remove content (`drive/rm`)

```java
// remove file bar but leave directory foo
drive.remove(CONTRACT, "foo/bar").timeout(30, TimeUnit.SECONDS).blockingAwait();
// remove directory foo and all content recursively
drive.remove(CONTRACT, "foo").timeout(30, TimeUnit.SECONDS).blockingAwait();
```

### Move content (`drive/mv`)

```java
// rename the file bar to bar.png
drive.move(CONTRACT, "foo/bar", "foo/bar.png").timeout(30, TimeUnit.SECONDS).blockingAwait();
```

### Copy content (`drive/cp`)

```java
// copy the file bar to backup inside the foo directory
drive.move(CONTRACT, "foo/bar", "foo/backup").timeout(30, TimeUnit.SECONDS).blockingAwait();
```

### Create directory (`drive/mkdir`)

```java
// create sub-directory newdir in the foo directory
drive.makeDir(CONTRACT, "foo/newdir").timeout(30, TimeUnit.SECONDS).blockingAwait();
```

### Flush data (`drive/flush`)

```java
// flush the contents of he foo directory to replicators
drive.flush(CONTRACT, "foo")
```

## Common issues

`drive/add` operation adds on a path. That means upload of directory/file renames that directory to be available on given path. That means 

* upload of directory `bar` to path `foo` will make that directory content available on path `foo/bar`
* upload of file `bar` to path `foo` will make that file available on path `foo`
* original file/directory name is lost so make sure that you preserve file extension etc.
* upload of directory to existing path will fail (i.e. content of uploaded directory is not merged to existing directory)

Upload to non-existent directory results in cryptic `BrokenPipe` exception. Use `makeDir` to create directory for upload.