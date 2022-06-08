Pipeline is simple building block that just takes some input and produces some
output which might be of different type and nature. Any common pattern among
pipeline patterns is inherited from general transformation concept.

## Destructuring

Destructuring means reducing amount of data we operate. For example we got
some `User` model, but we might not need all the information related to that
`User` but only contact info.

Thus we destructure data we received and return less data. Destructuring
called so because it actually breaks Pipeline in terms of going back. Data is
lost in this Pipeline after destructing and cannot be restored.

```py
from dataclasses import dataclass

from pymon.pointfree import str_split
from toolz import pipe


@dataclass
class Article:
   title: str
   body: str
   author_id: int

# This function destructures Author object
# It extracts body from object
def take_body(a: Article) -> str:
   return a.body

result = pipe(
   Author(title="War and Peace", body="This is some body of the book...", author_id=234),
   take_body,
   str_split(" "),
)

print(result)  # ["This", "is", "some", "body", "of", "the", "book..."]
```

## Enriching

Enriching means that we add some more data from somewhere else to 
currently processed data.

```py
from toolz import curry

@curry
def set_content(content: bytes, response: dict) -> dict:
   response["content"] = content
   return response

pipe(
   {},
   set_content(b"hello\n"),
)
```

It is often useful to write enriching transformations as higher-order functions (or curry them). Mostly we need object this is actually processed to be the last argument in such function. In Python it is kind of breaking change because we need to write getter/setter functions (destructuring/enriching).

> We can possibly provide some general purpose way of working with such functions

For Python `dict` it might be pretty simple.

```py
def dict_set(key: TKey, value: TValue, dct: dict[TKey, TValue]) -> dict[TKey, TValue]:
   dct[key] = value
   return dct

def dict_get(key: TKey, dct: dict[TKey, TValue]) -> TValue | None:
   return dct.get(key, None)
```

