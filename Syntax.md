# Syntax in a Nutshell

| Item | example | notes |
|------|---------|------|
| comment | `# sentence` | Note the space after the hash |
| node name | `#Aristotles_Functional_Argument` | (1) No space after hash. (2) This is the first line of node |
| style | `{{default}}` | Second line of node (TODO: append to first line) |
| vertical list ("stack") item | `- sentence` |  |
| horizontal list ("rack") item | `+ sentence` |  |
| highlight cell | `-* sentence` or `+* sentence` | font colour becomes background colour and vice versa |
| child item | ` - sentence` or ` + sentence` | indent by one space to create a child item (see below for explanation) |

## Notes

1. The title of the table will usually be expressed through a normal highlighted cell at the top of the table.
2. Defining a 'child item' is the hard part of this syntax. Essentially:
  - Children of a stack item share its width.
  - Children of a rack item share its height.
  - One can have multiple levels ('generations') of children (i.e. grandchildren, etc.)
  - If there are several generations, the width/height of the table is shared equally between them.
  - Children items do not need to be of the same 'kind' as their parent i.e.
    - A stack item could have a rack of children, and a rack item could have a stack of children, etc.

# Examples

## Example 1

```
#Aristotles_Functional_Argument
{{default}}
-* Aristotle's Functional Argument
- Step 1
- Step 2
- Step 3
```
produces:
```
Aristotles_Functional_Argument [label = <
<TR><TD>Aristotle's Functional Argument</TD></TR>
<TR><TD>Step 1</TD></TR>
<TR><TD>Step 2</TD></TR>
<TR><TD>Step 3</TD></TR>>, color = blue4, shape = plaintext, style = solid]
```

## Example 2

```
#Varieties_of_Utilitarianism
{{default}}
-* Varieties of Utilitarianism
+ Variety 1
+ Variety 2
+ Variety 3
```
produces:
```
Varieties_of_Utilitarianism [label = <
<TR><TD>Varieties of Utilitarianism</TD></TR>
<TR><TD>Variety 1</TD><TD>Variety 2</TD><TD>Variety 3</TD></TR>>, color = blue4, shape = plaintext, style = solid]
```

## Example 3

```
#Aristotles_Argument_with_Comments 
{{default}}
-* Aristotle's Argument
- Step 1
 - Comment on step 1
- Step 2
 - Comment on step 2
- Step 3
 - Comment on step 3
```
produces:
```
Aristotles_Argument_with_Comments [label = <
<TR><TD>Aristotle's Argument</TD></TR>
<TR><TD>Step 1</TD><TD>Comment on Step 1</TD></TR>
<TR><TD>Step 2</TD><TD>Comment on Step 2</TD></TR>
<TR><TD>Step 3</TD><TD>Comment on Step 3</TD></TR>>, color = blue4, shape = plaintext, style = solid]
```
