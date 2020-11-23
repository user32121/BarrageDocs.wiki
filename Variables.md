Variables allow a projectile to change its behavior based on other values  
Example:
```
val1|val1 + ( PLYRX - val1 ) * 0.01
```
#
Variable | Description
--- | ---
`N` | number of projectiles spawned
`T` | age of the projectile (or game) (in frames)
`PLYRX` | player's x position
`PLYRY` | player's y position
`BOSSX` | boss' x position
`BOSSY` | boss' y position
`LANG` | angle used in the last frame
`LSPD` | speed used in the last frame
`LXPOS` | projectile's x position in the last frame
`LYPOS` | projectile's y position in the last frame
`LXVEL` | projectile's x velocity in the last frame
`LYVEL` | projectile's y velocity in the last frame
`LSTATE` | projectile's state in the last frame
