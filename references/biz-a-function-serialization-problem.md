# Biz-A Function Serialization Problem

## Problem signal

A form works when loaded with `require(...)` but fails after upload with
`Unexpected token '{'` or `await is only valid in async functions and the top level bodies of modules`
while restoring a handler from `window.Function`. A shared library can block
several pages that load it through `useLibrary`.

## Runtime behavior

The Biz-A CLI `prepareScript` observed in Spiritia splits a function at the
first `{` to extract its parameter list and body. An object destructuring
parameter places a brace before the body. The browser template serializer
observed in the same task reads parameters from the declaration line.
The browser restores both formats with `Function(params, body)`.

In the Missi Idea reproduction with Biz-A CLI `2.3.81-15528`, rebuilding
an exported `async function` left its body in a plain function. A top-level
`await` in that body made the library fail to load. A plain exported function
that returns a Promise chain passed reconstruction and the handler tests.

## Handler shape

Keep the parameter list on the same line as the function declaration and use
simple parameter names. Destructure option objects inside the body. This also
applies to helpers in a shared library loaded by a form, list, or dialog.

```javascript
buildDialog: function (options) {
    const { caption, fields } = options;
    return {
        caption,
        fields,
    };
},
```

For JavaScript that needs to wait for data, return the Promise chain with
`.then()` and `.catch()`. Keep rejected operations on the same error path and
test early exits such as a declined confirmation. Rebuild exported functions
in the regression test with `Function(params, body)` and run the handler that
loads the screen through the reconstructed library. For browser serialization,
verify that the declaration line yields the full parameter list. Follow the
[published library contract](../../_agent-guide/02-client-libs-and-effects.md).

[Employee and Maintenance regressions](../../Spiritia/v2/tests/employeeMaintenance.test.js)
[Purchase Request handler tests](../../Missi%20Idea/biz-a-domain/src/miprocurementlib/test/prlib.test.js)
