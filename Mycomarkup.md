A concept of a new markup language for MycorrhizaWiki. This document is not up-to-date, it's more like an insight to the future. The actual list of implemented mycomarkup features is available on hypha `mycomarkup` in metarrhiza. You can view [its source](https://github.com/bouncepaw/metarrhiza/blob/master/mycomarkup.myco).

## Goals
* Unambiguous, sensible syntax
* Be a superset of gemtext

## Pragmas
**Note:** I do not plan to implement pragmas immediately. Just know that they'll be implemented someday. They are not crucial.

Mycodocuments may begin with pragmas. A pragma follows this grammar:
```
<pragma> ::= "@" <pragma name> LWS+ <pragma value> ["\r"] "\n"
```

Here are possible pragmas and their values:
* **lang**: _any language id_. Sets root `<html>`'s `lang` attribute. Used to indicate what language the document is written in. Default: `en`.
* **format**: _myco_ or other implemented markup ids. Sets the set of rules for the body of the document. Default: `myco`.
* **redirect**: _any hypha name_. Tells the engine that the user should be redirected to the named hypha with a visible notice.
* **source**: _hypha or url_. Tells the engine that the body of this hypha should be ignored, and contents of a document located on the hypha or url shall be used instead. This is part of the far future mycorrhiza functionality.

## Body

### Headings
There are 6 levels of headings, like in Markdown but you must use a space after octothorps.
```
# heading 1
## heading 2
### heading 3
#### heading 4
##### heading 5
###### heading 6
```

### Unordered lists
Use bullets `*` to indicate nesting level. You must use a space after bullets.
```
* List element A
* List element B
** List element BA
*** List element BAA
**** It can nest indefinetely
*** List element BAB.

 This line started with a whitespace. It means it is part of the previous list element (BAB, in this case).
```

### Numbered lists
Choose one
#### Design 1
The same as unordered, but prepend or append the bullets with numbers.
```
0* Prepended numbers are used for auto-indexing of lists.
7* You can use any numbers on the left.
**4 But if you need to set an exact index, write the number on the right.
**5 There can't be any spaces between numbers and bullets.

 As with unordered lists, next paragraphs that start with a whitespace end up being a part of the list.

 **NB.** These asterisks are not list bullets.
```
#### Design 2
The same as unordered, but write a dot after the asterisks.
```
*. Such dotted bullets have auto-indexing. So, this is entry 1.
*. This is entry 2.
**. This is entry 2.1.
*3. If you need an exact index, just write it before the dot.
```

### Paragraphs
```
This is the first paragraph. Each paragraph
may span consecutive lines in the source code.

This is the second paragraph.
This is also part of the second paragraph.

You can force the parser to break paragraph by inserting \\ at end of line\\
like this. This is still the same paragraph, but there is a forced line break.
If mycomarkup is converted into HTML, it is done with <br/>.
```

**Option:** what if a single backslash is used to force line break?

Paragraphs can contain any number of inline elements:

#### Links
```
This is a [[link]] to hypha named link.

This is a [[link|to the same hypha, but it's displayed without the word link]].
```

#### Text decorations
```
There are //italic//, **bold**, `monospace`, ^superscript^, ,,subscript,, , !!highlight!! styles available. They have to start and end in the same paragraph. There can't be a space after the opening tag. Tags can be nested: !!**like** `that`!!.
```

### Rocket links
These are special links that should be displayed somewhat different. Other than that, they are the same.
```
=> hypha
=> http://example.org
=> hypha Display text
```

### Code blocks
They are the same as in markdown.

`````markdown
```lang
```
Use more quotes to escape quotes:
````lang
```
````
`````

### Blockquotes
```
>The space after the greater-than is optional.
>This is the same paragraph.
>
>> Full mycomarkup is available here.
>> ### headings are available, for example
>> => rocket_links Rocket links!
> > You can have any number of spaces between the greater-thans.
```

### Transclusion
```
This will insert contents of `hypha` in article when rendered:
<= hypha

Specify range:
<= hypha : ..p3
```

### Image galleries
```
Display just one image:
img {
images/image1
}

Display three images:
img {
images/image1
images/image2
http://example.org/cat.png
}

Specify width and height:
img {
a 300
b 400x500
c x300
d 70%
}

Set captions to the images:
img {
images/image1 { This is an image of a crocodile. }
images/image2 { Captions can contain all inline //tags//. }
http://example.org/cat.png {
Several paragraphs can be in one caption.

But only paragraphs!
}}
```

### Infoboxes
```
info Title {
img { Serious_cat.webp }
Paragraphs with inline formatting can be included here with no problem but lines containing unescaped vertical bar will end up looking somewhat like a table:

name | Serious cat
affliance | Serious inc.
}
```

### Tables
Start cells with either exclamation mark (for heading cells) or vertical bars (for regular cells). If you put several of them, the cell will span several columns (colspan).
```
table {
! City      ! Country
| Moscow | Russia
| Talliinn | Estonia
|| New Zealand
}
```

If a cell starts with a curly brace (minus the whitespace), you can have multi-line cells. The row continues after the closing curly brace.
```
table {
| 1:1 | 1:2 | 1:3
| 2:1 | { 2:2

This is still 2:2. } | 2:3
}
```

### Spoilers and collapsibles
```
spoiler {
This tag is collapsed until clicked on.

Usually used to hide unnecessary data or spoilers.
}

collapse {
This spoiler is open by default
}

spoiler Title {
Override default spoiler text
}

collapse Title {
Analogously. 
}
```

### Message blocks
Useful for conversations.
```
msg { What do you think of this new feature? }
msg { This is so cool and unique! No other wiki markup has it! }
```

You can put a hypha name before the opening curly brace, it'll end up looking as sender's name in messenger apps. By clicking on it, you can follow the link.
```
msg user/Alice { Don't you think this syntax is kinda ad-hoc? }
msg user/Bob { It is. }
```
```