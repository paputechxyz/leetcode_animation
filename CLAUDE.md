# leetcode_animations

## Multiple solutions for one problem: use tabs, not a second page

When a problem gets a second solution (a different approach to one already animated), put it on the **existing page** behind a tab switcher. Don't create a second `<slug>-something.html` file.

Reference implementations: `validate-binary-search-tree.html` (98) and `binary-tree-postorder-traversal.html` (145). Copy from them.

### Markup and CSS
- Header: `<h1>` names both techniques (`<n>. <Title> — <technique A>, or <technique B>`), and the one-line `<p>` covers both ideas.
- Tabs go inside `<header>`, right under the `<p>`:
  ```html
  <div class="tabs">
    <button class="tab" data-m="A">Solution A · <short technique></button>
    <button class="tab" data-m="B">Solution B · <short technique></button>
  </div>
  ```
- CSS:
  ```css
  .tabs{display:flex;gap:8px;margin-top:10px}
  .tab{font-size:13.5px;padding:7px 14px;border-radius:999px}
  .tab.on{background:var(--ink);color:#fff;border-color:var(--ink)}
  button.tab.on:hover{background:var(--ink)}
  ```
- Any panel content that differs per solution starts as an empty container with an id, filled by `setMode`: `#code`, `#idea`, `#cx` (complexity box), `#legend`, plus `<span id="codeTag">` in the code heading and `<span id="treeNote">` / `#stateTitle` in other headings.

### Script
- Keep per-mode content in objects keyed by mode: `CODES = {A: [...], B: [...]}`, `IDEAS`, `CXS` (the `.cx` rows), `LEGENDS`.
- One global `MODE = 'A'`, alongside `ROOT`, `nodes`, `steps`, `idx`.
- One simulator per solution, `simulateA(root)` / `simulateB(root)`. Each mirrors its own Python line-for-line, and its snapshot `line` numbers refer to its own `CODES[m]`.
- `render()` is shared and branches on `MODE` only where the visuals differ (node coloring, variables panel, result panel, final answer).
- Mode switch and rerun:
  ```js
  function setMode(m) {
    MODE = m;
    document.querySelectorAll('.tab').forEach(b => b.classList.toggle('on', b.dataset.m === m));
    codeEl.innerHTML = CODES[m].map(l => `<div>${l}</div>`).join('');
    document.getElementById('idea').innerHTML = IDEAS[m];
    document.getElementById('cx').innerHTML = CXS[m];
    // ...codeTag, legend, notes...
    run();
  }
  function run() {
    stop();
    steps = MODE === 'A' ? simulateA(ROOT) : simulateB(ROOT);
    document.getElementById('slider').max = steps.length - 1;
    go(0);
  }
  ```
  `load()` parses the input, builds `ROOT`, calls `layout(ROOT)`, then `run()`. Switching tabs keeps the current tree.
- Wire it up with `document.querySelectorAll('.tab').forEach(b => b.onclick = () => setMode(b.dataset.m));` and start with `setMode(location.hash === '#B' ? 'B' : 'A')`, so `<slug>.html#B` deep-links to tab B.

### Complexity
Each tab has its own `CXS[m]` with Time and Space rows, and they must match what each solution really costs (for example, 145 A is O(n) space because of `result[::-1]`, while 145 B is O(h)). The page still has exactly one `<div class="cx" id="cx">`, so `grep -c 'class="cx"'` stays ≥ 1.

### More than two tabs, and "broken" tabs
- Tabs scale past two: add a key to every per-mode object, a simulator, and map them in `run()` (`{A: simulateA, B: simulateB, C: simulateC}[MODE](ROOT)`). Start with `setMode(CODES[location.hash.slice(1)] ? location.hash.slice(1) : 'A')` so any `#<mode>` deep-links.
- A tab can show a **deliberately wrong** version (e.g. 145 tab C: Solution B without `last_visited`). Mark its button `class="tab bad"` (red), label it `✗ Broken <X> · <what's missing>`, and put a `# BUG:` comment on the changed line in its code.
- For a broken version that never terminates, the simulator must not hang: record the loop-controlling state at the top of each iteration (e.g. `curr` + `stack` ids, not the growing `result`). On the first repeat, push a warning step and keep going for one more lap so the duplicates are visible. On the second repeat, push a `final` step with `loop: true` and return. Also keep a hard step cap as a backstop. Show the answer box as "∞ never returns", and use ∞ in its complexity rows.

### index.html
Keep **one** entry per problem. Its `tech` names both approaches, matching the `<h1>` (e.g. `'DFS: inorder + prev, or min/max bounds'`), and its tags cover both.

### Verify
Run every preset through **both** simulators (e.g. extract the script and call `simulateA` / `simulateB` in node), check that both give the expected answer, and click each tab in the browser to confirm the code, explanation, complexity and panels all switch.
