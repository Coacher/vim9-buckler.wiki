|                                   | Yank changes     | Delete changes | Visual paste† changes | Select* changes | DE select* changes | DE copy changes |
|-----------------------------------|------------------|----------------|-----------------------|-----------------|--------------------|-----------------|
| set clipboard=autoselect          | 0, unnamed       | 1, unnamed     | 1, unnamed, *         | *, +            | *                  | *, +            |
| set clipboard=autoselectplus      | 0, unnamed       | 1, unnamed     | 1, unnamed, +         | *, +            | *                  | *, +            |
| set clipboard=unnamed             | 0, unnamed, *    | 1, unnamed, *  | 1, unnamed, *         | *, +            | *                  | *, +            |
| set clipboard=unnamedplus         | 0, unnamed, +    | 1, unnamed, +  | 1, unnamed, +         | *, +            | *                  | *, +            |
| set clipboard=unnamedplus,unnamed | 0, unnamed, *, + | 1, unnamed, +  | 1, unnamed, +         | *, +            | *                  | *, +            |
| set clipboard=                    | 0, unnamed       | 1, unnamed     | 1, unnamed            | *, +            | *                  | *, +            |

†: "visual paste" means pasting over selected text in the Visual mode.

*: "select" means selecting text with mouse, not using the Select mode.