
**Archived.** I wrote this while developing
 [Remote Tools](https://remote-tools.co.uk/), to let a Go program and an
 Electron front end talk to each other. I ended up going with localhost and
 a self-signed TLS certificate instead, so this is no longer maintained.


# node-ipc-client
 Nodejs Inter-process communication client for Window, Mac and Linux that is designed to work with the golang server.

### Overview 

The client connects to a unix socket (Macos/Linux) or named pipe (Windows) created by the golang-ipc server. 

### Usage 

I have created a go library that creates a server and I use the two library's to establish communication between a ElectronJS and Go program.

use this library with ElectronJs to connect and communucate with a go application and have a go 

https://github.com/james-barrow/golang-ipc

### Licence

MIT 
