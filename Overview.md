# Program overview

The program contains a code editor and an analysis viewer, on the left and right sides of the window respectively. The code editor displays and enables editing the current code, and the analysis viewer displays the syntactic or semantic analysis of the code in the code editor. The code is only modified from the code editor, or by pasting using the Paste over button.

The top bar has the following buttons:
- **Reset**: Resets the current code to the initial code snippet that Syndiesis displays upon loading.
- **Paste over**: Replaces the current code with the text found on the clipboard. If there is no text on the clipboard, nothing is pasted.
- **GitHub**: Brings you here.
- **Settings**: Enters the settings view.
- **Collapse all**: Collapses all nodes in the analysis tree view.

## Code editor

There is an active blinking caret that indicates the current position of the caret. When the caret moves, a portion of the text is highlighted, which is the deepest analysis tree view node on the position of the cursor. Hovering over other analysis tree view nodes will also change the highlight.

Text can be edited using a plethora of navigation and manipulation operations, as shown in the [[keybinds|Keybinds-and-user-input]] too. Below are quickly listed:
- Select
- Delete
- Cut/copy/paste
- Increase/decrease indentation
- Select (next) word
- Select outer syntax node span
- Go to definition

Syntax colorization can be toggled on or off in the settings via the appropriate options. It is enabled by default.

Diagnostics are shown on the editor in the form of underlines with specific colors. Hidden diagnostics are shown too. Hovering over a span of text underlined with a diagnostic underline will show a popup with the information of the diagnostics that contain the hovered position.

The currently hovered syntax item is highlighted in the editor. A more faded color indicates the difference between the `Span` and `FullSpan` properties of the syntax item. This difference is almost always because of the leading and trailing trivia of the syntax item.

The editor supports changing between the two languages (C# and VB). The language can be automatically detected basde on the current text (opt-in by default). It is also possible to manually change the language, along with the version of the language that is being used.

For the automatic language detection, when the text changes, the text is parsed as both a C# and a VB source. The detected language is the one whose parsed tree has the fewer skipped and missing tokens, with a very simple penalty scoring system:
```
Penalty = Skipped * 1.2 + Missing * 1.1
```
In the case of a tie, C# is chosen.

Every time that the language or its version is changed, the compilation is spun anew. This is because setting syntax trees with a different language version does not affect the inferred language version of the compilation, a limitation by Roslyn. Thankfully this does not impose any large performance issues.

The compilation also includes all the dependencies Syndiesis uses, so most public Roslyn APIs are also included by default.

### Limitations

- Compilation
  - Managing NuGet packages is not supported
  - Only one source is editable at a time
  - Only one language is usable at a time
  - Loading and referring to extra source files is not supported

## Analysis view

The analysis view displays the syntax or semantic analysis of the current source. The nodes are expandable and collapsible. The node's children are lazily loaded on pointer hover or expansion. The tree has four analysis modes, Syntax, Symbols, Operations and Attributes. There is also a Details view showing information about the currently hovered position in the code editor in a focused panel.

### Syntax

The view displays the tree by analyzing all the components of each node, either a syntax node, a syntax token or its trivia and display values, sorted by ascending position in the document (code snippet).

Each syntax tree view node's children are automatically retrieved via reflection, with few filters to avoid repetition or unimportance. The filtered properties that are displayed for `SyntaxNode` are the ones with return types that involve expansion and traversal of the syntax tree. `SyntaxToken` is expanded into its positionally ordered structure including both the token's value and its surrounding trivia. Structured trivia nodes are also expandable with a `GetStructure()` node, containing the node representing the trivia's structure.

### Symbols

The view displays a tree-like structure of the symbols defined from the given source, by displaying the root assembly symbol of the compilation instance for the document. The root will always be an `ISourceAssemblySymbol`, wherefrom all declared symbols are accessible. Their declaring syntax nodes are also tracked, meaning that jumping around the code editor will also hover the respective declared symbol.

The properties that are shown for each publicly consumable symbol interface are hand-picked. The real concrete type of the symbol is not shown.

### Operations

The view displays a tree-like structure of the operations within the given source, through a custom `OperationTree` instance. The root will always be an `OperationTree`, which contains all the symbols that contain operations. The children of the symbol nodes are all the operations declared within the symbol. Symbols are all laid out in the same level, ignoring their nesting.

### Attributes

The view displays a tree-like structure of the attributes within the given source, through a custom `[CSharp/VisualBasic]AttributeTree` instance. The root will always be an `AttributeTree`, which contains all the symbols that are attributed. The children of the symbol nodes are all the attributes that it is assigned. Symbols are all laid out in the same level, ignoring their nesting.

### Details

The Details view displays a list of common properties for the currently hovered node. The currently hovered node is the deepest `SyntaxNode`, including nodes within structured trivia like XML docs and preprocessor directives. Based on that, the currently hovered token and trivia are the ones that are contained within the node and cover the hover span. The hover span is the span of the current selection, or a zero-length span for the current caret position if no text is selected.

The details view serves as a live playground for debugging and inspecting common expressions that are evaluated in Roslyn code, including Roslyn itself. More expressions may be added in the future.

### Node type legend

Each node in the analysis view has a discriminator which denotes the kind of the node, and what information it will display.

**Syntax-related nodes**:
| Discriminator | Meaning |
|---------------|---------|
| `C#` | `CSharpSyntaxTree` |
| `VB` | `VisualBasicSyntaxTree` |
| `N` | `SyntaxNode` |
| `T` | `SyntaxToken` |
| `SL` | `[Separated]SyntaxList` |
| `TL` | `SyntaxTokenList` |
| `D` | Display value |
| `VL` | Trivia list |
| `&` | Syntax reference |
| `..` | Text span |

**Trivia**:
| Discriminator | Meaning |
|---------------|---------|
| `_` | Whitespace |
| `\n` | End of line |
| `/*` | Comment |
| `#` | Preprocessor directive |
| `~` | Disabled text (inactive text due to conditional preprocessor directives) |

**Symbols**:
| Discriminator | Meaning |
|---------------|---------|
| `S` | `ISymbol` |
| `SC` | `IReadOnlyList<ISymbol>` |
| `P` | `SymbolDisplayPart` or a collection of it |
| `A` | `AttributeData` |
| `AL` | `IReadOnlyList<AttributeData>` |
| `TC` | `TypedConstant` |

**Operations**:
| Discriminator | Meaning |
|---------------|---------|
| `O` | `IOperation` |
| `OL` | `IReadOnlyList<IOperation>` |
| `OT` | `Syndiesis.Core.OperationTree` |

**Attributes**:
| Discriminator | Meaning |
|---------------|---------|
| `A` | `AttributeData` |
| `AV` | `Syndiesis.Core.AttributeTree.AttributeDataView` |
| `AT` | `Syndiesis.Core.[CSharp/VisualBasic]AttributeTree` |

**Details**:
| Discriminator | Meaning |
|---------------|---------|
| `CL` | `ChildSyntaxList` |
| `SI` | `SymbolInfo` |
| `TI` | `TypeInfo` |
| `PI` | `PreprocessingSymbolInfo` |
| `(T)` | `Conversion` |

**Common type discriminators**:
| Discriminator | Meaning |
|---------------|---------|
| `.` | General value |
| `X` | Member throws exception upon accessing |

## Customization

All colors, except for the app's theme colors, are customizable in the settings file (named `appsettings.json`). The colors are mainly formatted in the form `#AARRGGBB`. Additional formats may be supported, as `Avalonia.Media.Color` permits.
