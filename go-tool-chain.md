### go mod
Initialize one go module and add required 3rd module
```
go mod init roland
go get -u github.com/chromedp/chromedp@v0.1.0
go mod edit -require="github.com/chromedp/chromedp@v0.1.0"
go mod tidy
```
Update all modules
```
# check module package needed to be upgraded
go list -m -u all
# upgrade all package
go get -u need-upgrade-package
go get -u
```