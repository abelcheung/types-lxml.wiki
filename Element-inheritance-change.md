## (This is Work in Progress)

Current `lxml Element` and their descendants can be illustrted by following diagram.

- Most prominent element classes from each package are colored in teal.
- `lxml.html` and `lxml.objectify` package are stripped down for simplicity, subelements from these subpackages do not play any important role in the topic discussed here.

![image](https://user-images.githubusercontent.com/83110/220244500-4a7e7eac-e1ca-4424-a309-c419769e5878.png)

One of the biggest surprise for annotation is that, though `_Comment`, `_PI` and `_Entity` are inherited from `_Element`, the HTML counterparts are _not_ true for `HtmlElement` -- they exist independently.

## Notes about diagrams

Currently diagrams are rendered by [PlantUML](https://plantuml.com/). Mermaid, though [officially supported in GitHub Wiki](https://github.blog/changelog/2022-08-09-wikis-now-support-math-and-mermaid-diagrams/), is not chosen because it [does not support namespace / package](https://github.com/mermaid-js/mermaid/issues/1052) yet.

