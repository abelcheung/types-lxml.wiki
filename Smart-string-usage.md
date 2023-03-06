## SmartStr intro

Smart string is a private `str` subclass documented in
[return types](https://lxml.de/xpathxslt.html#xpath-return-values)
of XPath evaluation result. The class is named
[`_ElementUnicodeResult`](https://github.com/lxml/lxml/blob/3d4e60f2835e4d85fd357c182656d3eca534f2ff/src/lxml/extensions.pxi#L723-L731)
in source code. Although for Python 2.x and PyPy this `str` subclass
represents some other concrete classes (`_ElementStringResult` and
`_PyElementUnicodeResult` respectively), we can forget them as far as
type checking is concerned.

## How to use

There are 2 occasions where this `SmartStr` is primarily useful. See
further down for examples of both types of usage.

1. `XPath` selection result
2. `HtmlElement.text_content()` result (which uses `XPath` internally)

## Type specialization

This is new behavior since March 2023. Because `getparent()` method
needs to known original element type, `SmartStr` is modified as a
`Generic` class, containing the element type as subscript,
such as `SmartStr[_Element]`.
(For `2023.02.11` version it's just plain `SmartStr`)

To help migitating incompatibility between non-subscripted and
subscripted type, [PEP 696](https://peps.python.org/pep-696) is
utilized to set default element type to `lxml.etree._Element`.
This feature is not implemented in `mypy` as of writing (version `1.0.1`),
so only pyright users can enjoy backward compatibility.

### XPath selection result

```python
from lxml import etree

# For pyright
def is_smart_str(s: str) -> TypeGuard[etree.SmartStr]:
    return hasattr(s, 'getparent')

# For mypy
def is_smart_str(s: str) -> TypeGuard[etree.SmartStr[etree._Element]]:
    return hasattr(s, 'getparent')

tree = etree.parse(<...some html file...>)
expr = '//div/span/text()'

for result in tree.xpath(expr):
    if is_smart_str(result):
        # At this point, result is identified as SmartStr[_Element],
        # and parent is Optional[_Element]
        parent = result.getparent()
        if parent is not None:
            print(parent.tag)  # 'span'
```

### From HtmlElement

```python
from lxml import html

tree = html.parse('index.html')  # _ElementTree[HtmlElement]
form = tree.getroot().forms[0]  # FormElement
form_content = form.text_content()  # SmartStr[FormElement]
# parent is identified as Optional[FormElement] during type
# check; but in runtime it should be None
parent = form_content.getparent()
