Welcome to the java-xpx-dfms-api-http wiki!

### Key facts on the use of api

`drive/add` operation adds on a path. That means upload of directory/file renames that directory to be available on given path. That means 

* upload of directory 'bar` to path `foo` will make that directory content available on path `foo/bar`
* upload of file 'bar` to path `foo` will make that file available on path 'foo'
* original file/directory name is lost so make sure that you preserve file extension etc.
* upload of directory to existing path will fail (i.e. content of uploaded directory is not merged to existing directory)

Upload to non-existent directory results in cryptic BrokenPipe exception. use `makeDir` to create directory for upload.