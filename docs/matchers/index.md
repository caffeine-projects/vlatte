---
outline: 2
---

# Matchers

A matcher is a rule a mock uses to decide which requests to handle. For example, a mock for `GET /users/{id}` can require the user ID to contain only digits. That lets one mock handle requests for both `/users/7` and `/users/42`.

## Mock-file syntax

In a YAML or JSON mock file, `request` describes which calls to match and `response` defines what to send back. To match a header exactly, give its value directly, as in `X-User: "u-7"`.

To check a condition, write `[name, argument1, argument2, …]` in the field. Start with the matcher name and add one item for each argument, in order. Here `hasprefix` checks whether the header starts with `"u-"`.

::: code-group

```yaml [matcher.yaml]
request:
  method: GET
  path: /users
  header:
    X-User: [hasprefix, "u-"]
response:
  status: 200
  body: matched
```

```json [matcher.json]
{
  "request": {
    "method": "GET",
    "path": "/users",
    "header": {"X-User": ["hasprefix", "u-"]}
  },
  "response": {"status": 200, "body": "matched"}
}
```

:::

A `GET /users` request with `X-User: u-7` receives `200` and the body `matched`. With `X-User: team-7`, the prefix check fails.

A matcher with no arguments needs only its name in the list, as in `[present]`. An argument can also be another matcher. For example, `[jsonpath, "$.total", [gt, 10]]` checks that the JSON field `total` is greater than 10.

## Equality and text

### Equality

| Go | Mock-file example | Matches |
|---|---|---|
| `Equal(v)`, `Eq(v)`, `Equalf(format, args...)` | `[equal, 10]` or `[eq, 10]` | An equal value, including request text such as `"10"` when the expected value is numeric. |
| `StrictEqual(v)`, `EQS(v)`, `StrictEqualf(format, args...)` | `[equalstrict, 10]` or `[eqs, 10]` | An equal value under strict comparison. The number `10` matches and the string `"10"` misses. |
| `EqualIgnoreCase(s)`, `EQI(s)`, `EqualIgnoreCasef(format, args...)` | `[equalignorecase, "sent"]` or `[eqi, "sent"]` | Text equal to the argument ignoring case, such as `"SENT"`. |
| `IsIn(items)` | `[isin, ["draft", "sent"]]` | A value equal to an item in the list, such as `"draft"`. |
| `EqualBytes(b)` | `[equalbytes, "aGk="]` | The bytes `hi`. The file argument is standard base64. |

The Go functions ending in `f` format the expected string from the format and its arguments. In a file, supply the resulting string to the corresponding matcher.

### How values compare

Values compare by class and content. Classes are nil, boolean, text, number, list and object. Numbers compare by exact value across Go types, so `10`, `int64(10)` and `10.0` are equal.

- `Equal` and the matchers built on it, including `IsIn`, `Contain` and `ItemsMatch`, read numeric text using the JSON number grammar. `Equal(10)` matches `"10"` and `"1e1"`. Values such as `"010"`, `"+10"` and `" 10"` miss.
- A comparison with a boolean uses Go's `strconv.ParseBool` rules. `Equal(true)` matches `true`, `"true"`, `"t"`, `"1"` and the number `1`.
- `StrictEqual` and `EqualJSON` compare text values as text, so a string containing a number or boolean stays a string. See the [Go package comparison rules](https://pkg.go.dev/github.com/caffeine-projects/vlatte/match).

### Text

| Go | Mock-file example | Matches |
|---|---|---|
| `Contain(v)`, `Containf(format, args...)` | `[contains, "cat"]` | Text containing `"cat"`, such as `"octocat"`, a list containing an equal item, or an object with that key. |
| `HasPrefix(s)` | `[hasprefix, "u-"]` | Text starting with `u-`, such as `u-7`. |
| `HasSuffix(s)` | `[hassuffix, ".json"]` | Text ending in `.json`, such as `order.json`. |
| `GlobMatch(pattern)` | `[glob, "/users/*"]` | Text matching the glob, such as `/users/42`. |
| `RegExpr(expr)` | `[regex, '^[0-9]+$']` or `[regexp, '^[0-9]+$']` | Text matched by a Go regular expression, such as `"42"`. |
| `Trim(m)` | `[trim, [equal, "sent"]]` | Text that the inner matcher accepts after trimming surrounding space, such as `" sent "`. |
| `ToLower(m)` | `[lowercase, [equal, "sent"]]` | Text that the inner matcher accepts after lowercasing, such as `"Sent"`. |
| `ToUpper(m)` | `[uppercase, [equal, "SENT"]]` | Text that the inner matcher accepts after uppercasing, such as `"Sent"`. |
| `Split(sep, m)` | `[split, ",", [len, 3]]` | Text whose list of parts matches, such as `"red,green,blue"` when the inner matcher requires three parts. |

### Presence

| Go | Mock-file example | Matches |
|---|---|---|
| `Present()` | `[present]` | A present value, such as a nonempty first value for an HTTP header. |
| `Nil()` | `[nil]` | A nil value, such as a missing value selected by JSONPath. |
| `Empty()` | `[empty]` | Nil or a zero-length string, list or object. |
| `Truthy()` | `[truthy]` | A value that reads as true, such as `"true"`, `"t"` or `"1"`. |
| `Falsy()` | `[falsy]` | A value that reads as false, such as `"false"`, `"f"` or `"0"`. |
| `Anything()` | `[anything]` | Any value passed to the matcher, including nil. |

### URLs

| Go | Mock-file example | Matches |
|---|---|---|
| `URLPath(pattern)`, `URLPathf(format, args...)`, `URLPathMatch(m)` | `[urlpath, "/users/*"]` or `[urlpath, [hasprefix, "/users/"]]` | The path of a URL, using a glob or nested matcher. Both examples match the path in `/users/42?page=2`. |
| `RequestURI(uri)` | `[requesturi, "/users?page=2&sort=name"]` | A URL with the same path and query, including `/users?sort=name&page=2`. Query parameter names can occur in any order, and repeated values for the same name must stay in order. |

### HTTP content negotiation

| Go | Mock-file example | Matches |
|---|---|---|
| `Accept(mediaType, offers...)` | `[accept, application/json, [application/json, text/plain]]` | An `Accept` header that prefers JSON among the offered types. |
| `NotAcceptable(offers...)` | `[notacceptable, [application/json, text/plain]]` | An `Accept` header that admits none of the offers, such as `text/html` here. |

Use the same offers for each representation of an operation. See [content negotiation](/http/matching#content-negotiation) for choosing a reply or returning HTTP 406.

## Numbers, dates and times

### Numbers

The expected bound in a mock file is a number. The actual value can be a number or numeric text.

| Go | Mock-file example | Matches |
|---|---|---|
| `GreaterThan(n)`, `GT(n)` | `[greater, 10]` or `[gt, 10]` | Values above 10, such as `"11"`. |
| `GreaterThanOrEqual(n)`, `GTE(n)` | `[greatereq, 10]` or `[gte, 10]` | Values at least 10, including `"10"`. |
| `LessThan(n)` | `[less, 10]` or `[lt, 10]` | Values below 10, such as `"9"`. |
| `LessThanOrEqual(n)`, `LTE(n)` | `[lesseq, 10]` or `[lte, 10]` | Values at most 10, including `"10"`. |

### Dates and times

| Go | Mock-file example | Matches |
|---|---|---|
| `Before(t, opts...)`, `BeforeNow(opts...)` | `[before, "now +15 days"]` | A timestamp before the bound, such as the current time in this example. |
| `After(t, opts...)`, `AfterNow(opts...)` | `[after, "now -1 hours"]` | A timestamp after the bound, such as one from 30 minutes ago. |
| `EqualDateTime(t, opts...)`, `EqualDateTimeNow(opts...)` | `[equaldatetime, "2026-01-01T00:00:00Z"]` or `[eqdt, "2026-01-01T00:00:00Z"]` | The specified time, including the same instant written as `2026-01-01T01:00:00+01:00`. |

The bound accepts RFC 3339, ISO 8601 without a zone, HTTP date formats, or `now`. Add an offset from seconds to years, such as `"2026-01-01T00:00:00Z -2 weeks"`. In Go, use a typed option such as `match.ExpectedOffset(3, match.Days)`.

Pass options as a second argument, for example `[before, "now +15 days", {truncate_expected: first day of month}]`.

- `truncate_expected` and `truncate_actual` accept `first minute of hour`, `first hour of day`, `first day of month`, `first day of next month`, `last day of month`, `first day of year`, `first day of next year` and `last day of year`.
- Set `truncate_last: true` to apply the offset before truncating. Use `actual_format` for a Go time layout such as `02/01/2006`.
- Set `local_time: true` to compare wall clocks. An expected timestamp without a zone also uses wall-clock comparison. When a zoned bound is used, an input without a zone is read in the server's zone.

## Lists and objects

Use these matchers for values that contain several items, such as HTTP `Headers`, `Queries` or a JSON array.

| Go | Mock-file example | Matches |
|---|---|---|
| `Len(n)` | `[len, 2]` or `[length, 2]` | Text of two bytes, or a list or object with two entries. |
| `Each(m)` | `[each, [gt, 0]]` | A list or object whose values all match, such as `[1, 2]`. |
| `Some(m)` | `[some, [equal, "sent"]]` | A list with at least one matching item, such as `["draft", "sent"]`. |
| `Item(i, m)` | `[item, 0, [equal, "draft"]]` | A list with a matching item at the zero-based index, such as `["draft", "sent"]`. |
| `ItemsMatch(items)` | `[itemsmatch, ["draft", "sent"]]` | A list with exactly those items in any order, such as `["sent", "draft"]`. |
| `ItemsMatch` with a list of matchers | `[hasexactly, [[equal, "1"], [contains, "2"]]]` | A list with exactly one item per matcher in any order, such as `["v2", "1"]`. |
| `HasKey(path)` | `[haskey, "$.user.id"]` | An object with the selected key or path, such as `{"user":{"id":42}}`. |

## JSON and XML

### JSON

| Go | Mock-file example | Matches |
|---|---|---|
| `JSONPath(path, m)`, `Field(path, m)` | `[jsonpath, "$.total", [gt, 10]]` or `[field, "$.total", [gt, 10]]` | JSON where the selected value satisfies the nested matcher, such as `{"total":12}`. |
| `EqualJSON(doc, opts...)`, `EQJ(doc, opts...)` | `[equaljson, {name: Rex}]` or `[eqj, {name: Rex}]` | JSON equal to the document, such as `{"name":"Rex"}`. |
| `JSONSchema(schema, opts...)` | `[jsonschema, {type: integer}]` | JSON that conforms to the schema, such as `42` for this schema. |

`[eqj, {...}]` matches JSON equal to the document given, in full. An object of options after it loosens that: `ignore_array_order: true` pairs list items up in any order, and `ignore_extra_elements: true` ignores members and list items the stub doesn't name.

`[jsonschema, schema]` matches JSON that conforms to a JSON Schema, an object or JSON text, of draft 2020-12 unless `$schema` or `{draft: 7}` says otherwise; it loads no `$ref` outside the schema.

In Go: `EqualJSON(doc, IgnoreArrayOrder(), IgnoreExtraElements())` and `JSONSchema(text, SchemaDraft(JSONSchemaDraft7))`.

```yaml
request:
  method: POST
  path: /pets
  body: [all, [
    [eqj, {name: Rex, tags: [a, b]}, {ignore_array_order: true, ignore_extra_elements: true}],
    [jsonpath, $.id, [regex, '^[0-9]+$']]
  ]]
```

### XML

| Go | Mock-file example | Matches |
|---|---|---|
| `EqualXML(doc, opts...)`, `EQX(doc, opts...)` | `[equalxml, '<order id="7"/>']` or `[eqx, '<order id="7"/>']` | Equivalent XML, such as `<order id="7"></order>`. |
| `XPath(expr, m, opts...)` | `[xpath, "string(/order/@id)", [equal, "7"]]` | XML where the XPath 1.0 selection satisfies the nested matcher, such as `<order id="7"/>`. |

XML equality ignores attribute order, comments and indentation, trims text, and compares names by namespace URI. Use `ignore_child_order: true` to ignore element order. Set `namespaces: strict` to compare prefixes as well, or `namespaces: none` to ignore namespaces.

`[xpath, expression, matcher]` applies the matcher to what an XPath 1.0 expression selects: nothing is null, one result is itself, more are a list, so `[some, m]` matches any of them; an element is its XML. `{namespaces: {t: "urn:todo"}}` binds a prefix of the expression.

In Go: `EqualXML`, `IgnoreChildOrder`, `XMLNamespaces`, `XPath` and `XPathNamespace`.

### JWTs

| Go | Mock-file example | Matches |
|---|---|---|
| `JWT(m)` | `[jwt, [jsonpath, "$.claims.sub", [equal, "42"]]]` | A decoded JWT with the claim `sub: "42"`. Any signature is accepted. |
| `SignedJWT(keys, m)` | `[signedjwt, keys, [jsonpath, "$.claims.sub", [equal, "42"]]]` | A signed JWT within its lifetime with the same claim. Replace `keys` with public key data. |

`[jwt, matcher]` decodes a JWT and matches `{"header": {...}, "claims": {...}}`, so `jsonpath` reads it. The value is the token or an `Authorization` header with it: `Bearer <token>`, or any other scheme, is read past.

```yaml
request:
  method: GET
  path: /orders
  header:
    Authorization: [jwt, [all, [
      [jsonpath, $.claims.scope, [contains, orders:read]],
      [jsonpath, $.header.alg, [equal, RS256]]
    ]]]
```

`jwt` doesn't check the signature: a token anyone signed matches. `[signedjwt, keys, matcher]` matches only a token signed by one of `keys`, a JWK Set or a JWK, as an object or JSON text, or PEM public keys or certificates, such as the key a GitHub App registers. It refuses `alg: none` and HMAC algorithms, a `kid` none of the keys has (keys without a `kid`, such as PEM ones, are tried in turn), a key whose JWK names another `alg`, and a token whose `exp` is past or `nbf` future. A private key in `keys` fails the mock as it loads.


To check tokens signed by the server's [JWT templates](/templating/), load the signing key with `template.keys` and give `signedjwt` the public key. In Go, `SignedJWT(keys, m)` takes key material as text and panics if it holds no public key.

## Combining

Apply several conditions to the same value. Pass the nested matchers as shown, or as a single list in `all`, `any`, `both`, `either` and `xor`.

| Go | Mock-file example | Matches |
|---|---|---|
| `All(ms...)` | `[all, [[gt, 1], [lt, 9]]]` | Values that satisfy every condition, such as 5. |
| `Any(ms...)` | `[any, [[equal, "draft"], [equal, "sent"]]]` | Values that satisfy at least one condition, such as `"draft"`. |
| `Both(a, b)` | `[both, [gt, 1], [lt, 9]]` | Values that satisfy both conditions, such as 5. |
| `Either(a, b)` | `[either, [hasprefix, "u-"], [hassuffix, "-admin"]]` | Values that satisfy at least one of two conditions, such as `"u-7-admin"`. |
| `XOR(a, b)` | `[xor, [hasprefix, "u-"], [hassuffix, "-admin"]]` | Values that satisfy exactly one condition, such as `"u-7"`. |
| `Not(m)` | `[not, present]` | Values that the inner condition rejects, such as an absent or empty first HTTP header value. |

### Mock-level controls

Use `repeat: 2` at the mock root to serve up to two matching requests. See [Mock lifecycle](/more/mock-lifecycle) for the builder methods `Times` and `Once`. The Go matcher is `matchrepeat.Repeat(2)`.

Place `scenario` at the mock root to require a named state or move it when the mock is picked. See [Scenarios](/scenarios/) for the file and builder forms. The Go matcher is constructed with `matchscenario.Store.Matcher(name, required, next)`, such as `store.Matcher("checkout", "started", "paid")`.

## Custom matchers

### In Go

Any `vlatte.Matcher` works in a Go builder's matcher arguments. The following constructors take Go functions.

| Go-only matcher | Example | Matches |
|---|---|---|
| `Function(fn)` | `match.Function(func(v any) (bool, error) { return v == "ready", nil })` | A value for which the function returns `true`. The function can return an error. |
| `Predicate(fn)` | `match.Predicate(func(v any) bool { return v == "ready" })` | A value for which the predicate returns `true`. |
| `Peek(m, action)` | `match.Peek(match.Equal("ready"), inspect)` | What the inner matcher accepts, after running `inspect`, a `func(any) error`, on the value. |
| `Delegate(name, predicate)` | `match.Delegate("ready", func(a vlatte.MatcherArg) (bool, error) { return a.Value() == "ready", nil })` | A value for which the named function returns `true`. The function also gets the match context and explanation. |

| Protocol | Method | Gets |
|---|---|---|
| HTTP | `Matches(m)`, `RequestMatches(fn)` | The `*http.Request`. |
| gRPC | `Matches(m)`, `CallMatches(fn)` | The `*mockgrpc.Call`. |

```go
m.MustMock(mockhttp.Postf("/upload").
	RequestMatches(func(r *http.Request) (bool, error) { return r.ContentLength > 2048, nil }).
	Reply(mockhttp.Status(http.StatusRequestEntityTooLarge)))
```

A predicate, such as `RequestMatches` or `CallMatches`, can't be described: the admin API can't show, save or store its mock. A matcher given to `Matches` that describes itself is described, under `request.custom`.

### In mock files

A server reads mock files with its registry of matchers: the built-in ones, and the custom ones you give it. A custom matcher is built from its arguments when the mock loads, and its name works anywhere a matcher list does, in mock files, admin API mocks and request journal queries. `request.custom` lists matchers of the whole request: each gets the `*http.Request` (`Builder.Matches` in Go). A registry belongs to the servers you give it to; servers can share one, gRPC ones too, whose `request.custom` matchers get the `*mockgrpc.Call`.

```go
registry := matchbuild.MustNew(matchbuild.WithMatcher("body-too-long",
	func(_ *matchbuild.Registry, args []any) (vlatte.Matcher, error) {
		if len(args) != 1 {
			return nil, errors.New("expected one length")
		}

		limit, ok := args[0].(int64)
		if !ok {
			return nil, errors.New("expected an integer length")
		}

		return match.Function(func(v any) (bool, error) {
			r, ok := v.(*http.Request)
			return ok && r.ContentLength > limit, nil
		}), nil
	}))

m := mockhttp.MustNew(mockhttp.Setup().Matchers(registry))
```

```yaml
request:
  custom: [[body-too-long, 2048]]
response:
  status: 413
```

`matchbuild.Registry` builds the matchers of mock files: `registry.BuildMatcher(spec)` builds one from its spec in Go, as a mock file does.

A custom matcher that opens a file its arguments name opens it from `r.Path(name)`, which reads a relative name from the directory of the mock file, as `body_file` does: `os.ReadFile(r.Path(name))`. Mocks built in Go or sent to the admin API read it from the working directory. A description can load back from another directory, so a matcher that names a file describes itself with the absolute path.

### OpenAPI extension

| Go registry option | Mock-file example | Matches |
|---|---|---|
| `matchopenapi.WithMatcher()` | `[openapi, {spec: pets.yaml, operation: "POST /pets", check: request}]` | An HTTP request that satisfies the selected OpenAPI check. Supply a spec file, an operation ID or method and path, and one of `request`, `content_type` or `security`. |

The CLI registers `openapi` by default. In a Go HTTP server, opt in with `mockhttp.Setup().Matchers(matchbuild.MustNew(matchopenapi.WithMatcher()))`. Use the matcher in `request.custom`, with the spec path relative to the mock file. See [Requests that break the spec](/openapi/contract#how-the-mocks-check-requests).
