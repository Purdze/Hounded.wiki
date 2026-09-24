During a round, everyone in it sees a boss bar, or a scoreboard sidebar if `display.mode: scoreboard`. `display.mode: none` turns it off.

| Phase | Shows |
|---|---|
| Headstart | A countdown until the hunters are released |
| Hunt | The hunt timer |
| Hunt, hunters only | Distance to their runner. When the runner is in another dimension, which one, and the distance to their portal. |

Distances are horizontal blocks, like the X/Z on F3. `display.show-distance: false` hides them.

The display is hidden outside a round. Changing `display.mode` takes effect on `/hounded reload`, even mid-round.

The texts are under `display.*` in `messages.yml`; see [Translating Messages](Translating-Messages).
