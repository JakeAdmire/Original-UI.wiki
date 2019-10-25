## Your test coverage is getting a little low! How can I help?

With **Original-UI** I strive to maintain code coverage of above 90% at all times, but if I've missed a thing or two I'm happy for the help!

Continue reading to learn some specific rules and syntaxes required for an acceptable pull-request.

## Let's get to it

Each test file is placed into the `src/__tests__/` directory and should be titled after the component it's meant to test. 

Ex. `Icon` & `icon.test.js`

These tests files are split up into `describe` blocks based on the functionality that they are testing, like this:

```javascript
describe('[Parameter] placeholderText', () => {
 
    // TESTS GO HERE

})
```

These `describe` blocks should be populated with `it` blocks that test individual pieces of that functionality:

> NOTICE: See the padding within the `describe` block? This is not accidental, I utilize it for better readability.
```javascript
describe('[Parameter] placeholderText', () => {

    it('should have a default value', () => {
        // SINGLE TEST GOES IN HERE
    })

})
```

Notice the string within the `it` block: `should have a default value`.

There are several different types of tests we can do on a piece of functionality. They're separated into four syntaxes:
- `should [not] have a default value`
  - `not` This is optional depending on the test requirements. Ask yourself if the parameter you're testing has a default value.

- `should give [component] [something] reflecting parameter`
  - `component` Easy. This is just the name of the component you're testing. Icon, TextInput, etc.
  - `something` This is the most vague. It's whatever the parameter gives the component. Could be a className, style, etc.

- `should be called on [component] [action]`
  - `action` This test is used for parameters that provide a function to be called on an action like a click, value change, etc.

- `should throw an error if parameter is [incorrect]`
  - `incorrect` This is just the case in which the error should be thrown. Could be 'not provided' 'wrong type', etc.
