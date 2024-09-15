# Brokemia Helper Extra Features

## Decal Registry Tags

### `BrokemiaHelper_cassetteAnimated`

Animates a decal until it reaches the frame for the current cassette color, then stops animating until the beat color changes, then repeat. This does mean that if your animation is too long, it might fall behind the actual beat.

Example:
```xml
<BrokemiaHelper_cassetteAnimated redFrame="0" blueFrame="1" yellowFrame="0" greenFrame="2" />
```

### `BrokemiaHelper_playerMotion`

Plays an animation and sounds when the player moves into a hitbox of the decal while going above a certain speed. Comes with an example in the form of a windchime.

Example:
```xml
<BrokemiaHelper_playerMotion idle="0" active="1-8" delay="0.08" sfx="event:/brokemia/helper/chimes/1,event:/brokemia/helper/chimes/2,event:/brokemia/helper/chimes/3" hitboxHeight="16"/>
```

## Dialog Extensions

TODO

## Lönn Scripts

TODO