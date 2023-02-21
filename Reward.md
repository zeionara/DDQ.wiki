Reward is computed after every user action except the first one and can accept three values:

1. `-1` if dialog is not completed;
1. `-max_turn` if dialog completed with failure;
1. `2 * max_turn` if dialog completed with success.

Reward without penalty - the same as usual reward, but instead of negative values zero (`0`) is generated.
