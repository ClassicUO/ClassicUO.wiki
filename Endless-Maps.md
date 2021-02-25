In addition of the UltimaLive implementation done by the great @SaschaKP, from the version 0.1.6.0 ClassicUO allows the user to read an infinite numbers of maps without getting stucked with the 6 default maps provided by the game.

If you use UltimaLive it may cause trubles.

### How to make it work
Run ClassicUO with this arg: `-maps_layouts "1234,567;4321,987;...;N_MAP_WIDTH,N_MAP_HEIGHT"`
For each pairs of `"width,height"` separated by `;` ClassicUO will read these new maps size and <b>it will override the deafult ones</b>.
From the sample above, my ClassicUO will read:
```
map0.mul:
 - Width: 1234
 - Height: 567
 - Index: 0

map1.mul:
 - Width: 4321
 - Height: 987
 - Index: 1

...

mapN.mul:
 - Width: N_MAP_WIDTH
 - Height: N_MAP_HEIGHT
 - Index: N
```
<b>Server must be aligned with these size. ClassicUO still reading maps with well-known format [mul & uop].</b>