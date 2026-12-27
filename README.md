# Robotics Playground

[![Interactive preview](preview.jpg)](https://codewithimanshu.github.io/robotics-playground/)

[Drive the rover](https://codewithimanshu.github.io/robotics-playground/) · [The Build Room](https://codewithimanshu.github.io/codewithimanshu/)

Guide a four-wheel rover from (1, 5) to (5, 0) through a miniature warehouse. The Canvas renderer projects three-dimensional boxes through a rotating orthographic camera. The simulation uses discrete steps rather than physical wheel dynamics.

## Quick start

Open `index.html` offline. Use arrow keys or the on-screen controls. Left and right pivot the rover. Up and down move one tile relative to its heading. Try moving forward twice. The second move should be blocked, leaving the rover at (1, 4). Turn left and compare the three sensor readings.

## Experiment

The orange ray points forward. Teal rays face left and right. Each counts empty grid cells before a wall or the perimeter. Edit the seven strings in `map` to add obstacles. Keep the starting tile and goal open.

<details><summary>One solution</summary>

From reset, use F L F R F F R F F F L F F R F F. F moves forward, L and R turn.

</details>

If the rover stops responding after docking, press Reset. If arrow keys scroll the page, focus the demo or use the buttons. A current browser with JavaScript and Canvas enabled is required.

Himanshu Kumar · [GitHub](https://github.com/codewithimanshu) · [LinkedIn](https://www.linkedin.com/in/codewithimanshu) · [Instagram](https://instagram.com/codewithimanshu)

[X](https://x.com/codewithimanshu)
