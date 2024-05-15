# Program overview

The program contains a code editor and a syntax tree viewer, on the left and right sides of the window respectively. The code editor displays and enables editing the current code, and the syntax tree viewer displays the syntactic analysis of the code in the code editor. The code is only modified from the code editor, or by pasting using the Paste over button.

The top bar has the following buttons:
- **Reset**: Resets the current code to the initial code snippet that Syndiesis displays upon loading.
- **Paste over**: Replaces the current code with the text found on the clipboard. If there is no text on the clipboard, nothing is pasted.
- **Settings**: Enters the settings view.
- **Collapse all**: Collapses all nodes in the syntax tree view.
- **Expand all**: This button is hidden behind a setting due to intense memory consumption and lag. You can use this for system benchmarking purposes, I guess.

## Code editor

There is an active blinking cursor that indicates the current position of the cursor. When the cursor moves, a portion of the text is highlighted, which is the deepest syntax tree view node on the position of the cursor. Hovering over other syntax tree view nodes will also change the highlight.

Text can be edited using a plethora of navigation and manipulation operations, as shown in the [[keybinds|Keybinds-and-user-input]] too. Below are quickly listed:
- Select
- Delete
- Cut/copy/paste
- Increase/decrease indentation
- Select (next) word
- Select outer syntax node span

### Limitations

The code editor has the following limitations or oversights:
- Scripts that are easily supported in monospace in Fira Code are supported (more complicated scripts like Japanese, Chinese, etc. are not tested)
- Zooming is not implemented
- Tab display is fuzzy, this is planned to be fixed

## Syntax tree view

The syntax tree view displays the syntax analysis of the current source. The view displays the tree by analyzing all the components of each node, either a syntax node, a syntax token or its trivia and display values, sorted by ascending position in the document (code snippet). The nodes are expandable and collapsible. The node's children are lazily loaded on pointer hover or expansion.

Each syntax tree view node's children are automatically retrieved via reflection, with few filters to avoid repetition or unimportance. The filtered properties that are displayed for `SyntaxNode` are the ones with return types that involve expansion and traversal of the syntax tree. `SyntaxToken` is expanded into its positionally ordered structure including both the token's value and its surrounding trivia. Structured trivia nodes are also expandable with a `GetStructure()` node, containing the node representing the trivia's structure.

### Node type legend

Each node in the syntax view has a discriminator which denotes the kind of the node, and what information it will display.

The standard ones are:
| Discriminator | Meaning |
|---------------|---------|
| `N` | `SyntaxNode` |
| `T` | `SyntaxToken` |
| `SL` | `[Separated]SyntaxList` |
| `TL` | `SyntaxTokenList` |
| `D` | Display value |

Trivia is displayed like this:
| Discriminator | Meaning |
|---------------|---------|
| `_` | Whitespace |
| `\n` | End of line |
| `/*` | Comment |
| `#` | Preprocessor directive |
| `~` | Disabled text (inactive text due to conditional preprocessor directives) |
