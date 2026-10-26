## Yank

| set clipboard=      | v:operator | v:register | v:event.operator | v:event.regname | v:event.visual | mode() | visualmode() |
|---------------------|------------|------------|------------------|-----------------|----------------|--------|--------------|
| autoselect          | y          | "          | y                | (empty)         | false          | n      | (empty)      |
| autoselectplus      | y          | "          | y                | (empty)         | false          | n      | (empty)      |
| unnamed             | y          | *          | y                | (empty)         | false          | n      | (empty)      |
| unnamedplus         | y          | +          | y                | (empty)         | false          | n      | (empty)      |
| unnamedplus,unnamed | y          | +          | y                | (empty)         | false          | n      | (empty)      |
|                     | y          | "          | y                | (empty)         | false          | n      | (empty)      |

## Delete

| set clipboard=      | v:operator | v:register | v:event.operator | v:event.regname | v:event.visual | mode() | visualmode() |
|---------------------|------------|------------|------------------|-----------------|----------------|--------|--------------|
| autoselect          | d          | "          | d                | (empty)         | false          | n      | (empty)      |
| autoselectplus      | d          | "          | d                | (empty)         | false          | n      | (empty)      |
| unnamed             | d          | *          | d                | *               | false          | n      | (empty)      |
| unnamedplus         | d          | +          | d                | +               | false          | n      | (empty)      |
| unnamedplus,unnamed | d          | +          | d                | +               | false          | n      | (empty)      |
|                     | d          | "          | d                | (empty)         | false          | n      | (empty)      |

## Visual yank

| set clipboard=      | v:operator | v:register | v:event.operator | v:event.regname | v:event.visual | mode() | visualmode() |
|---------------------|------------|------------|------------------|-----------------|----------------|--------|--------------|
| autoselect          | y          | "          | y                | (empty)         | true           | n      | V            |
| autoselectplus      | y          | "          | y                | (empty)         | true           | n      | V            |
| unnamed             | y          | *          | y                | (empty)         | true           | n      | V            |
| unnamedplus         | y          | +          | y                | (empty)         | true           | n      | V            |
| unnamedplus,unnamed | y          | +          | y                | (empty)         | true           | n      | V            |
|                     | y          | "          | y                | (empty)         | true           | n      | V            |

## Visual delete

| set clipboard=      | v:operator | v:register | v:event.operator | v:event.regname | v:event.visual | mode() | visualmode() |
|---------------------|------------|------------|------------------|-----------------|----------------|--------|--------------|
| autoselect          | d          | "          | d                | (empty)         | true           | n      | V            |
| autoselectplus      | d          | "          | d                | (empty)         | true           | n      | V            |
| unnamed             | d          | *          | d                | *               | true           | n      | V            |
| unnamedplus         | d          | +          | d                | +               | true           | n      | V            |
| unnamedplus,unnamed | d          | +          | d                | +               | true           | n      | V            |
|                     | d          | "          | d                | (empty)         | true           | n      | V            |

## Visual paste

| set clipboard=      | v:operator | v:register | v:event.operator | v:event.regname | v:event.visual | mode() | visualmode() |
|---------------------|------------|------------|------------------|-----------------|----------------|--------|--------------|
| autoselect          | d          | "          | d                | (empty)         | true           | n      | V            |
| autoselectplus      | d          | "          | d                | (empty)         | true           | n      | V            |
| unnamed             | d          | *          | d                | *               | true           | n      | V            |
| unnamedplus         | d          | +          | d                | +               | true           | n      | V            |
| unnamedplus,unnamed | d          | +          | d                | +               | true           | n      | V            |
|                     | d          | "          | d                | (empty)         | true           | n      | V            |

## Visual mode selection

| set clipboard=      | v:operator | v:register | v:event.operator | v:event.regname | v:event.visual | mode() | visualmode() |
|---------------------|------------|------------|------------------|-----------------|----------------|--------|--------------|
| autoselect          | d          | "          | y                | *               | true           | v      | V            |
| autoselectplus      | d          | "          | y                | +               | true           | v      | v            |
| unnamed             |            |            |                  |                 |                |        |              |
| unnamedplus         |            |            |                  |                 |                |        |              |
| unnamedplus,unnamed |            |            |                  |                 |                |        |              |
| (empty)             |            |            |                  |                 |                |        |              |

## Select mode selection

| set clipboard=      | v:operator | v:register | v:event.operator | v:event.regname | v:event.visual | mode() | visualmode() |
|---------------------|------------|------------|------------------|-----------------|----------------|--------|--------------|
| autoselect          | d          | "          | y                | *               | true           | s      | v            |
| autoselectplus      | d          | "          | y                | +               | true           | s      | v            |
| unnamed             |            |            |                  |                 |                |        |              |
| unnamedplus         |            |            |                  |                 |                |        |              |
| unnamedplus,unnamed |            |            |                  |                 |                |        |              |
| (empty)             |            |            |                  |                 |                |        |              |