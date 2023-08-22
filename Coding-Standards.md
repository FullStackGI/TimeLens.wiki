# TimeLens Coding Standards

Ensuring code consistency and readability is crucial. Adhering to the following coding standards will make the codebase maintainable and reduce potential issues.

## 1. TypeScript Conventions

### 1.1. Naming Conventions

- **Files:** Use `PascalCase` for filenames. E.g., `MyComponent.tsx`, `Index.ts`.
- **Variables & Functions:** Use `camelCase`.
- **Classes & Interfaces:** Use `PascalCase`.

### 1.2. Types & Annotations

- Always specify types for variables, function parameters, and return types.
- Avoid using the `any` type.
- Use type aliases for simple type definitions and interfaces for complex definitions.

### 1.3. Enums

- Use `PascalCase` for enum names.
- Use `UPPERCASE` for enum members.

## 2. JavaScript & TypeScript Practices

### 2.1. Variables

- Use `const` and `let`. Do not use `var`.
  
### 2.2. Functions

- Prefer arrow functions unless you have a specific reason for a traditional function.

### 2.3. Async/Await

- Use async/await for asynchronous code, and handle exceptions with try/catch.

## 3. MobX Conventions

- Define data properties as `observables`.
- Modify observables only within `actions`.
- Derive state using `computed` properties.
- Utilize MobX `reactions` for side effects.

## 4. Code Formatting & Spacing

- Use 2 spaces for indentation.
- Use a space before the opening brace of a block (`if`, `for`, `function`, etc.) and between operators and operands.

## 5. Comments

- Use JSDoc-style comments for functions, classes, interfaces, and enums.
- Avoid unnecessary comments. Code should be self-documenting when possible.

## 6. Linting & Formatting

- Use ESLint with TypeScript for linting.
- Adopt Prettier for consistent code formatting.

## 7. Miscellaneous

- Handle all exceptions and avoid silent failures.
- Implement clear and meaningful error messages for debugging.

---

Adhering to these standards ensures the project remains manageable, especially as the team grows. Regularly review and update standards to reflect the evolving needs of the project.
