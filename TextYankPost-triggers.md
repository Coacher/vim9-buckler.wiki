## Vim operations

|                    | v:operator | v:register | v:event.operator | v:event.regname |
|--------------------|------------|------------|------------------|-----------------|
| Yank*              | y          | "/*/+      | y                | (empty)         |
| Delete*            | d          | "/*/+      | d                | (empty)/*/+     |
| Visual paste†*     | d          | "/*/+      | d                | (empty)/*/+     |

†: "visual paste" means pasting over selected text in the Visual mode.

*: results are provided for `clipboard=/clipboard=unnamed/clipboard=unnamedplus` respectively

Note: results for `clipboard=unnamedplus,unnamed` are identical to `clipboard=unnamedplus`

## gVim selections

|                | v:event.operator | v:event.regname |
|----------------|------------------|-----------------|
| guioptions=a   | y                | *               |
| guioptions=aA  | y                | *               |
| guioptions=P   | y                | +               |
| guioptions=AP  | y                | +               |
| guioptions=aP  | y                | * AND +         |
| guioptions=aAP | y                | * AND +         |

Note: `v:operator` shows the previous operator or empty, not related to the event

Note: `v:register` changes with `clipboard=/clipboard=unnamed/clipboard=unnamedplus`, not related to the event 

Note: modeless selection never triggers TextYankPost