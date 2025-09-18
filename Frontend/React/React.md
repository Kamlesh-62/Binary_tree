## How Virtual DOM works?
The Virtual DOM (VDOM) is a lightweight, in-memory representation of Real DOM used by libraries like React to optimize UI rendering. The representation of a UI is kept in memory and synced with the "real" DOM. It's a step that happens between the render function being called and the displaying of elements on the screen. This entire process is called reconciliation.

1. Initial Render
When a UI component renders for the first time, it returns JSX. React uses this structure to create a Virtual DOM tree, which is a lightweight copy of the actual DOM. This Virtual DOM is then used to build and render the Real DOM in the browser.
2. State or Props Change
When the component's state or props change, React creates a new Virtual DOM reflecting the updated UI. However, it doesn't immediately update the Real DOM; instead, it works in memory to prepare for an efficient update.
3. Diffing Algorithm
React then compares the new Virtual DOM with the previous one using a process called diffing. It determines what has changed between the two versions and identifies the minimal set of updates needed.
4. Reconciliation
Based on the diffing results, React decides which parts of the Real DOM should be updated. It avoids re-rendering the entire DOM and instead updates only the elements that actually changed.
5. Efficient DOM Updates
This entire process—working with the Virtual DOM, diffing, and selective updating—makes the UI rendering much faster and more efficient than manipulating the Real DOM directly.

**\----------------------------------------------------------------------------------------------------------------------------------------------------------------------**

### Why Is It Beneficial? 🧐

- **Improved Performance**: The main advantage is speed. By minimizing direct interaction with the slower real DOM and batching updates, applications feel faster and more responsive, especially complex ones with frequent data changes.

- **Better Developer Experience**: It simplifies the development process. Developers can write code as if they are re-rendering the entire UI on every state change, and the framework handles the optimization behind the scenes. This leads to more declarative and easier-to-maintain code.

- **Platform Agnosticism**: Because the Virtual DOM is an abstraction, it's not tied directly to the browser. This allows libraries like React to be used in different environments, such as building native mobile apps with React Native.

**\----------------------------------------------------------------------------------------------------------------------------------------------------------------------**

## What are the major features of React?

React offers a powerful set of features that have made it one of the most popular JavaScript libraries for building user interfaces:

Core Features:

-   Component-Based Architecture: React applications are built using components - independent, reusable pieces of code that return HTML via a render function. This modular approach enables better code organization, reusability, and maintenance.

-   Virtual DOM: React creates an in-memory data structure cache, computes the resulting differences, and efficiently updates only the changed parts in the browser DOM. This approach significantly improves performance compared to direct DOM manipulation.

-   JSX (JavaScript XML): A syntax extension that allows writing HTML-like code in JavaScript. JSX makes the code more readable and expressive while providing the full power of JavaScript.

-   Unidirectional Data Flow: React follows a one-way data binding model where data flows from parent to child components. This makes the code more predictable and easier to debug.

-   Declarative UI: React allows you to describe what your UI should look like for a given state, and it handles the DOM updates when the underlying data changes.

Advanced Features:

-   React Hooks: Introduced in React 16.8, hooks allow using state and other React features in functional components without writing classes.

-   Context API: Provides a way to share values between components without explicitly passing props through every level of the component tree.

-   Error Boundaries: Components that catch JavaScript errors anywhere in their child component tree and display fallback UI instead of crashing.

-   Server-Side Rendering (SSR): Enables rendering React components on the server before sending HTML to the client, improving performance and SEO.

-   Concurrent Mode: A set of new features (in development) that help React apps stay responsive and gracefully adjust to the user's device capabilities and network speed.

-   React Server Components: A new feature that allows components to be rendered entirely on the server, reducing bundle size and improving performance.

-   Suspense: A feature that lets your components "wait" for something before rendering, supporting code-splitting and data fetching with cleaner code.

These features collectively make React powerful for building everything from small widgets to complex, large-scale web applications.
**\----------------------------------------------------------------------------------------------------------------------------------------------------------------------**

## What is the difference between an Element and a Component?

Element:

-   A React Element is a plain JavaScript object that describes what you want to see on the UI. It represents a DOM node or a component at a specific point in time.

Component:

-   A Component is a function or class that returns an element (or a tree of elements) to describe part of the UI. Components can accept inputs (called props) and manage their own state (in case of class or function components with hooks).

-   Components allow you to split the UI into independent, reusable pieces, each isolated and composable.

-   You can define a component using a function or a class:

In summary:

-   Elements are the smallest building blocks in React---objects that describe what you want to see.
-   Components are functions or classes that return elements and encapsulate logic, structure, and behavior for parts of your UI.
-   

**\----------------------------------------------------------------------------------------------------------------------------------------------------------------------**

## What is state in React?

*State* of a component is an object that holds some information that may change over the lifetime of the component. The important point is whenever the state object changes, the component re-renders. It is always recommended to make our state as simple as possible and minimize the number of stateful components.
**\----------------------------------------------------------------------------------------------------------------------------------------------------------------------**

## What are props in React?

*Props* are inputs to components. They are single values or objects containing a set of values that are passed to components on creation similar to HTML-tag attributes. Here, the data is passed down from a parent component to a child component.

The primary purpose of props in React is to provide following component functionality:

1.  Pass custom data to your component.
2.  Trigger state changes.
3.  Use via `this.props.reactProp` inside component's `render()` method.


**\----------------------------------------------------------------------------------------------------------------------------------------------------------------------**


## What is the difference between state and props?
In React, both state and props are plain JavaScript objects, but they serve different purposes and have distinct behaviors:
### State

-   Definition:\
    State is a data structure that is managed within a component. It represents information that can change over the lifetime of the component.
-   Mutability:\
    State is mutable, meaning it can be changed using the setter function (`setState` in class components or the updater function from `useState` in functional components).
-   Scope:\
    State is local to the component where it is defined. Only that component can modify its own state.
-   Usage:\
    State is typically used for data that needs to change in response to user actions, network responses, or other dynamic events.
-   Re-rendering:\
    Updating the state triggers a re-render of the component and its descendants.

### Props

-   Definition:\
    Props (short for "properties") are inputs to a component, provided by its parent component.
-   Mutability:\
    Props are read-only. A component cannot modify its own props; they are immutable from the component's perspective.
-   Scope:\
    Props are used to pass data and event handlers down the component tree, enabling parent components to configure or communicate with their children.
-   Usage:\
    Props are commonly used to make components reusable and configurable. They allow the same component to be rendered with different data or behavior.
-   Analogy:\
    Think of props as arguments to a function, whereas state is like variables declared inside the function.

**\----------------------------------------------------------------------------------------------------------------------------------------------------------------------**

## What is React Fiber?
React Fiber is the new reconciliation engine in React, introduced in React 16. It’s a complete rewrite of React’s core algorithm(old stack-based algorithm) for rendering and updating the UI. Fiber enhances React’s ability to handle asynchronous rendering, prioritized updates(assign priority to different types of updates), and interruption(ability to pause, abort, or reuse work) of rendering work, enabling smoother and more responsive user interfaces.