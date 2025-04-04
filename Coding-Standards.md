# ChatHaven Coding Standards

To contribute towards ChatHaven's development, developers should adhere to the following coding principles:

- **Write clear and descriptive names**
- **Prefer readability over cleverness**
- **Use strong typing and avoid `any` or untyped data**
- **Organize code logically**
- **Keep functions small and focused**
- **Prefer immutability and safe defaults**
- **Write code that’s easy to test**

Additionally, here are some more specific guidelines to follow.

## Frontend (Typescript and React)

### Google TypeScript Style Guide (summarized using AI)

#### General Coding Practices
- Use **TypeScript** features instead of plain JavaScript when possible.
- Prefer **immutability**: use `const` by default, only use `let` when reassignment is needed.
- Always include **type annotations** for public APIs.
- Avoid using `any` unless absolutely necessary.

#### Modules & Imports
- Use **ES modules** (`import/export`) instead of `require`.
- Always use **absolute imports** (no `../` if possible).
- Import **only what you need**; avoid importing entire libraries if not required.

#### Types
- Prefer **interfaces** over `type` aliases for object shapes.
- Use **readonly** for immutable properties.
- Use **literal types** (`'on' | 'off'`) instead of `boolean` when more descriptive.
- Avoid union types with many options unless necessary.

#### Control Flow & Logic
- Avoid `null`; prefer `undefined`.
- Use `===` and `!==` always (never `==` or `!=`).
- Always handle the `default` case in a `switch`.

#### Naming Conventions
- **Classes, interfaces, types, and enums**: `PascalCase`
- **Variables, functions, methods, parameters**: `camelCase`
- **Constants**: `UPPER_CASE` only if they are truly constants.
- Prefix **private** properties with `_` only in special cases, not by default.
- Avoid abbreviations—be descriptive.

#### Classes & Functions
- Keep **functions short and focused**.
- Prefer **arrow functions** for short callbacks.
- Use **public/private/protected** keywords explicitly.
- Avoid long inheritance chains; favor composition.

#### Testing & Reliability
- Avoid non-null assertions (`!`) unless you're 100% sure it's safe.
- Use **narrow types** and **strict mode** to reduce bugs.
- Prefer **`as` for type assertions** rather than angle bracket syntax.

#### Style & Formatting
- Use **consistent indentation** (2 or 4 spaces; based on project).
- Always **terminate statements with semicolons**.
- Put a **space after keywords**: `if (...)`, `for (...)`
- Keep **line length under 80 or 100 characters**.

Full style guide available at [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)

### Rules of React
- Components and Hooks must be pure
- React calls Components and Hooks
- Rules of Hooks

More details about these rules at [Rules of React - React](https://react.dev/reference/rules)

## Backend (ASPNET C#)

### Microsoft C# Coding Conventions (summarized using AI)

#### General Coding Practices
- Write **readable and maintainable** code over clever tricks.
- Use **meaningful names** that describe the purpose of variables, methods, and classes.
- Prefer **object and collection initializers** for cleaner code.
- Keep code **consistent** with your team or project's style guide.

#### Naming Conventions
- **Classes, structs, enums, interfaces**: `PascalCase`
- **Methods and properties**: `PascalCase`
- **Local variables and parameters**: `camelCase`
- **Constants**: `PascalCase`
- **Private fields**: `_camelCase` (underscore prefix, optional but common)
- **Interfaces**: Start with `I` (e.g., `IService`)
- Avoid using Hungarian notation (e.g., no `strName`, `iCount`)

#### Types & Type Usage
- Use **implicitly typed local variables** (`var`) when the type is clear from the right side.
- Use **explicit types** when it improves readability.
- Use **nullable types** only when necessary (`int?`, `bool?`, etc.).
- Use **built-in C# types** (`int`, `string`, `bool`) instead of `Int32`, `String`, `Boolean`.

#### Classes & Members
- One class per file, named the same as the file.
- Order class members: **fields**, **constructors**, **properties**, **methods**, **events**, **finalizers**.
- Use **auto-properties** when possible (`public int Age { get; set; }`).
- Favor **expression-bodied members** for simple getters or methods.

#### Code Layout & Structure
- Use **consistent indentation** (typically 4 spaces).
- Place **opening braces on a new line** (`Allman style`).
- Use **blank lines** to organize code into logical sections.
- **Avoid regions** unless wrapping boilerplate code.

#### Readability Tips
- Use **named arguments** for clarity when calling methods with many parameters.
- Prefer **early return** to reduce nesting.
- Use **pattern matching** and **`switch` expressions** for cleaner logic.

#### Formatting
- Add a **space after commas**, semicolons, and keywords like `if`, `for`, `while`.
- Use **single spaces** between keywords and parentheses: `if (condition)`
- Always **add a blank line** between method definitions.
- Keep **lines under 120 characters** if possible.

#### File & Project Organization
- Group related types in the same **namespace**.
- Use **folders** to reflect namespaces and logical structure.
- Keep `using` directives **outside the namespace**, and sort them alphabetically.
- Remove **unused `using` statements**.

Full list of common coding conventions available at [C# identifier naming rules and conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)

