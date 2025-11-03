# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

- A technical definition ("According to MDN, a function is...").
- An explanation of the concept with an analogy ("You can think of a function a ...")
- An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
- An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response

According to MDN, "Functions are one of the fundamental building blocks in JavaScript. A function in JavaScript is similar to a procedure—a set of statements that performs a task or calculates a value, but for a procedure to qualify as a function, it should take some input and return an output where there is some obvious relationship between the input and the output. To use a function, you must define it somewhere in the scope from which you wish to call it [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)". 

In simple terms, a function is a block of code that performs a specific task. You can call that function whenever you want to run that block of code again. So instead of rewriting the same code many times, you can just define it once in a function and reuse it whenever needed. You can think of a function like a light switch. The wires and everything needed to make the light work represent the code block you write. Once everything is set up, flipping the switch is like calling the function which makes the light turn on. Without functions, it would be like having to build a new lightbulb and rewire everything every single time you want light.


Check out this example:

```js
// Add your example here
const add = (num) => {
    return num + num
}
add(5)

```
The steps to create the function above start by declaring it using the keyword const and giving the function a name that gives hints as to what it does, like add for an addition function like ours. After declaring it, we use an equal sign (=) to assign the function to the variable we just declared. Next, we add parentheses (), which hold what’s called parameters. Parameters act as placeholders or variables that will receive a value when the function is called. In our example, we have num as the parameter.

After the parameters, we add the arrow (=>), which is where this type of function gets its name because it looks like an arrow. The arrow points to the function block, where we’ll write the code that executes whenever the function is called. We create this block using curly braces {}, which wrap around the code that will run.

Inside those curly braces, we use the JavaScript keyword return, which tells the function to send back the result of the expression we give it. In this case, we return num + num, which adds the parameter value to itself.

After that, the function block ends. To use the function, we call it by writing its name followed by parentheses again—this time with an argument inside. The argument is the actual value being passed into the function. For example, when we call add(5), the parameter num becomes 5, and the function evaluates num + num, returning 10.

And voila! We’ve made a simple arrow function that adds a number to itself whenever it’s called.
