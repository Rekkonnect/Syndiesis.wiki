### Node type legend

Each node in the syntax view has a discriminator which denotes the kind of the node, and what it 

The standard ones are:
| Discriminator | Meaning |
|---------------|---------|
|      `N`      | `SyntaxNode` |
|      `N`      | `SyntaxNode` |
|      `N`      | `SyntaxNode` |
- `N` - `SyntaxNode`
- `T` - `SyntaxToken`
- `SL` - `[Separated]SyntaxList`
- `TL` - `SyntaxTokenList`
- `D` - Display value

- `_` - Whitespace trivia
- `\n` - End of line trivia
- `/*` - Comment trivia
- `#` - Preprocessor directive trivia
- `~` - Disabled text (text that is not active due to conditional preprocessor directives)
