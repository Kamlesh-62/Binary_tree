## What is module?
A module is a self-contained file or a collection of files that groups together related code, such as functions, classes, and variables. It acts as a building block, allowing you to organize your code logically and make it more manageable, reusable, and shareable.

* * * * *

### The Purpose of a Module

Think of a module like a single **LEGO block** 🧱. You can't build a complex castle with one giant, messy piece of plastic. Instead, you use many small, specialized blocks (modules) that connect to form a larger structure.

The main goals of using modules are:

-   **Organization:** They keep related code together, making your project easier to navigate and understand. For example, all user authentication code could live in a `auth.js` module.

-   **Reusability:** You can use the same module in different parts of your application, or even in different projects, without rewriting the code.

-   **Maintainability:** When you need to fix a bug or add a feature, you can often isolate the change to a single module instead of searching through the entire codebase.

-   **Avoiding Name Conflicts:** Modules create a private scope for their code. This means a variable named `user` in one module won't conflict with a variable named `user` in another.
-   
### How Modules Work
A module explicitly exports the parts of its code (like functions or variables) that it wants to make available to other parts of the program. Other files can then import that functionality to use it.

