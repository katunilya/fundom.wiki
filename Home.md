Welcome to the `pymon` wiki!

`pymon` is aimed on providing simple and extensive set of features for developing systems with complex domain with functional programming.

## `Pipe` and `Future`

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