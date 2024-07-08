# Java Script








### Reviews
* [ECMAScript](http://en.wikipedia.org/wiki/ECMAScript)
* JavaScript Engines
> * [V8](https://en.wikipedia.org/wiki/V8_(JavaScript_engine)) – in Chrome, Opera and Edge.
> * [SpiderMonkey](https://en.wikipedia.org/wiki/SpiderMonkey) – in Firefox.
> * There are other codenames like “Chakra” for IE, “JavaScriptCore”, “Nitro” and “SquirrelFish” for Safari, etc.




# React

## Installation
You can edit it directly or open it in a new tab by pressing the “Fork” button in the upper right corner.

Most pages in the React documentation contain sandboxes like this. Outside of the React documentation, there are many online sandboxes that support React: for example, [CodeSandbox](https://codesandbox.io/s/new), [StackBlitz](https://stackblitz.com/fork/react), or [CodePen.](https://codepen.io/pen?template=QWYVwWN)
Try React locally

To try React locally on your computer, [download this HTML page.](https://gist.githubusercontent.com/gaearon/0275b1e1518599bbeafcde4722e79ed1/raw/db72dcbf3384ee1708c4a07d3be79860db04bff0/example.html) Open it in your editor and in your browser!
Start a new React project

If you want to build an app or a website fully with React, [start a new React project.](https://react.dev/learn/start-a-new-react-project)


## NextJS
**Imperative vs. declarative programming**
In other words, imperative programming is like giving a chef step-by-step instructions on how to make a pizza. Declarative programming is like ordering a pizza without being concerned about the steps it takes to make the pizza. 🍕

[React](https://react.dev/)
is a popular declarative library that you can use build user interfaces.
To use React in your newly created project, load two React scripts from an external website called [unpkg.com](https://unpkg.com/)
   > react is the core React library.
   > react-dom provides DOM-specific methods that enable you to use React with the DOM.

**What is JSX?** 
JSX is a syntax extension for JavaScript that allows you to describe your UI in a familiar HTML-like syntax. The nice thing about JSX is that apart from following [three JSX rules](https://react.dev/learn/writing-markup-with-jsx#the-rules-of-jsx) , you don't need to learn any new symbols or syntax outside of HTML and JavaScript. 
But browsers don't understand JSX out of the box, so you'll need a JavaScript compiler, such as a [Babel](https://babeljs.io/) , to transform your JSX code into regular JavaScript.


**Additional Resources:**
You don't need to know exactly how React updates the UI to start using it, but if you'd like to learn more, here are some additional resources:
* > [UI trees](https://react.dev/learn/preserving-and-resetting-state#the-ui-tree)
* > [Writing markup with JSX](https://react.dev/learn/writing-markup-with-jsx)
* > [react-dom/server](https://react.dev/reference/react-dom/server)
* > sections in the React Documentation.

**Essential JavaScript for React**
While you can learn JavaScript and React at the same time, being familiar with JavaScript can make the process of learning React easier.
In the next sections, you will be introduced to some core concepts of React from a JavaScript perspective. Here's a summary of the JavaScript topics that will be mentioned:
> * [Functions](https://developer.mozilla.org/docs/Web/JavaScript/Guide/Functions)and [Arrow Functions](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Functions/Arrow_functions)
> * [Objects](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object)
> * [Arrays and array methods](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)
> * [Destructuring](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
> * [Template literals](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Template_literals)
> * [Ternary Operators](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/Conditional_Operator)
> * [ES Modules and Import / Export Syntax](https://developer.mozilla.org/docs/Web/JavaScript/Guide/Modules)
While this course does not dive into JavaScript, it's good practice to stay up to date with the latest versions of JavaScript. But if you don't feel proficient in JavaScript yet, don't let this hinder you from starting to build with React!

**React core concepts**
There are three core concepts of React that you'll need to be familiar with to start building React applications. These are:
> * Components:-User interfaces can be broken down into smaller building blocks called components. In React, components are functions that  > > returns UI elements.  
> > **Components Additional Resources:**
> > > * [Your first component](https://react.dev/learn/your-first-component)
> > > * [Importing and exporting components](https://react.dev/learn/importing-and-exporting-components)
> * Props:- Like Regular HTML elements attribute, you can pass pieces of information as properties to React components. These are called props
> > **Props Additional Resources:**
> > > * [Passing props to a component](https://react.dev/learn/passing-props-to-a-component)
> > > * [Rendering lists](https://react.dev/learn/rendering-lists)
> > > * [Conditional rendering](https://react.dev/learn/conditional-rendering)
> * State:-You can use state to store and increment the number of times a user has clicked the "Like" button. In fact, the React hook used to manage state is called: useState()

In the next chapters, we will go through these concepts and provide resources where you can continue learning them. After you're familiar with these concepts, we'll then show you how to install Next.js and use newer React features such as Server and Client Components.

`Note: In React, data flows down the component tree. This is referred to as one-way data flow.`


State and hooks
> React has a set of functions called [hooks](https://react.dev/learn). Hooks allow you to add additional logic such as state to your components. You can think of state as any information in your UI that changes over time, usually triggered by user interaction.
> Two different examples of state: 1. A toggle button that can be selected or unselected. 2. A like button that can be clicked multiple times.


`**Note:** Unlike props which are passed to components as the first function parameter, the state is initiated and stored within a component. You can pass the state information to children components as props, but the logic for updating the state should be kept within the component where state was initially created.`

**Managing state**
> This was only an introduction to state, and there's more you can learn about managing state and data flow in your React applications. To learn more, we recommend you go through the [Adding Interactivity](https://react.dev/learn/adding-interactivity)and [Managing State](https://react.dev/learn/managing-state) sections in the React documentation.
> _Additional Resources:_
> > * [State: A component's memory](https://react.dev/learn/state-a-components-memory)
> > * [Meet your first hook](https://react.dev/learn/state-a-components-memory#meet-your-first-hook)
> > * [Responding to Events](https://react.dev/learn/responding-to-events)

**Additional Reading:**
* [Next.js Routing Fundamentals](https://nextjs.org/docs/app/building-your-application/routing)
* [Defining Routes](https://nextjs.org/docs/app/building-your-application/routing/defining-routes)
* [Pages and Layouts](https://nextjs.org/docs/app/building-your-application/routing/pages-and-layouts)


***
### Server and Client Components
**Summary**

To recap, you learned about the server and client environments and when to use each. You also learned that Next.js uses React Server Components by default to improve performance, and how you can opt into Client Components to smaller parts of your UI interactive.

**Additional Reading**
There's a lot more to learn about Server and Client Components. Here are some additional resources:
> * [Server Components Docs](https://nextjs.org/docs/app/building-your-application/rendering/server-components)
> * [Client Component Docs](https://nextjs.org/docs/app/building-your-application/rendering/client-components)
> * [Composition Patterns](https://nextjs.org/docs/app/building-your-application/rendering/composition-patterns)
> * [The "use client" Directive](https://react.dev/reference/react/use-client)
> * [The "use server" Directive](https://react.dev/reference/react/use-server)

***

Review more detail on invaluable reference of [React Documentation](https://react.dev/) which contains interactive sandboxes to help you practice the topics.
