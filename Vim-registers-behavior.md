## Yank

| set clipboard=      | no register           | ""              | "*              | "+              |
|---------------------|-----------------------|-----------------|-----------------|-----------------|
| autoselect          | 0, unnamed -> 0       | 0, unnamed -> 0 | unnamed -> *, * | unnamed -> +, + |
| autoselectplus      | 0, unnamed -> 0       | 0, unnamed -> 0 | unnamed -> *, * | unnamed -> +, + |
| unnamed             | 0, unnamed -> 0, *    | 0, unnamed -> 0 | unnamed -> *, * | unnamed -> +, + |
| unnamedplus         | 0, unnamed -> 0, +    | 0, unnamed -> 0 | unnamed -> *, * | unnamed -> +, + |
| unnamedplus,unnamed | 0, unnamed -> 0, *, + | 0, unnamed -> 0 | unnamed -> *, * | unnamed -> +, + |
|                     | 0, unnamed -> 0       | 0, unnamed -> 0 | unnamed -> *, * | unnamed -> +, + |

## Delete

| set clipboard=      | no register        | ""                 | "*                 | "+                 |
|---------------------|--------------------|--------------------|--------------------|--------------------|
| autoselect          | 1, unnamed -> 1    | 0, 1, unnamed -> 1 | 1, unnamed -> 1, * | 1, unnamed -> 1, + |
| autoselectplus      | 1, unnamed -> 1    | 0, 1, unnamed -> 1 | 1, unnamed -> 1, * | 1, unnamed -> 1, + |
| unnamed             | 1, unnamed -> 1, * | 0, 1, unnamed -> 1 | 1, unnamed -> 1, * | 1, unnamed -> 1, + |
| unnamedplus         | 1, unnamed -> 1, + | 0, 1, unnamed -> 1 | 1, unnamed -> 1, * | 1, unnamed -> 1, + |
| unnamedplus,unnamed | 1, unnamed -> 1, + | 0, 1, unnamed -> 1 | 1, unnamed -> 1, * | 1, unnamed -> 1, + |
|                     | 1, unnamed -> 1    | 0, 1, unnamed -> 1 | 1, unnamed -> 1, * | 1, unnamed -> 1, + |

## Visual paste

| set clipboard=      | no register        | ""                 | "*                 | "+                 |
|---------------------|--------------------|--------------------|--------------------|--------------------|
| autoselect          | 1, unnamed -> 1, * | 1, unnamed -> 1, * | 1, unnamed -> 1, * | 1, unnamed -> 1, * |
| autoselectplus      | 1, unnamed -> 1, + | 1, unnamed -> 1, + | 1, unnamed -> 1, + | 1, unnamed -> 1, + |
| unnamed             | 1, unnamed -> 1, * | 1, unnamed -> 1, * | 1, unnamed -> 1, * | 1, unnamed -> 1, * |
| unnamedplus         | 1, unnamed -> 1, + | 1, unnamed -> 1, + | 1, unnamed -> 1, + | 1, unnamed -> 1, + |
| unnamedplus,unnamed | 1, unnamed -> 1, + | 1, unnamed -> 1, + | 1, unnamed -> 1, + | 1, unnamed -> 1, + |
|                     | 1, unnamed -> 1    | 1, unnamed -> 1    | 1, unnamed -> 1    | 1, unnamed -> 1    |