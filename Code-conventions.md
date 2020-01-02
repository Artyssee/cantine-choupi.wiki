## About the code conventions

This page contains the code conventions for the project. Conventions not mentioned here are enforced by the linter(s) of the project. If changes are made in the linter(s)please add information to the corresponding section.

<details>
<summary>Jest/Enzyme</summary>

Jest is a testing library that can be used for React as well as JavaScript. Enzyme has also be added to make manipulating and handling the outcome of tests more flexible. Most of the rules have already been defined by Jest but there are some things to keep in mind.

**Only test components**

Keep in mind that the contents on a page may change at any given time. It's better to scope your tests to your component and test if that works. You have, of course, to keep in mind every time that a component runs you have to test it again. Before a branch goes to the development branch all tests(you have interacted with) have to pass. If there are tests failing that you are not responsible for, then discuss it with the person responsible.

**Use static data to test**

Create/use static data to test a component. If you don't have the necessary static data create some in the Jest file to see the expected response. The initial test does not have to be perfect but needs to be updated in the correct way after you are satisfied with the current result so that the next developer can be sure he/she does not mess up your code.
</details>

<details>
<summary>ES6(JavaScript)</summary>

**Try to avoid using `var`**

Do not use the `var` keyword to define variables. Only scope with `let`(mutable) and `const`(immutable). Also, keep them as scoped as possible to avoid unneeded mutations.

**Use JSDoc**

As mentioned on the home page, this project used JSDoc. JSDoc helps to make code more readable and can generate documentation used to developers if used correctly.

**Test every function**

Use JEST to test every function. Scope the test files to the component.

**Don't Repeat Yourself(DRY)**

Don't write duplicate code. Here's an example of how to tackle code efficiently.

</details>

<details>
<summary>JSDoc</summary>

**About JSDoc**

For this project we use JSDoc. JSDoc is a JavaScript documentation API that can generate documentation for your code. For more information on how to use JSDoc see the [official JSDoc website](https://devdocs.io/jsdoc/). Use the JSDoc comments for code blocks only(functions, classes, etc.) and use normal comments for individual lines. Only write comments for the code blocks that are difficult to understand to keep the code clean. Each code block should at least have the following documentation tags.

- The description of the type of parameters you input for the expected output(see aforementioned JSDoc site)
- The `@description` tag to describe what the code block does
- The type of code block(`@function`, `@object` etc.). This is also appliable to const and let.
- Use the `@exports` tag when documenting JavaScript modules that export anything other than the "exports" object or the `module.exports` property.
</details>

<details>
<summary>React</summary>

**About React**

For the React code in the project, we expect you to follow a few conventions not specified in the linter. This is to keep the code clean and precise.

1. Don't use class base components. Use functional components instead. Functional components are the new standard in React. For more information, you can check [the official react hooks documentation ](https://reactjs.org/docs/getting-started.html)

2. Don't make a new component when it's not necessary. Make sure when you make a component it's re-usable and used in different places. There is no point in making components for code only used in one place.

3. Don't Repeat Yourself(DRY). Don't write duplicate code. Here's an example of how to tackle code efficiently.

```JavaScript
const buttons = ['facebook', 'twitter', 'youtube'];

return (
  <div>
    {
      buttons.map( (button) => {
        return (
          <IconButton
            onClick={doStuff( button )}
            iconClass={button}
          />
        );
      } )
    }
  </div>
);
```

4. Name the component after the function to make immediately clear what it does.

5. For the component names, you are expected to use capitals. This is the default standard of React. So an example of a component name is `ExampleComponent`.

6. Don't manipulate the state with React in this project. Always use Redux. This way the state will be managed consistently.

7. Always write tests for your code. The code should be predictable and testable to speed up development. Use JEST for testing. Scope the tests to the component.

8. Files related to the component should be kept in the component folder. Use index.js for the main file. SCSS files related to the component should also be kept in the folder of the component. Other files that are more global are in the src > styles folder.

</details>

<details>
<summary>Redux</summary>

**About Redux**

Redux is pretty opinionated and doesn't require many conventions. We do expect you to keep the actions, reducers, and stores in separate folders but the project has already been set up for that. Keep in mind to make diffrent actions, stores, and reducers for different subjects. If anything changes in the code conventions we mention this in an update.
 
</details>

<details>
<summary>NEXT.js</summary>

This is a placeholder for the code conventions for NEXT.js. The conventions are pretty straightforward and are accessible on [the NEXT.js website](https://nextjs.org/docs).
</details>

<details>
<summary>SASS(SCSS)</summary>

**SCSS conventions**

For SASS(SCSS) the conventions are all pretty much defined in the .stylelintrc file. There are some rules however on how to use the different parts of SASS to optimize the project.

1. Use modules instead of import if not all the contents of a file are to be used.

instead @import `'variables'` do `@use 'variables'`. That way you can choose which variables to use like this `background-color: variables.$primary-color;`

2. Nest no more than 2 levels deep.

Correct example:

```SCSS
.test {
	color: #fff;

	&.todos {
		color: #000;

		&deviant {
			color: #999;
		}
      }
}
```

3. store values like colors used more than once/used over multiple files in a variable

4. Style from mobile-first. That means the media queries will be for tablets, desktop, desktop-large, etc(upwards). If you add a new media-query to the project document the change.

5. Document the code only if it's unclear what is happening. This way the code stays clean.

</details>

## Changelog

For the sake of code quality, we expect you to abide by the rules of the linter that was set up for the project. Alterations to the linter are to be documented from the time this document has been made. Do this by adding to the following table. Write as clearly as possible(Added (Rule), Removed (rule), Changed (rule)).  

| Change  | Reason  | Date     |
|---------|---------|----------|
| Added stylelint rule `scss/at-rule-no-unknown` and disabled the `at-rule-no-unknown` for it to work | This was done to allow for @rules(@mixin, @import) in SCSS to cause linting errors. The stylelint extension says it doesn't recognize the rule but everything works fine. | 2-1-2020  |