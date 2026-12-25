# json-body

JSON request bodies and JSON replies for [turbine](https://github.com/turbineserver/turbine)'s typed
handlers. A handler parameter of type `Json[T]` is read from the request's body, decoded by the
[json](https://github.com/avin-lang/json) package's derived decoder for `T`; a handler answering a
`Json[T]` answers with `T` encoded as JSON. A body that cannot be read as a `T` is a `415` or `400`
turbine `StatusError` before the handler runs, never a trap, rendered by the router's error format.

```hocon
dependencies {
  turbine { git = "github.com/turbineserver/turbine", version = "0.0.27" }
  json-body { git = "github.com/turbineserver/json-body", version = "0.0.11" }
  json { git = "github.com/avin-lang/json", version = "0.0.13" }
}
```

`json` is listed for its `derives JsonEncoder, JsonDecoder`, which the types read and answered need.

## Using it

```avin
import dev.avinlang.json.{JsonDecoder, JsonEncoder}
import dev.turbineserver.json_body.{Created, Json}
import dev.turbineserver.turbine.{get, post, put, router}

data NewUser(name: string, email: string) derives JsonDecoder

data User(id: long, name: string) derives JsonEncoder

val api = router
  post("/users", (u: Json[NewUser]) -> Created(User(1, u.value.name)))
  put("/users/:id", (id: long, u: Json[NewUser]) -> Json(User(id, u.value.name)))
  get("/users/:id", (id: long) -> Json(User(id, "someone")))
```

A `POST /users` of `{"name": "Ada", "email": "ada@example.com"}` is answered `201` with
`{"id":1,"name":"Ada"}`, and the `GET` and `PUT` are answered `200`. A `Json` body sits beside path
inputs as any other input does: it takes no position, so `id` above is still the first parameter of
the pattern.

The builder form takes the same handlers:

```avin
val built = router().post("/users", (u: Json[NewUser]) -> Created(User(1, u.value.name)))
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
| has a JSON body holding a value its type refuses: a field of a ranged or predicate type outside it, an object breaking its type's `invariant` | `400`, saying why, with the `path` to the value at fault and its `line` and `column` |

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
  post("/users", (u: Json[NewUser]) -> Created(User(1, u.value.name)))
```

The [problem-json](https://github.com/turbineserver/problem-json) add-on is such a format, for
RFC 9457's `application/problem+json`.

A JSON reply is not an error and no format touches it.

**A value its type refuses is a `400` like any other, never a trap** (and so never a `500`). A body
is decoded into its types as they are declared, so a field of a ranged or predicate type outside it,
and an object whose fields break an `invariant` of its type, are decoding errors at their place, and
the handler is never reached with a value its types do not allow:

```avin
type Pages = int within 1..5000

data NewBook(title: string, pages: Pages) derives JsonDecoder

data Span(lo: int, hi: int) derives JsonDecoder
  invariant lo <= hi

val library = router
  post("/books", (b: Json[NewBook]) -> Created(User(1, b.value.title)))
  post("/spans", (s: Json[Span]) -> s"${s.value.lo} to ${s.value.hi}")
```

A `POST /books` of `{"title":"t","pages":0}` and a `POST /spans` of `{"lo":3,"hi":2}` are answered,
in the default format:

```text
invalid JSON body: 0 is out of range for Pages (1..5000) at pages (line 1, column 22)
invalid JSON body: invariant of Span failed: `lo <= hi`; `lo` was 3, `hi` was 2 (line 1, column 15)
```

An invariant is the object's, so its error has the object's path, and the position of its closing
brace; at the top of the body it has no path.

Fields are read in any order, and a key no field has is skipped; a field absent from the body takes
its default, or `None` for an `Option`. An `Option[Option[A]]` field, as a partial update has, tells
an absent key (`None`) from `null` (`Some(None)`), and a reply leaves the key out for `None` and
writes `null` for `Some(None)`. A body larger than the server's `maxBodyBytes` is answered `413`
before any route has the request, in the root router's `ErrorFormat`, the server's reason its
`detail`.

## Replies

A JSON reply is `value` encoded as compact JSON, of the type `application/json`, wherever `T` has a
`JsonEncoder`. JSON has no charset parameter; it is always UTF-8. **Its status is its type's**, so
a route's description says which status it answers:

| The handler answers | Its status | Its description says |
| --- | --- | --- |
| `Json(value)` | `200` | `200` |
| `Created(value)`, `Created(value, location = Some(uri))` | `201`, with `Location: uri` where given | `201` |
| `Accepted(value)` | `202` | `202` |
| `JsonStatus(value, status)` | `status` | no status, since the value chooses it |

A `Json` read from a request answers as itself, so a handler may answer the value it was given.
`Created`'s `location` names the resource made, as a `201` should; a relative reference such as
`/users/1` is the client's to resolve against the request's URI. `Accepted` says the request is taken
and its work not yet done, its value typically saying where to look for the outcome.

**A status the value chooses**, such as a `PUT` that answers `201` where it made the resource and
`200` where it replaced one, is a `JsonStatus`:

```avin
import dev.turbineserver.json_body.JsonStatus

known(id: long) -> bool = id <= 100

val stored = router
  put(
    "/users/:id",
    (id: long, u: Json[NewUser]) -> JsonStatus(User(id, u.value.name), if known(id) then 200 else 201),
  )
```

Its description still gives the body's schema, but no status, so prefer a reply type whose status is
fixed wherever one fits. `jsonReply(status, value)` is the same response as a `JsonStatus`, for a
handler that answers a `Response`.

**A status of a program's own** is a reply type of its own: `jsonReply` makes its response and
`jsonAnswers[T](status)` its description, here a `422` carrying the problems found:

```avin
import avin.net.http.Response
import dev.avinlang.json.JsonEncoder
import dev.turbineserver.json_body.{jsonAnswers, jsonReply}
import dev.turbineserver.turbine.{Answer, Reply, StatusError}

data Invalid(problems: Vector[string]) derives JsonEncoder

impl Reply for Invalid
  toReply() -> Result[Response, StatusError] = Ok(jsonReply(422, self))
  static answers() -> Vector[Answer] = jsonAnswers[Invalid](Some(422))
```

A `Result[Created[T], E]` answers with whichever side it holds, an error type with its own `Reply`
carrying its own status:

```avin
import avin.net.http.Response
import dev.turbineserver.turbine.{Reply, StatusError}

data Taken(name: string)

impl Reply for Taken
  toReply() -> Result[Response, StatusError] = Ok(Response.text(409, s"$name is taken\n"))

signUp(u: NewUser) -> Result[Created[User], Taken] =
  if u.name == "root" then Err(Taken(u.name)) else Ok(Created(User(5, u.name)))

val signups = router
  post("/signups", (u: Json[NewUser]) -> signUp(u.value))
```

A router's middleware wraps a refused body's `415` or `400` as it wraps the handler's reply, and the
format in scope renders the error before the middleware sees the response.

## Describing routes

`Json[T]` says what it reads and answers to turbine's `Router.endpoints()`, for a program that writes
a route's documentation or an OpenAPI document. A `Json[T]` input's body is one `Content` of the type
`application/json`, and a JSON reply is one `Answer` of that type with its type's status: `200` for a
`Json[T]`, `201` for a `Created[T]`, `202` for an `Accepted[T]`, and none for a `JsonStatus[T]`,
whose status is its value's. Each carries the json package's `JsonSchema` of `T`: the decoder's for a
body, whose objects may hold keys no field has and whose `Option` fields may be absent, and the
encoder's for a reply, which writes every field, `None` as `null` unless the field is marked
`@JsonOmitNone`. The `Location` a `Created` may carry is not described.

```avin
import dev.avinlang.json.JsonSchema

val create = api.endpoints().find(e -> e.method == "POST").get.signature.get
val reads = create.body.get.contents(0).value[JsonSchema]().get
val writes = create.answers(0).content.get.value[JsonSchema]().get
```

`create.answers(0).status` is `Some(201)`, `reads.toJson()` the JSON Schema (draft 2020-12) of a
`NewUser` body, and `writes.toJson()` that of the `User` answered. Each type is a named definition, so a nested type is referred to and a
recursive one ends at a reference to itself; a key renamed with `@JsonKey` is under its JSON name.
The schemas are the json package's, so they say what it says: a field of a ranged or predicate type
is described as a value of its root type (a `Pages` above as any `int`), without its range or rule,
and an `invariant` is not described.
`requestContent[T]()` and `replyContent[T]()` are the two `Content`s, for an input or a reply of a
program's own that reads or answers JSON, and `jsonAnswers[T](status)` a reply's whole description.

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
