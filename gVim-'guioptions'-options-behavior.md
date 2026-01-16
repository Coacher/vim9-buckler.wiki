|                    | Visual mode selection changes | Select mode selection changes | Modeless selection changes |
|--------------------|-------------------------------|-------------------------------|----------------------------|
| set guioptions=a   | *                             | *                             | *                          |
| set guioptions=A   |                               |                               | *                          |
| set guioptions=P   | +                             | +                             | +                          |
| set guioptions=aA  | *                             | *                             | *                          |
| set guioptions=aP  | *, +                          | *, +                          | +                          |
| set guioptions=AP  | +                             | +                             | +                          |
| set guioptions=aAP | *, +                          | *, +                          | +                          |
| set guioptions=    |                               |                               |                            |

See also: https://github.com/vim/vim/issues/19072

See also: https://github.com/vim/vim/issues/19159

See also: https://github.com/vim/vim/issues/19187