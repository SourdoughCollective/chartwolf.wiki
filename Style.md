To give a node a style, write the style name, enclosed by two curly braces, in its second line:

~~~
#Title
{{default}}
- content
~~~

Styles can be edited in the `../lib/flowchart_keyword_list.rb` file:
- EDGE_KEYS contains styling for 'edges' (graphviz-speak for the lines that connect nodes)
- NODE_KEYS contains styling for 'nodes' (graphviz-speak for the boxes of content)

The following parameters are currently available for nodes:
- color: color of node border (and background color of highlighted cells)
- shape: `plaintext` is advised as it allows for the HTML tables that chartwolf creates. However, if a node does not have subdivisions, the range of graphviz shapes (e.g. `doubleoctagon`) is available.
- style: whether node border is a solid or dashed or dotted line
- penwidth: thickness of node border