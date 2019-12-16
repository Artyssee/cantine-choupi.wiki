This page contains the code conventions for the project. Conventions not mentioned here are enforced by the linter(s) of the project. If changes are made in the linter(s)please add information to the corresponding section.

<details>
<summary>ES6</summary>

**Try to avoid using `var`**

Do not use the `var` keyword to define variables. Only scope with `let`(mutable) and `const`(immutable). Also, keep them as scoped as possible to avoid unneeded mutations.

**Use JSDoc**

As mentioned on the home page, this project used JSDoc. JSDoc helps to make code more readable and can generate documentation used to developers if used correctly.
</details>

<details>
<summary>JSDoc</summary>

**About JSDoc**

For this project we use JSDoc. JSDoc is a JavaScript documentation API that can generate documentation for your code. For more information on how to use JSDoc see the [official JSDoc website](https://devdocs.io/jsdoc/). Use the JSDoc comments for code blocks only(functions, classes, etc.) and use normal comments for individual lines. Each code block should at least have the following documentation tags.

- The description of the type of parameters you input for the expected output(see aforementioned JSDoc site)
- The `@description` tag to describe what the code block does
- The type of code block(`@function`, `@object` etc.). This is also appliable to const and let.
- Use the `@exports` tag when documenting JavaScript modules that export anything other than the "exports" object or the `module.exports` property.
</details>

<details>
<summary>React</summary>
</details>

<details>
<summary>Redux</summary>
</details>

<details>
<summary>SASS(SCSS)</summary>
</details>