# General Textures

Much like _Paranormasight 1_, we have some issues where textures split apart when they shouldn't, as well as textures flinging across the screen in places that breaks everything.

We have two areas:
- The Diving Mini-Game
- Hand Mirror Usage

>!NOTE
> Before proceeding, we're going to leverage `o0.x -= stereo.x * -stereo.y;` as our formula again to fix all these problems. However, it'll be rewritten in a more clear version of `o0.x += stereo.x * stereo.y`, as if you break down what I had there, it's the same thing. After conversing with Masterotaku, what this formula is actually doing is cancelling out any/all convergence adjustment from geo-11's stereoization. Which makes sense since the end result matches if we take the convergence level down to 0.0 with geo-11

## Diving Mini-Game

_Paranormasight 2_ decides to optimize by having most of its textures for scenes in one giant texture. So, this makes life a bit harder, and is going to make one of our vertex shaders annoyingly massive. If we look at the diving mini-game, once you're underwater, everything is terrible:

- screenshot of everything bad

So what we have to do is once again create a texture atlas and setup some rules to affect this texture when it's loaded. In the `d3dx.ini`, we put a special `filter_index` in it:

```ini
;Textures for the diving minigame
[TextureOverride_Diving_UIAndCollectables]
Hash = 4361a78d
; once again, this value could really be anything we want, just so it's obvious at least
filter_index = 50
```

And then in our major UI shader `af8c3eb5b621448e-vs`:

```hlsl
  //   Diving Related
  float divingExclamBubble = v2.x >= (908.0/2048.0) && v2.x < (994.0/2048.0) && v2.y >= (1494.0/4096.0) && v2.y < (1597.0/4096.0);
  float divingExclam = v2.x >= (990.0/2048.0) && v2.x < (1030.0/2048.0) && v2.y >= (1560.0/4096.0) && v2.y < (1623.0/4096.0);
  float divingTarget = v2.x >= (0.0/2048.0) && v2.x < (217.0/2048.0) && v2.y >= (2928.0/4096.0) && v2.y < (3145.0/4096.0);
  float divingTargetPurple = v2.x >= (284.0/2048.0) && v2.x < (501.0/2048.0) && v2.y >= (2732.0/4096.0) && v2.y < (2949.0/4096.0);
  //float divingTargetYellow = v2.x >= (687.0/2048.0) && v2.x < (891.0/2048.0) && v2.y >= (2592.0/4096.0) && v2.y < (2801.0/4096.0);
  float divingHealthOutline = v2.x >= (1852.0/2048.0) && v2.x < (1893.0/2048.0) && v2.y >= (1521.0/4096.0) && v2.y < (1554.0/4096.0);
  float divingHealthBg = v2.x >= (412.0/2048.0) && v2.x < (453.0/2048.0) && v2.y >= (3589.0/4096.0) && v2.y < (3650.0/4096.0);
  //   Diving Related

...
  if (texFilter.x == 50) {
    if (divingExclam || divingExclamBubble) {
      o0.x += stereo.x * stereo.y;
    }
    else if (divingTarget || divingTargetPurple || divingHealthBg || divingHealthOutline) {
      // the other elements benefit from a slight convergence offset
      o0.x += stereo.x * (0.99 - stereo.y);
    }
  }
```

The `0.99` magic number there will put the items at screen depth, which while playing, looks fine to my eyes. The exclamation mark bubble, however, needs to have all convergence cancelled out, so it gets its own special conditional.

- screenshot of the field of exclamation marks
- screenshot of the target

### Health And Safety Problems

However, if you look at the screenshots above, there's something missing. And that is the health bar for the items you collect

- screenshot of 0 convergence or whatever, showing the health bar

I was unable to determine where this exactly came from. It wasn't in the massive texture for the UI elements. It wasn't in any of the other textures I dumped. However, it is controlled by the `af8c3eb5b621448e` shader, so my solution is yet-another-toggle:

```ini
[KeyUITotalOverride]
Key = 9
type = cycle
y20 = 0, 1
```

```hlsl
  if (toggles.y == 0) {
    if (texFilter.x == 50) {
      if (divingExclam || divingExclamBubble) {
        o0.x += stereo.x * (stereo.y);
      }
      else if (divingTarget || divingTargetPurple || divingHealthBg || divingHealthOutline) {
        o0.x += stereo.x * (0.99 - stereo.y);
      }
    }
  }
  else {
    if ((texFilter.x != 50 || texFilter.x != 51) && (o0.y > -0.01)) {
        o0.x += stereo.x * (0.99 - stereo.y);
    }
  }
```

(future note I'll never get to: I should probably clean up those if statements)

Using the toggle, we can kill convergence where it mostly matters on screen, and not impact everything _too_ badly. It's a compromise. The player can determine if they ultimately care about the health bar, given how inconsequential the whole thing really is. But, I still find it bothersome I can't understand/figure out where that was even coming from. Ugh.

## Hand Mirror

There's a gameplay element where you need to look over your shoulder with a mirror to find something specific. But, this is of course completely broken:

- screenshot here

Using similar techniques that I'm probably using incorrect, we can get things at least back to normal. First, we find all the textures related to the mirror via dumping the scene:

```ini
[TextureOverride_HandMirror_Sato_EntireMirror]
Hash = 4029ada8
filter_index = 8675

[TextureOverride_HandMirror_Sato_Blink1]
Hash = 7aed86cf
filter_index = 8675

[TextureOverride_HandMirror_Sato_Blink2]
Hash = 7cf3e1c4
filter_index = 8675
```

Give them an index like usual, and blam-o:

- screenshot of all but the thing in the mirror fixed

The last part is the actual affect in the mirror. _Thankfully_ this shader is only apparent for this gameplay element (at least in all my testing), so we can just apply this directly to the shader:

<details>
<summary>04b747b77ca18ce2-vs_replace</summary>

```hlsl
void main(
  float4 v0 : POSITION0,
  float4 v1 : COLOR0,
  float2 v2 : TEXCOORD0,
  out float4 o0 : SV_POSITION0,
  out float4 o1 : COLOR0,
  out float2 o2 : TEXCOORD0,
  out float2 p2 : TEXCOORD1,
  out float4 o3 : TEXCOORD2)
{
  float4 r0,r1;
  uint4 bitmask, uiDest;
  float4 fDest;

  r0.xyzw = cb2[1].xyzw * v0.yyyy;
  r0.xyzw = cb2[0].xyzw * v0.xxxx + r0.xyzw;
  r0.xyzw = cb2[2].xyzw * v0.zzzz + r0.xyzw;
  r0.xyzw = cb2[3].xyzw + r0.xyzw;
  r1.xyzw = cb3[18].xyzw * r0.yyyy;
  r1.xyzw = cb3[17].xyzw * r0.xxxx + r1.xyzw;
  r1.xyzw = cb3[19].xyzw * r0.zzzz + r1.xyzw;
  r0.xyzw = cb3[20].xyzw * r0.wwww + r1.xyzw;
  o0.xyzw = r0.xyzw;

  float4 stereo = StereoParams.Load(0);
  o0.x += stereo.x * stereo.y;

  o1.xyzw = cb0[2].xyzw * v1.xyzw;
  o2.xy = v2.xy * cb0[6].xy + cb0[6].zw;
  r0.xy = v2.xy * cb0[7].xy + cb0[7].zw;
  r0.x = -0.5 + r0.x;
  p2.y = r0.y;
  p2.x = r0.x * cb0[8].z + 0.5;
  r0.xy = cb3[6].xy * cb1[6].yy;
  r0.xy = cb3[5].xy * cb1[6].xx + r0.xy;
  r0.xy = r0.ww / abs(r0.xy);
  r0.xy = cb0[8].xy * float2(0.25,0.25) + abs(r0.xy);
  o3.zw = float2(0.25,0.25) / r0.xy;
  r0.xyzw = max(float4(-2e+10,-2e+10,-2e+10,-2e+10), cb0[5].xyzw);
  r0.xyzw = min(float4(2e+10,2e+10,2e+10,2e+10), r0.xyzw);
  r0.xy = v0.xy * float2(2,2) + -r0.xy;
  o3.xy = r0.xy + -r0.zw;
  return;
}
```

</details>

- screenshot of the mirror working completely

## Items

There are once again items in the game, however the sequel once again gets _CA-RAZY_ by having some interactions on the item screens. So much so, that items are re-used in places, so we can't just wholesale do something like this:

```ini
[TextureOverride_Collectable_Background]
Hash = cf421dc9
filter_index = 309

[TextureOverride_Collectable_HighlightCircle]
Hash = 2c39ae7d
filter_index = 309

[TextureOverride_Collectable_HandMirror]
Hash = d2c7f0e4
filter_index = 309

[TextureOverride_Collectable_BusinessCard]
Hash = b641ba8c
filter_index = 309
```

(within the affected shader)

```hlsl
  float4 stereo = StereoParams.Load(0);
  float4 texFilter = IniParams.Load(int2(10,0));
  if (texFilter.x == 8675 || texFilter.x == 309) {
    o0.x += stereo.x * stereo.y;
  }
```

- screenshot of things "fixed"
- screenshot of the business card being absolutely ruined

As the items _can_ be re-used elsewhere, and they'll get caught up in this when they don't need to. So we need to revert to one of my original intentions when making a fix for the first game: kill any/all convergence when the item screen is up. We can leverage the default background of the water effect to do this:

```ini
[ShaderOverride_ItemRelated]
Hash=1855c65e0e21e097
if (ps-t0 == 309)
    preset = NoConvergence
endif

[TextureOverride_Collectable_Background]
Hash = cf421dc9
filter_index = 309
```