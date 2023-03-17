## Smart string intro

Smart string is a private `str` subclass documented in
[return types](https://lxml.de/xpathxslt.html#xpath-return-values)
of XPath evaluation result. Directly quoting from lxml documentation:

> XPath string results are 'smart' in that they provide a
> `getparent()` method that knows their origin:
>   - for attribute values, `result.getparent()` returns the Element
>     that carries them. An example is `//foo/@attribute`,
>     where the parent would be a foo Element.
>   - for the `text()` function (as in `//text()`), it returns the
>     Element that contains the text or tail that was returned.

The actual class is named
[`_ElementUnicodeResult`](https://github.com/lxml/lxml/blob/3d4e60f2835e4d85fd357c182656d3eca534f2ff/src/lxml/extensions.pxi#L723-L731)
 in source code. Although for Python 2.x and PyPy this `str` subclass
represents some other concrete classes, we can forget them as far as
type checking is concerned.

## Important notes

Historically the class is named `SmartStr` in annotation package,
which is more user friendly but need to be imported manually for typing.
Being underused, it is decided to break compatibility and revert
to concrete class name instead.

|         Version         |       Class name        |
| ----------------------- | ----------------------- |
| `2023.02.11` or earlier | `SmartStr`              |
| Afterwards              | `_ElementUnicodeResult` |

## How to use

There are 2 occasions where this class is primarily useful. See
further down for examples of both types of usage.

1. `XPath` selection result
2. `HtmlElement.text_content()` result (which uses `XPath` internally)

However this class is almost never used directly in type annotation,
since XPath result is too versatile to be annotated (`str`, `float`,
`bool`, list of them, as well as list of `_Element` and namespace tuples).

Users are therefore expected to narrow down XPath selection
result themselves. First example code below shows how to handle
smart strings in selection result.

## Type specialization

This is new behavior since March 2023. Because `getparent()` method
needs to known original element type, smart string is modified as a
`Generic` class, containing the element type as subscript,
as in `_ElementUnicodeResult[_Element]`.

|         Version         |               Usage               |
| ----------------------- | --------------------------------- |
| `2023.02.11` or earlier | `SmartStr`                        |
| Afterwards              | `_ElementUnicodeResult[_Element]` |

To help in easier usage, [PEP 696](https://peps.python.org/pep-696) is
utilized to set default element type to `lxml.etree._Element`,
in case the subscript is not specified
This feature is not implemented in `mypy` as of writing (version 1.1.1),
so only `pyright` users can enjoy the shorthand:

| Type checker |               Usage               |        Description         |
| ------------ | --------------------------------- | -------------------------- |
| `mypy`       | `_ElementUnicodeResult[_Element]` |                            |
| `pyright`    | `_ElementUnicodeResult`           | `[_Element]` is implied    |
| `pyright`    | `_ElementUnicodeResult[_Element]` | Explicit usage is fine too |

## Examples

### XPath selection result

```python
from lxml import etree

# For pyright
def is_smart_str(s: str) -> TypeGuard[etree._ElementUnicodeResult]:
    return hasattr(s, 'getparent')

# For mypy
def is_smart_str(s: str) -> TypeGuard[etree._ElementUnicodeResult[etree._Element]]:
    return hasattr(s, 'getparent')

tree = etree.parse(<...some html file...>)
expr = '//div/span/text()'

for result in tree.xpath(expr):
    if is_smart_str(result):
        # At this point,
        # result -> _ElementUnicodeResult[_Element],
        # parent -> Optional[_Element]
        parent = result.getparent()
        if parent is not None:
            print(parent.tag)  # 'span'
```

### From HtmlElement

```python
from lxml import html

tree = html.parse('index.html')  # _ElementTree[HtmlElement]
form = tree.getroot().forms[0]  # FormElement
form_content = form.text_content()  # _ElementUnicodeResult[FormElement]
# parent is identified as Optional[FormElement] during type
# check; but in runtime it should be None
parent = form_content.getparent()
