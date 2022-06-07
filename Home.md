Welcome to the `pymon` wiki!

`pymon` is aimed on providing simple and extensive set of features for developing systems with complex domain with functional programming.

## Monads

**Monad** mainly is a combination of objects - container and binding function.

**Container** is some wrapper around value which provides some meta-data (or actual additional data).

**Binding function** is some function that describes rules of applying **Container** to some function.

### `Pipe` and `Future`

Provides functionality for building sync pipelines. It provides 2 methods - `Pipe.then` (`<<`) and `Pipe.then_future` (`>>`) (see [proposal](https://github.com/katunilya/pymon/discussions/60)) that execute next function based on wrapped into `Pipe` variable. To exit `Pipe` and unpack use `Pipe.finish` method. `Future` doesn't require `finish` usage as it is unpacked via built-in `await` statement.

Basically pipe operator just swaps argument on the left with argument on the right. For example in F#:

```fsharp
let (|>) v f = f v

let add a b = a + b

3 |> add 5
// ┌----------┐
// |          |
// |          V
// 3 |> add 5 3
```

With `Pipe` and `Future` following can be achieved:

```python
result = await (
   Pipe(b"http://...")
   << query.take                # from byte representation of route take query part after '?'; returns `Pipe[bytes]`
   << query.bytes_to_dict       # convert byte string to dictionary representation of query; returns `Pipe[dict[str, str]]`
   << query.bind_to(FindUsers)  # insert dictionary values into pydantic model; returns `Pipe[FindUsers]`
   >> database.find             # make async call to database; returns `Future[list[User]]`
)
```

`Future` is mainly abstraction over asynchronous value. It allows to build async pipelines in sync context.

### `Maybe`

We often have to work with `None` and perform checks if value is actually some value and not `None`. Commonly languages provide specific container for handling such values.

| Container | Meaning |
| --- | --- |
| `Some` | Value is actually there, we work with something existing |
| `Nothing` | Value is not present and the is `Nothing` to work with |

| Binding function | Meaning |
| --- | --- |
| `if_some` | Function will be executed only in case `Some` is passed |
| `if_none` | Function will be executed only in case `None` is passed |

⚠️ **Important notice**

`pymon` does not provide dedicated `Some` and `Nothing` containers, as it makes code more complex and we already have `None`. It provides only binding functions for existing `None` value that represents `Nothing`.