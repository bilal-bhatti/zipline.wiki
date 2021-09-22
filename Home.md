Zipline is a tool to help build RESTful APIs in Go. The intent is to enable separation of HTTP/S request/response marshaling and un-marshaling from request/response processing, apply consistent request/response handling, generate API documentation, without requiring a runtime dependency on any additional packages. It can be used with any of the popular routing packages. The examples in this repo use `chi`.

It's a template driven code generation tool. An example of a template is [Zipline Template](https://github.com/bilal-bhatti/zipline/blob/master/example/web/bindings.go). Without this template the tool doesn't do anything. Once a similar template has been created, simply run `zipline ./...` from the Go project root.

It will generate the following files:
* `bindings_gen.go` in the same folder as the `bindings.go`
* `API.md` [Example](https://github.com/bilal-bhatti/zipline/blob/master/API.md)
* `api.oasv2.json` [Example](https://github.com/bilal-bhatti/zipline/blob/master/api.oasv2.json)
* `api.oasv3.json` [Example](https://github.com/bilal-bhatti/zipline/blob/master/api.oasv3.json)

Check [here](https://github.com/bilal-bhatti/zipline/tree/master/example/web) for examples.