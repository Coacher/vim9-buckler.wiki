## Visual mode selection

| set guioptions= | v:operator | v:register | v:event.operator | v:event.regname | v:event.visual | mode() | visualmode() |
|-----------------|------------|------------|------------------|-----------------|----------------|--------|--------------|
| a               | (empty)    | "          | y                | *               | true           | v      | (empty)      |
| A               |            |            |                  |                 |                |        |              |
| P               | (empty)    | "          | y                | +               | true           | v      | v            |
| aA              | (empty)    | "          | y                | *               | true           | v      | v            |
| aP              | (empty)    | "          | y                | +               | true           | v      | v            |
| AP              | (empty)    | "          | y                | +               | true           | v      | v            |
| aAP             | (empty)    | "          | y                | +               | true           | v      | v            |
| (empty)         |            |            |                  |                 |                |        |              |

## Select mode selection

| set guioptions= | v:operator | v:register | v:event.operator | v:event.regname | v:event.visual | mode() | visualmode() |
|-----------------|------------|------------|------------------|-----------------|----------------|--------|--------------|
| a               | (empty)    | "          | y                | *               | true           | s      | v            |
| A               |            |            |                  |                 |                |        |              |
| P               | (empty)    | "          | y                | +               | true           | s      | v            |
| aA              | (empty)    | "          | y                | *               | true           | s      | v            |
| aP              | (empty)    | "          | y                | +               | true           | s      | v            |
| AP              | (empty)    | "          | y                | +               | true           | s      | v            |
| aAP             | (empty)    | "          | y                | +               | true           | s      | v            |
| (empty)         |            |            |                  |                 |                |        |              |

## Modeless selection

| set guioptions= | v:operator | v:register | v:event.operator | v:event.regname | v:event.visual | mode() | visualmode() |
|-----------------|------------|------------|------------------|-----------------|----------------|--------|--------------|
| a               |            |            |                  |                 |                |        |              |
| A               |            |            |                  |                 |                |        |              |
| P               |            |            |                  |                 |                |        |              |
| aA              |            |            |                  |                 |                |        |              |
| aP              |            |            |                  |                 |                |        |              |
| AP              |            |            |                  |                 |                |        |              |
| aAP             |            |            |                  |                 |                |        |              |
| (empty)         |            |            |                  |                 |                |        |              |