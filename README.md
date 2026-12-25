# rapidoc-go

Serves a [RapiDoc](https://rapidocui.com) API reference from a Go web app: an interactive page for your OpenAPI document, with a console to try requests.

```bash
go get github.com/rapi-doc/rapidoc-go
```

```go
package main

import (
	"net/http"

	rapidoc "github.com/rapi-doc/rapidoc-go"
)

func main() {
	mux := http.NewServeMux()

	docs := rapidoc.Handler(rapidoc.Options{SpecURL: "/openapi.json"})
	mux.Handle("/docs", docs)
	mux.Handle("/docs/", docs)

	http.ListenAndServe(":8080", mux)
}
```

Open `/docs`. Nothing is loaded from another site: the package carries the RapiDoc bundle, pinned to one release.

It is a plain `net/http` handler with no dependencies, so it works wherever one does.

## Where the OpenAPI document comes from

`/openapi.json` in the example is a URL of your own app. Go has no built-in OpenAPI support, and this package shows a document; it does not create one. There are three usual sources:

**A framework that generates it from your code.** [Huma](https://huma.rocks) builds the document from your typed handlers and serves it at `/openapi.json`; [Fuego](https://github.com/go-fuego/fuego) works the same way. Point `SpecURL` at the framework's document ([Huma example](#huma) below).

**A tool that generates it from comments.** [swaggo/swag](https://github.com/swaggo/swag) writes `docs/swagger.json` from comments above your handlers when you run `swag init`. Serve or embed that file as in the next case; RapiDoc reads Swagger 2.0 as well as OpenAPI 3.

**A file you write** (spec-first), often the input of a code generator such as [oapi-codegen](https://github.com/oapi-codegen/oapi-codegen) or [ogen](https://github.com/ogen-go/ogen). Embed a JSON file and hand it over; it is written into the page, so no URL is needed:

```go
//go:embed openapi.json
var spec []byte

docs := rapidoc.Handler(rapidoc.Options{Spec: spec})
```

`Spec` takes JSON. For a YAML file, serve it and use `SpecURL`; RapiDoc reads YAML in the browser:

```go
//go:embed openapi.yaml
var spec []byte

mux.HandleFunc("GET /openapi.yaml", func(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/yaml")
	w.Write(spec)
})
docs := rapidoc.Handler(rapidoc.Options{SpecURL: "/openapi.yaml"})
```

## Options

```go
rapidoc.Handler(rapidoc.Options{
	UIPath:     "/reference",
	SpecURL:    "/openapi.json",
	Title:      "Pets API",
	Attributes: map[string]any{"render-style": "focused", "allow-try": false},
})
```

| Option | Default | |
| :--- | :--- | :--- |
| `UIPath` | `/docs` | URL path the reference page is served at: the path you mount the handler on. `/` is the site root |
| `SpecURL` | | URL of your OpenAPI document, which the browser fetches when the page opens. Use it when the app already serves the document |
| `Spec` | | The OpenAPI document itself: JSON as `[]byte`, `json.RawMessage` or `string`, or a value that `encoding/json` marshals to it. It is written into the page, so the browser makes no request for it. With both, `Spec` is shown and `SpecURL` is the download link. YAML is not read here; serve it and use `SpecURL` |
| `Title` | `API Reference` | Page title |
| `Assets` | `rapidoc.Bundled` | `Bundled`: the app serves `rapidoc-min.js`. `rapidoc.CDN`: the browser loads the same version from jsDelivr, checked against its SRI hash. `rapidoc.ScriptURL(url, integrity)`: a URL of your own |
| `Attributes` | | [Attributes of `<rapi-doc>`](https://rapidocui.com/api/), in kebab-case or camelCase. They win over the package's own, and `nil` removes one |
| `Head` | | HTML added to the end of `<head>`, as given |
| `CSS` | | CSS added in a `<style>` element, as given |
| `Lang` | `en` | Language of the page |
| `Nonce` | | `func(*http.Request) string` that reads the request's Content-Security-Policy nonce, which is then set on every `<script>` and `<style>` |
| `PublicUIPath` | `UIPath` | `UIPath` as the browser sees it, when `http.StripPrefix` or a reverse proxy removes a prefix before the request reaches the handler |

These are the options of every RapiDoc integration, in Go naming.

`Handler` panics on options that cannot be used (an attribute name that is not valid, a `Spec` that is not JSON), as `http.ServeMux` does on a pattern it cannot use. When the options come from outside the program, such as a spec read from a file at startup, check them first:

```go
if err := options.Validate(); err != nil {
	log.Printf("API docs disabled: %v", err)
} else {
	mux.Handle("/docs/", rapidoc.Handler(options))
}
```

`Middleware(options)` serves the reference and passes every other request to the next handler.

## With a router or framework

The handler matches the full request path, so mount it without stripping the prefix.

```go
// chi
r.Mount("/docs", rapidoc.Handler(rapidoc.Options{SpecURL: "/openapi.json"}))

// Gin
docs := gin.WrapH(rapidoc.Handler(rapidoc.Options{SpecURL: "/openapi.json"}))
router.GET("/docs", docs)
router.GET("/docs/*file", docs)

// Echo
docs := echo.WrapHandler(rapidoc.Handler(rapidoc.Options{SpecURL: "/openapi.json"}))
e.GET("/docs", docs)
e.GET("/docs/*", docs)

// Fiber (github.com/gofiber/fiber/v2/middleware/adaptor)
app.Use("/docs", adaptor.HTTPHandler(rapidoc.Handler(rapidoc.Options{SpecURL: "/openapi.json"})))
```

### Huma

[Huma](https://huma.rocks) generates the OpenAPI document and serves it at `/openapi.json`. Turn off its built-in docs page and mount RapiDoc on the router underneath:

```go
router := chi.NewMux()

config := huma.DefaultConfig("Pets API", "1.0.0")
config.DocsPath = "" // RapiDoc serves /docs
api := humachi.New(router, config)

router.Mount("/docs", rapidoc.Handler(rapidoc.Options{
	SpecURL: "/openapi.json",
	Title:   "Pets API",
}))
```

## Notes

- The handler answers `GET` and `HEAD` on the page, `{UIPath}/oauth-receiver.html`, `{UIPath}/rapidoc-min.js` and its license file. Any other path is a 404 (or goes to the next handler, with `Middleware`).
- OAuth sign-in returns to `{UIPath}/oauth-receiver.html`, served on your own origin, also with `rapidoc.CDN`.
- The bundle is sent with an `ETag`, and `rapidoc-min.js.LICENSE.txt` next to it lists the libraries inside it.
- `rapidoc.BundleVersion()` is the RapiDoc release the package carries (the file `RAPIDOC_VERSION`).
- The page, its routes and its HTML follow the [RapiDoc integration contract](https://rapidocui.com/docs/get-started/build-an-integration/), which the integrations for JavaScript, Python and .NET also implement; `testdata/conformance` holds its fixtures.

Go 1.22 or later. MIT.

## Upgrading to v0.5.0

v0.5.0 ships rapidoc 16.0.0 in place of 15.2.1. The options, the page and its routes are unchanged. rapidoc 16 removed some attributes, so check what you pass to `<rapi-doc>`: `sort-tags`, `sort-endpoints-by` and `sort-schemas` are gone, and tags, operations and schemas have the order of the OpenAPI document. To put some first, use `filter-operations` (`Attributes: map[string]any{"filter-operations": "tag:orders /**"}`). `show-badges-in-nav-bar` is gone too: hide the dots with the CSS `rapi-doc::part(nav-badge-dot) { display: none; }`. In the document, write `x-taggroups` as `x-tagGroups`, and `x-tagExpanded` or `x-expanded` as `x-tag-expanded`. The [v15 to v16 migration guide](https://rapidocui.com/docs/rapidoc/migration/v15-to-v16/) has the details.

New since 15.2.1: `render-style="tag"` (`Attributes: map[string]any{"render-style": "tag"}`) shows one tag at a time with all its operations on one page, so large APIs open sooner than with `read`; `generate-missing-tags` skips a version or `api` at the start of a path; and operations marked `x-internal` or `x-hidden` are left out of the page, not only of the sidebar.

## Upgrading to v0.4.2

v0.4.2 ships rapidoc 15.2.1 in place of 15.2.0. Nothing changes in `Attributes` or in the page and its routes. The bundle has two fixes: an optional field written as `anyOf` (or `oneOf`) of a schema and `null`, as many generators write a nullable value, shows as that type marked nullable (`string┃null`) instead of an ANY OF block, and generated examples use the `examples` a field declares next to `anyOf`/`oneOf`, for optional fields and for unions such as an integer-or-string id.

## Upgrading to v0.4.1

v0.4.1 ships rapidoc 15.2.0 in place of 15.1.0. Nothing changes in `Attributes` or in the page and its routes. The bundle has two fixes: rapidoc 15.1.1 keeps a schema property named `__proto__`, which was dropped from the schema tree and examples, and rapidoc 15.2.0 resolves relative server URLs (`./api`, path- and operation-level `servers`, `{basePath}/api`) against the address the spec is served at, as OpenAPI defines, instead of the docs page's.

## Upgrading to v0.4.0

v0.4.0 ships rapidoc 15.1.0. rapidoc 15 removed some attributes, so check your `Attributes`: `theme: "light"` and `theme: "dark"` are gone (use `color-scheme`), `mock-server-status-strategy` is written in front of the codes (`mock-server-status-code: "random:200, 500"`), `default-schema-tab: "model"` is `schema`, and `mcp: "none"` is `false`. The [v14 to v15 migration guide](https://rapidocui.com/docs/rapidoc/migration/v14-to-v15/) lists the rest. rapidoc 15.1.0 adds `try-style` (`Attributes: map[string]any{"try-style": "dialog"}` opens a request dialog from each operation's TRY button). The page and its routes are unchanged; an option that is an empty string still counts as not set.

## Upgrading to v0.3.2

v0.3.2 ships rapidoc 14.1.0, which adds the `amber` theme (`Attributes: map[string]any{"theme": "amber"}`). Nothing else changes in `Attributes` or in what the page shows.

## Upgrading to v0.3.1

v0.3.1 ships rapidoc 14. Nothing changes in `Attributes` or in what the page shows: rapidoc 14 has no attribute changes ([v13 to v14](https://rapidocui.com/docs/migration/v13-to-v14/)).

## Upgrading to v0.3.0

v0.3.0 ships rapidoc 13, which changed one set of attributes: `filter-operations` replaces `match-paths`, `match-type` and `remove-endpoints-with-badge-label-as`, and rapidoc 13 ignores those three. If your `Attributes` set any of them, set `filter-operations` instead. Matching is exact, so a v12 `match-paths` prefix becomes a glob: `Attributes: map[string]any{"filter-operations": "/pets/**"}`. The [v12 to v13 migration guide](https://rapidocui.com/docs/migration/v12-to-v13/) has the other terms (`tag:`, `badge:`, `deprecated`, `!` to leave out).

## Releasing (for maintainers)

A release is a git tag; the Go module proxy picks it up, and there is no registry account or upload.

1. **Choose the bundle.** To ship a newer RapiDoc, run `scripts/sync.sh <version>` (for example `scripts/sync.sh 12.3.0`). It replaces `assets/`, the fixtures in `testdata/conformance/` and `RAPIDOC_VERSION`. Skip this for a release that only changes the Go code.
2. **Check.** `go test ./...`
3. **Merge to `main`** and wait for the Test workflow.
4. **Tag and push:**

   ```bash
   git tag v0.1.1
   git push origin v0.1.1
   ```

5. **Verify.** `go get github.com/rapi-doc/rapidoc-go@v0.1.1` in a new module, and check https://pkg.go.dev/github.com/rapi-doc/rapidoc-go (the first request for a new version makes the proxy fetch it).

Which number to raise: a fix or a newer bundle is a patch (v0.1.1); a new option is a minor (v0.2.0). While the version is v0.x, a change that breaks existing code is also a minor, and is called out in the release notes. A tag cannot be moved or reused once the proxy has seen it, so fix a bad release with a new tag.
