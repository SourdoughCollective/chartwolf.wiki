# Syntax in a Nutshell

| Item | example | notes |
|------|---------|------|
| Comment | `# sentence` | Note the space after the hash |
| Node name | `#Aristotles_Functional_Argument` | (1) No space after the hash. (2) This is the first line of the node |
| Table style | `{{default}}` | Second line of node (TODO: alternatively, append to first line) |
| Vertical list ("stack") item | `- sentence` |  |
| Horizontal list ("rack") item | `+ sentence` |  |
| Highlight item | `-* sentence` or `+* sentence` | (1) Font colour becomes background colour and vice versa. (2) Usually used for title cells |
| Child item | ` - sentence` or ` + sentence` | Indent by one space to create a child item (see below for explanation) |

## Notes

1. The title of the table will usually be expressed through a normal highlighted cell at the top of the table.
2. Defining a 'child item' is the hard part of this syntax. Essentially:
  - The child of a stack item is of equal width to its parent.
  - The child of a rack item is of equal height to its parent.
  - An item can have multiple children -- these will divide the relevant dimension equally amongst themselves (children of stack share width, children of rack share height).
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
<TABLE ALIGN="LEFT" BORDER="3" CELLBORDER="1" CELLSPACING="0" CELLPADDING="4" STYLE="ROUNDED" COLOR="BLUE4">
<TR><TD BGCOLOR="BLUE4"><FONT COLOR="WHITE">Aristotle's Functional Argument</FONT></TD></TR>
<TR><TD>Step 1</TD></TR>
<TR><TD>Step 2</TD></TR>
<TR><TD>Step 3</TD></TR>
</TABLE>>, shape = plaintext]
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
<TABLE ALIGN="LEFT" BORDER="3" CELLBORDER="1" CELLSPACING="0" CELLPADDING="4" STYLE="ROUNDED" COLOR="BLUE4">
<TR><TD BGCOLOR="BLUE4"><FONT COLOR="WHITE">Varieties of Utilitarianism</FONT></TD></TR>
<TR><TD>Variety 1</TD><TD>Variety 2</TD><TD>Variety 3</TD></TR>
</TABLE>>, shape = plaintext]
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
<TABLE ALIGN="LEFT" BORDER="3" CELLBORDER="1" CELLSPACING="0" CELLPADDING="4" STYLE="ROUNDED" COLOR="BLUE4">
<TR><TD BGCOLOR="BLUE4"><FONT COLOR="WHITE">Aristotle's Argument</FONT></TD></TR>
<TR><TD>Step 1</TD><TD>Comment on Step 1</TD></TR>
<TR><TD>Step 2</TD><TD>Comment on Step 2</TD></TR>
<TR><TD>Step 3</TD><TD>Comment on Step 3</TD></TR>
</TABLE>>, shape = plaintext]
```
