# LeetCode Animations

Step-by-step animations of Python solutions to LeetCode problems. Watch the data structure change while the matching line of code lights up.

There are 45 animations so far, plus one system design write-up. Each is a single HTML file with nothing to install.

## Getting started

```bash
git clone https://github.com/paputechxyz/leetcode_animation.git
cd leetcode_animation
open index.html        # macOS; on Linux use xdg-open, on Windows use start
```

`index.html` lists every page by technique, with a search box for number, title or technique. You can also open any page directly.

> The problem links below show the HTML source when clicked on GitHub. To run an animation, clone the repo and open the file in a browser.

## What's on each animation page

- **Visual:** the tree, array, grid, graph or linked list at the current step, with a color legend
- **Code:** the full Python solution, with the current line highlighted
- **Explanation:** what the current step does and why, in plain English
- **State:** variables, call stack, queue, hash map or whatever else the algorithm tracks
- **Complexity:** time and space, each with the reason
- **Your own input:** type a test case and run it, or pick a preset on most pages

### Controls

| Action | Button | Key |
|---|---|---|
| Next step | Next ▶ | <kbd>→</kbd> |
| Previous step | ◀ Prev | <kbd>←</kbd> |
| Play or pause | ▶ Play | <kbd>Space</kbd> |
| Back to the start | ⏮ | |
| Jump to any step | Slider | |

Playback speed can be slow, normal or fast.

Some problems have more than one solution. [46](permutations.html), [98](validate-binary-search-tree.html), [108](convert-sorted-array-to-binary-search-tree.html) and [145](binary-tree-postorder-traversal.html) have a tab for each, and 207 has two pages: [BFS](course-schedule.html) and [DFS](course-schedule-dfs.html).

## Problems

★ = not a numbered LeetCode problem

### Binary Tree

| # | Problem | Technique |
|---|---|---|
| 94 | [Binary Tree Inorder Traversal](binary-tree-inorder-traversal.html) | Iterative, stack of the left path |
| 98 | [Validate Binary Search Tree](validate-binary-search-tree.html) | DFS: inorder + prev, or min/max bounds |
| 102 | [Binary Tree Level Order Traversal](binary-tree-level-order-traversal.html) | BFS with a queue |
| 108 | [Convert Sorted Array to Binary Search Tree](convert-sorted-array-to-binary-search-tree.html) | Divide and conquer, recursive or iterative with a stack |
| 112 | [Path Sum](path-sum.html) | DFS, subtracting as we go |
| 145 | [Binary Tree Postorder Traversal](binary-tree-postorder-traversal.html) | Iterative: reversed root → right → left, single stack with last_visited, or (node, children_done) flags |
| 199 | [Binary Tree Right Side View](binary-tree-right-side-view.html) | DFS, right child first |
| 226 | [Invert Binary Tree](invert-binary-tree.html) | Swap, then recurse |
| 257 | [Binary Tree Paths](binary-tree-paths.html) | DFS with backtracking |
| 404 | [Sum of Left Leaves](sum-of-left-leaves.html) | DFS with an is_left flag |
| 783 | [Minimum Distance Between BST Nodes](minimum-distance-between-bst-nodes.html) | In-order DFS |

### Backtracking

| # | Problem | Technique |
|---|---|---|
| 46 | [Permutations](permutations.html) | Backtracking with a used[] array, or in-place swaps |
| 77 | [Combinations](combinations.html) | Backtracking with pruning |

### Two Pointers

| # | Problem | Technique |
|---|---|---|
| 151 | [Reverse Words in a String](reverse-words-in-a-string.html) | Two pointers + deque (appendleft) |
| 202 | [Happy Number](happy-number.html) | Fast & slow pointers (Floyd's cycle detection) |
| 234 | [Palindrome Linked List](palindrome-linked-list.html) | Fast & slow pointers + reverse second half |
| 287 | [Find the Duplicate Number](find-the-duplicate-number.html) | Fast & slow pointers (Floyd's cycle detection) |
| 680 | [Valid Palindrome II](valid-palindrome-ii.html) | Two pointers with one delete |
| 876 | [Middle of the Linked List](middle-of-the-linked-list.html) | Fast & slow pointers |

### Sliding Window

| # | Problem | Technique |
|---|---|---|
| 76 | [Minimum Window Substring](minimum-window-substring.html) | Sliding window with a need counter |
| 219 | [Contains Duplicate II](contains-duplicate-ii.html) | Sliding window with a set |
| 424 | [Longest Repeating Character Replacement](longest-repeating-character-replacement.html) | Sliding window with a count map |

### Binary Search

| # | Problem | Technique |
|---|---|---|
| 35 | [Search Insert Position](search-insert-position.html) | Binary search, return the left pointer when the target is missing |
| 704 | [Binary Search](binary-search.html) | Halve the search range [left, right] |
| ★ | [Floor Index in Version History](floor-index-in-version-history.html) | Binary search for the last version <= target |

### Graph & Grid

| # | Problem | Technique |
|---|---|---|
| 207 | [Course Schedule](course-schedule.html) | Kahn's topological sort (BFS on in-degrees) |
| 207 | [Course Schedule (DFS)](course-schedule-dfs.html) | DFS cycle detection (three-color state) |
| 210 | [Course Schedule II](course-schedule-ii.html) | DFS topological sort (three-color state) |
| 323 | [Number of Connected Components in an Undirected Graph](number-of-connected-components-in-an-undirected-graph.html) | Union-Find |
| 733 | [Flood Fill](flood-fill.html) | DFS on a grid |
| 2192 | [All Ancestors of a Node in a Directed Acyclic Graph](all-ancestors-of-a-node-in-a-directed-acyclic-graph.html) | DFS from every node, in increasing order |

### Heap / Priority Queue

| # | Problem | Technique |
|---|---|---|
| 373 | [Find K Pairs with Smallest Sums](find-k-pairs-with-smallest-sums.html) | One candidate per row, in a min-heap |
| ★ | [Service Dependency Load Balancer](service-dependency-load-balancer.html) | Memoized DFS + min-heap |

### Bits & Math

| # | Problem | Technique |
|---|---|---|
| 67 | [Add Binary](add-binary.html) | Column addition from the right, with a carry |
| 190 | [Reverse Bits](reverse-bits.html) | Pop from the right of n, push onto the right of result |

### Sorting & Counting

| # | Problem | Technique |
|---|---|---|
| 274 | [H-Index](h-index.html) | Sort descending, then grow h |
| ★ | [Insertion Sort](insertion-sort.html) | Shift larger values right, then insert |

### Quickselect & Partition

| # | Problem | Technique |
|---|---|---|
| 215 | [Kth Largest Element in an Array](kth-largest-element-in-an-array.html) | Quickselect (Lomuto partition) |
| ★ | [Quick Sort (in place)](quick-sort-in-place.html) | Lomuto partition, recurse on both sides |

### Dynamic Programming

| # | Problem | Technique |
|---|---|---|
| 198 | [House Robber](house-robber.html) | Bottom-up DP (rob it or skip it) |
| 3840 | [House Robber V](house-robber-v.html) | Rolling DP (same color ⇒ skip a neighbor) |

### Hash Map & Prefix Sum

| # | Problem | Technique |
|---|---|---|
| 560 | [Subarray Sum Equals K](subarray-sum-equals-k.html) | Prefix sum + hash map |

### Stack

| # | Problem | Technique |
|---|---|---|
| 224 | [Basic Calculator](basic-calculator.html) | One pass, stack of (result, sign) for parentheses |
| ★ | [Flatten a Nested List (iterative)](flatten-nested-list-iterative.html) | Iterative stack + reversed() |

### Simulation

| # | Problem | Technique |
|---|---|---|
| 6 | [Zigzag Conversion](zigzag-conversion.html) | Row-by-row simulation (flip direction at the edges) |

### System Design

| # | Problem | Technique |
|---|---|---|
| ★ | [Discord-style Chat on Elixir / Phoenix](system-design/discord-chat-elixir-phoenix.html) | Phoenix Channels + one GenServer per guild |

## How it works

Each page has a JavaScript `simulate()` function that follows the Python solution line by line and saves a snapshot at every meaningful step. `render()` draws one snapshot, and the controls move between them. Steps are generated from the input rather than written by hand, which is why custom inputs work.

## Adding an animation

1. Copy an existing page, such as [`binary-tree-right-side-view.html`](binary-tree-right-side-view.html), to `<problem-slug>.html`.
2. Replace the code, `simulate()`, `render()`, explanation, complexity box and presets.
3. Add an entry to the `PROBLEMS` array in `index.html`. If no technique fits, add one to `GROUPS`.
4. Add a row to the list above.

For a second solution to a problem that's already here, add a tab to the existing page instead of a new file. [`CLAUDE.md`](CLAUDE.md) has the conventions.
