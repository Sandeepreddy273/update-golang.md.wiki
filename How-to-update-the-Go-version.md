Welcome to the update-golang.md

Steps

1. Download the Go version from official website https://go.dev/dl/
2. Check the existing version available in your system using the command `go version`
3. Check the existing path of the go version using the command `which go`
         `/usr/local/opt/go/libexec/bin/go`
4. Moving the current(old) go version to Desktop using below command
         `sudo mv /usr/local/opt/go/libexec/bin/go ~/Desktop/`
5. Now move the latest version from Downloads to the GOPATH by using below command
         `sudo mv ~/Downloads/go /usr/local/opt/go/libexec/bin/go`


Note: This example is best of my knowledge. 