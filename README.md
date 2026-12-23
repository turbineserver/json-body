# json-body

JSON request bodies and JSON replies for [turbine](https://github.com/turbineserver/turbine)'s typed
handlers. A handler parameter of type `Json[T]` is read from the request's body, decoded by the
[json](https://github.com/avin-lang/json) package's derived decoder for `T`; a handler answering a
`Json[T]` answers with `T` encoded as JSON. A body that cannot be read as a `T` is a `415` or `400`
turbine `StatusError` before the handler runs, never a trap, rendered by the router's error format.

```hocon
dependencies {
  turbine { git = "github.com/turbineserver/turbine", version = "0.0.19" }
  json-body { git = "github.com/turbineserver/json-body", version = "0.0.7" }
  json { git = "github.com/avin-lang/json", version = "0.0.10" }
}
```

`json` is listed for its `derives JsonEncoder, JsonDecoder`, which the types read and answered need.

## Using it

```avin
import dev.avinlang.json.{JsonDecoder, JsonEncoder}
import dev.turbineserver.json_body.Json
import dev.turbineserver.turbine.{get, post, put, router}

data NewUser(name: string, email: string) derives JsonDecoder

data User(id: long, name: string) derives JsonEncoder

val api = router
  post("/users", (u: Json[NewUser]) -> Json(User(1, u.value.name), status = 201))
  put("/users/:id", (id: long, u: Json[NewUser]) -> Json(User(id, u.value.name)))
  get("/users/:id", (id: long) -> Json(User(id, "someone")))
```

A `POST /users` of `{"name": "Ada", "email": "ada@example.com"}` is answered `201` with
`{"id":1,"name":"Ada"}`. A `Json` body sits beside path inputs as any other input does: it takes no
position, so `id` above is still the first parameter of the pattern.

The builder form takes the same handlers:

```avin
val built = router().post("/users", (u: Json[NewUser]) -> Json(User(1, u.value.name), status = 201))
```

## Reading a body

`Json[T]` is an input wherever `T` has a `JsonDecoder`. Its `value` is the decoded `T`. The request
is answered without reaching the handler where:

| The request | Is answered |
| --- | --- |
| has no `Content-Type`, or one that is not JSON's | `415` |
| has an empty body | `400`, `invalid JSON body: the body is empty` |
| has a body that is not JSON | `400`, saying what was found and its `line` and `column` |
| has a JSON body that is not a `T`: a field of the wrong type, a missing field, a value of the wrong shape | `400`, saying what is wrong, with the `path` to the value at fault and its `line` and `column` |

**JSON's `Content-Type`** is `application/json`, or any `application/…+json` type
(`application/merge-patch+json`, `application/vnd.example+json`), with any parameters, such as
`charset`, and without regard to case. The `+json` suffix is the registered way of saying "this is
JSON with a particular meaning", so a client sending one is sending JSON the decoder reads.
`application/jsonx`, `text/json` and `application/json-seq` are not JSON's.

The type is judged before the body: an empty body of another type is `415`. A refusal is a
`StatusError` whose `detail` says what is wrong, and the router's `ErrorFormat` renders it as it
renders every other error, in plain text unless the router sets another format. json-body writes no
error body of its own. With the default format the bodies are:

```text
expected application/json, found text/plain
invalid JSON body: expected a string, found a number at name (line 1, column 10)
```

To answer them as JSON, set a format on the router:

```avin
import avin.net.http.Response
import dev.avinlang.json
import dev.turbineserver.turbine.errorFormat

val formatted = router
  errorFormat((e, _) -> Response.json(e.status, json.Json.obj(("error", json.Json.str(e.detail))).render))
  post("/users", (u: Json[NewUser]) -> Json(User(1, u.value.name), status = 201))
```

The [problem-json](https://github.com/turbineserver/problem-json) add-on is such a format, for
RFC 9457's `application/problem+json`.

A `Json[T]` reply is not an error and no format touches it.

Fields are read in any order, and a key no field has is skipped; a field absent from the body takes
its default, or `None` for an `Option`. A body larger than the server's `maxBodyBytes` is answered
`413` by the server before turbine sees it.

## Replies

`Json[T]` is a reply wherever `T` has a `JsonEncoder`: `value` encoded as compact JSON, of the type
`application/json`, with the status `200`. JSON has no charset parameter; it is always UTF-8.

**Another status** is the `status` field: `Json(user, status = 201)`. A `Json` read from a request has
the status `200`, so a handler may answer the value it was given. `jsonReply(status, value)` is the
same response for a handler that answers a `Response`.

A `Result[Json[T], E]` answers with whichever side it holds, an error type with its own `Reply`
carrying its own status:

```avin
import avin.net.http.Response
import dev.turbineserver.turbine.{Reply, StatusError}

data Taken(name: string)

impl Reply for Taken
  toReply() -> Result[Response, StatusError] = Ok(Response.text(409, s"$name is taken\n"))

signUp(u: NewUser) -> Result[Json[User], Taken] =
  if u.name == "root" then Err(Taken(u.name)) else Ok(Json(User(5, u.name), status = 201))

val signups = router
  post("/signups", (u: Json[NewUser]) -> signUp(u.value))
```

A router's middleware wraps a refused body's `415` or `400` as it wraps the handler's reply, and the
format in scope renders the error before the middleware sees the response.

## Describing routes

`Json[T]` says what it reads and answers to turbine's `Router.endpoints()`, for a program that writes
a route's documentation or an OpenAPI document. A `Json[T]` input's body is one `Content` of the type
`application/json`, and a `Json[T]` reply is one `Answer` of that type. Each carries the json
package's `JsonSchema` of `T`: the decoder's for a body, whose objects may hold keys no field has and
whose `Option` fields may be absent, and the encoder's for a reply, which writes every field, `None`
as `null` unless the field is marked `@JsonOmitNone`. The answer has no status, since a reply's `status` is its value's and not its type's.

```avin
import dev.avinlang.json.JsonSchema

val create = api.endpoints().find(e -> e.method == "POST").get.signature.get
val reads = create.body.get.contents(0).value[JsonSchema]().get
val writes = create.answers(0).content.get.value[JsonSchema]().get
```

`reads.toJson()` is the JSON Schema (draft 2020-12) of a `NewUser` body, and `writes.toJson()` that
of the `User` answered. Each type is a named definition, so a nested type is referred to and a
recursive one ends at a reference to itself; a key renamed with `@JsonKey` is under its JSON name.
`requestContent[T]()` and `replyContent[T]()` are the two `Content`s, for an input or a reply of a
program's own that reads or answers JSON.

The `415` and `400` a body is refused with are not described: like the `400` of a path parameter
that does not read, they are errors turbine's description leaves to the reader, as every route
reading a body may answer them.

## Testing

The module `dev.turbineserver.json_body.testing` adds the typed side to turbine's `TestClient`; a
server never imports it. `withJson(value)` on a `TestRequest` sends a `JsonEncoder` value as compact
JSON of the type `application/json`, and `jsonOf[T](response)` decodes a `Response` as a `T` with a
`JsonDecoder`, answering a `Result[T, BodyError]`: `UnsupportedType(found)` where the response's
`Content-Type` is not JSON's, and `Malformed(error)` where the body is empty, is not JSON or is not a
`T`, the error carrying the path to the value at fault.

```avin
import dev.turbineserver.json_body.testing.jsonOf
import dev.turbineserver.turbine.testing.TestClient

val client = TestClient(table)
val response = client.request("POST", "/users").withJson(NewUser("Ada", "ada@example.com")).send()
val user = jsonOf[User](response)
```

## Tests

`avin test` runs `tests/json_body.avin` (`Json` read and answered on its own), `tests/turbine.avin`
(compiled route tables in both forms, middleware, and a request through a server),
`tests/schema.avin` (what `Json` says to `endpoints()`), `tests/testing.avin` (the testing module) and `tests/readme.avin` (this file's examples).
