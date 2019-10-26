## Everything in Original-UI is a component

And every component takes different parameters that make it customizable. For example:

```javascript
// This is a TextInput component. It's used to easily create login forms, search bars, etc.
<TextInput 

    // In this instance 'placeholderText' is a parameter that we're using to customize TextInput.
    placeholderText='Start typing to search...' 

    // Getting slightly more complex, the 'leftIcon' parameter takes another component, Icon, as its value.
    // The Icon component has its own parameters. Such as the 'iconName' parameter.
    // Here the value 'search' will tell Icon to display a search icon
    leftIcon={ <Icon iconName='search'/> }
/>
```
That extremely simple code creates this elegant result:
![search bar](https://user-images.githubusercontent.com/44077214/67436267-38a41180-f5ab-11e9-9833-d92283c10bfa.png)

---

On this page you'll find an alphabetized list of all the components that you receive as part of **Original-UI** along with a small preview of what that component has to offer.

Each component preview will also direct you to its own unique page with its description, examples, previews, and parameters all in one convenient location.

## [Icon](https://github.com/JakeAdmire/Original-UI/wiki/Icon#need-a-quick-and-painless-icon-easy)
The **Icon** component utilizes [Font Awesome](https://fontawesome.com) to create super simple, rounded Icons like this:
![icon example](https://user-images.githubusercontent.com/44077214/67168473-22574500-f362-11e9-8c02-961901f03072.png)

## [TextInput](https://github.com/JakeAdmire/Original-UI/wiki/TextInput#need-to-make-a-textinput-of-some-kind)
The **TextInput** component is extremely customizable. It can be a simple input, or be an important piece of a complicated survey form. This is what it might look like as a password input:
![example textinput](https://user-images.githubusercontent.com/44077214/67174278-b931fa80-f37e-11e9-8e9c-fe374a3642cb.png)

--- 

More components are always in the works for **Original-UI**, keep checking back periodically to see what's new!