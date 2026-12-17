# Round Tower Planner

[Open the printable planner](https://real-tarun.github.io/round-tower-planner/)

Build a hollow tower with a single centered entrance. Choose an odd diameter from 7 to 31 blocks and a wall height from 2 to 64 layers. The planner runs in the browser with no install, analytics or external libraries. Download index.html and open it locally for offline use.

## A 13-block starter tower

Face north. Mark a center block and count six steps in each direction. The center marker is temporary. Read this plan from north to south. Each # is a wall block and each dot is empty. D marks the entrance.

    ....##D##....
    ..##.....##..
    .#.........#.
    .#.........#.
    #...........#
    #...........#
    #...........#
    #...........#
    #...........#
    .#.........#.
    .#.........#.
    ..##.....##..
    ....#####....

Leave D empty in layers 1 and 2. Place a wall block there in layers 3 through 10.

| Wall section | Blocks |
| --- | ---: |
| Two layers with a doorway | 2 × 35 = 70 |
| Eight complete rings | 8 × 36 = 288 |
| Total | 358 |
| Inventory for blocks stacking to 64 | 5 stacks + 38 |

For a lookout, replace two adjacent vertical blocks on each compass axis at layers 7 and 8 with glass. Bring 350 wall blocks and 8 glass blocks instead. Budget for floors and stairs separately.

## How the grid works

The planner tests the distance from each square's center to the center of the tower. A square inside the circle belongs to the wall if at least one of its four side neighbors falls outside. This produces a single outline with diagonal steps.

For a different entrance width, see my [round tower guide on MCBlockLab](https://mcblocklab.com/guides/round-towers/).

Created by Real-Tarun. This unofficial project is not approved by or associated with Mojang or Microsoft.
