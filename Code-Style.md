<!--
  @version v1.0.0
-->

Any JavaScript code contributed to GaGBot should follow, as closely as possible, the following coding standards. Standards for only the most common/key syntax have been defined, so where there isn't a defined standard, use your best judgement to create readable, maintainable and internally consistent code. If you think there's something worth standardising, open an issue to discuss it!

## Comments & Docblocks

All files and structures such as classes and functions should be documented with a JSDoc-style docblock. Each item listed below *must* include the information indicated, at a minimum.

Code within these structures should be documented using either `//` or `/* ... */`, where appropriate. It should, however, be attempted to have the code explain itself, where possible, that comments might be unnecessary.

### Files
```js
/**
 * A description of the file's purpose and what it contains
 *
 * Optional additional details regarding implementation, use, etc.
 * 
 * @author Author Name <github-account@email.xyz>
 * @author Additional Author <email@example.com>
 * @license ISC - For more information, see the LICENSE.md file packaged with this file.
 * @since r20.0.0
 * @version v1.0.0
 */
```

**Notes:**
 - Every contributor who has modified a file should be included with an `author` tag, preferably in order of the magnitude of their contributions to the file.

### Classes
```js
/**
 * A description of the class' purpose
 *
 * Optional additional details regarding implementation, use, etc.
 *
 * @author Author Name <github-account@email.xyz>
 * @since r20.0.0
 */
```

**Notes:**
 - If the class is the only structure in a file, excluding `require`s, the class-level docblock may be omitted. 

### Functions / Methods
```js
/**
 * A description of the method's purpose
 *
 * Optional additional details regarding implementation, use, etc.
 *
 * @author Author Name <github-account@email.xyz>
 * @since r20.0.0
 *
 * @param {type} identifier
 * @param {string} name
 * @returns {type}
 */
```

## Whitespace
 - Leading whitespace should be made with soft-tabs, consisting of 4 spaces.
 - There should be no whitespace between a docblock, excluding those at file-level, and the code it describes.
 - Always include exactly one space either side of an infix operator: `let y = 2 + 5 * (x - 1)`
 - Besides this, whitespace should be used consistently, and in such a way to make code clear.

## Semi-colons
 - Where semi-colons are optional, they must be used.

## Brackets
 - `if` statements with multiple lines, or a single line not on the same line as the condition, must use curly brackets:

```js
// OK
if (condition) return false;

// Good
if (condition) {
    return false;
}

// Bad
if (condition)
    return false;

// Avoid
if (condition) { return false; }
```

 - Curly brackets go on the same line as their statements:

```js
if (condition) {
    // Do something...
} else {
    // Do a different thing...
}
```

## Variable Declarations
 - Variables should be declared `const`, if possible followed by `let`, then `var` if necessary.
 - Variables should never be declared without one of these keywords.