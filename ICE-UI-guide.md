Explanations of some less obvious features of ICE.

# Highlighting functions

At the top of a trace page is a toolbar:

![Screenshot from 2023-01-04 17-18-40](https://user-images.githubusercontent.com/3627481/210587814-e7c36f79-e74c-4131-a68a-33334d5f6343.png)

1. The dropdown lists all the unique Python functions/methods called in the trace, along with a count of how many times each function was called. Selecting a function *highlights* that function, so its nodes will be shown with a yellow border for emphasis.
2. "Expand" will expand parent nodes as needed to make all nodes of the highlighted function visible. It only expands nodes in addition to whatever's already expanded, it doesn't collapse anything. This can easily lead to an overwhelming state, so the "Collapse all" button is provided as a reset. This is different from simply collapsing the root node, which doesn't collapse any of its children, although of course that isn't immediately obvious.
3. When the "Hide others" toggle is 'on', then nodes which are 'irrelevant' to the highlighted function are hidden, making the highlighted nodes closer together and easier to see. Specifically, only highlighted nodes and their ancestors/descendants remain visible, while other nodes 'on the side' are hidden.

