# Pipeline patterns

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
currently processed data. There are 2 types of enriching:

### Static Enriching

We add some static value to the processed object of pipeline.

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

### Dynamic Enriching

We add some value that is calculated from processed by pipeline object