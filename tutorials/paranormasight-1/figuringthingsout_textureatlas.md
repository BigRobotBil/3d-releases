# Texture Atlas

There is an ever present menu icon in the upper right of the screen. I hate that it's there. Maybe we can remove it with some tricks we learned while in [Hell](../valkyria-chronicles-1/figuringthingsout_textureatlas.md).

This is the main UI texture:

<p align="center">
    <a href="figuringscreens_textureatlas/e9dbced1-BC3_UNORM.png"><img src="figuringscreens_textureatlas/e9dbced1-BC3_UNORM.png" width="50%" height="50%"></a>
    <p align="center"><i>The keyboard/controller icons that appear overtop the icon are contained in a separate texture that we can filter once we get this hamburger icon to go away</i></p>
</p>

We can create a variable that targets specific locations on it and just return immediately in the shader so it doesn't get drawn. So for my most hated UI element ever created, the hamburger menu, that is located roughly within `1515` - `1585` on the horizontal and `229` - `290` on the vertical. This texture is referenced by `af8c3eb5b621448e-vs`, so we can create a variable in there like so:

```hlsl
float menuIcon = v2.x >= (1515.0/2048.0) && v2.x < (1585.0/2048.0) && v2.y >= (229.0/2048.0) && v2.y < (290.0/2048.0);
```
(If you go to each coordinate in the texture, you'll find a "box" around it. )

And then if that is truthy, we can just return:

```hlsl
if (menuIcon) {
  return;
}
```

And, what do we get?:

<p align="center">
    <a href="figuringscreens_textureatlas/figuringscreens_hamburgergone.webp"><img src="figuringscreens_textureatlas/figuringscreens_hamburgergone.webp" width="50%" height="50%"></a>
</p>

Well, it's a start. If we look closer at the FrameAnalysis dump, we can see that there's nothing _specific_ regarding the faded DMG green that the selection boxes have for each size. There's just one box that appears to be the same size as the one in the corner. Thus, we can assume that if we also wanted to make filters for the box that aligns with the hamburger icon, we're going to also take all the other selection boxes with us. This modification will do effectively that:

```hlsl
float menuIcon = v2.x >= (1515.0/2048.0) && v2.x < (1585.0/2048.0) && v2.y >= (229.0/2048.0) && v2.y < (290.0/2048.0);
float highlightgreen = v2.x >= (800.0/2048.0) && v2.x < (980.0/2048.0) && v2.y >= (200.0/2048.0) && v2.y < (500.0/2048.0);
float whitesquare = v2.x >= (1060.0/2048.0) && v2.x < (1175.0/2048.0) && v2.y >= (722.0/2048.0) && v2.y < (834.0/2048.0);

if (menuIcon || highlightGreen || whitesquare) {
  return;
}
```

<p align="center">
    <a href="figuringscreens_textureatlas/figuringscreens_pausegone.webp"><img src="figuringscreens_textureatlas/figuringscreens_pausegone.webp" width="50%" height="50%"></a>
    <p align="center"><i>...Did we do it?!</i></p>
</p>

Unfortunately, the other rectangles on screen are notably missing:

<p align="center">
    <a href="figuringscreens_textureatlas/figuringscreens_boxesgone.webp"><img src="figuringscreens_textureatlas/figuringscreens_boxesgone.webp" width="50%" height="50%"></a>
    <p align="center"><i>The "Think" box in the bottom left no longer has anything behind it, making it hard to read</i></p>
</p>

If I add a check for the coordinates on screen at the time:

```hlsl
if (menuIcon || highlightGreen || whitesquare) {
  if (o0.x >= 0.8 && o0.y >= 0.8) {
    return;
  }
}
```

There is simply no change; all boxes on screen disappear. Ugh.

## Hoisted By My Own Petard

Now I was a bit stuck, after fiddling around for a bit, I was initially left with this as my shader:

<details>
<summary>af8c3eb5b621448e-vs_replace - initial</summary>

```hlsl

void main(
  float4 v0 : POSITION0,
  float4 v1 : COLOR0,
  float2 v2 : TEXCOORD0,
  out float4 o0 : SV_POSITION0,
  out float4 o1 : COLOR0,
  out float4 o2 : TEXCOORD0,
  out float4 o3 : TEXCOORD1,
  out float4 o4 : TEXCOORD2)
{
  float4 r0,r1,r20;
  uint4 bitmask, uiDest;
  float4 fDest;

  // may need to init?
  // /is this a redflag??/
  //o1.xyzw = 1;
  //o2.xyzw = 1;
  //o3.xyzw = 1;
  //o4.xyzw = 1;

  // BEGIN atlas
  //  UI icons - universal
  float menuIcon = v2.x >= (1515.0/2048.0) && v2.x<(1585.0/2048.0) && v2.y>=(229.0/2048.0) && v2.y<(290.0/2048.0);
  float highlightgreen = v2.x >= (800.0/2048.0) && v2.x<(980.0/2048.0) && v2.y>=(200.0/2048.0) && v2.y<(500.0/2048.0);
  float whitesquare = v2.x >= (1060.0/2048.0) && v2.x < (1175.0/2048.0) && v2.y >= (722.0/2048.0) && v2.y < (834.0/2048.0) && (o0.x >= 0.0 && o0.y >= 0.0);

  if (menuIcon || highlightGreen || whitesquare) {
      if (o0.x >= 0.8 && o0.y >= 0.8) {
        return;
      }
  }

  r0.xyzw = cb2[1].xyzw * v0.yyyy;
  r0.xyzw = cb2[0].xyzw * v0.xxxx + r0.xyzw;
  r0.xyzw = cb2[2].xyzw * v0.zzzz + r0.xyzw;
  r0.xyzw = cb2[3].xyzw + r0.xyzw;
  r1.xyzw = cb3[18].xyzw * r0.yyyy;
  r1.xyzw = cb3[17].xyzw * r0.xxxx + r1.xyzw;
  r1.xyzw = cb3[19].xyzw * r0.zzzz + r1.xyzw;
  r0.xyzw = cb3[20].xyzw * r0.wwww + r1.xyzw;
  o0.xyzw = r0.xyzw;

  float4 toggles = IniParams.Load(int2(20,0));
  float4 texFilter = IniParams.Load(int2(10,0));
  
  // this is also our primary shader for making various icons pop out
  if (toggles.z == 1) {
    if (texFilter.x == 1) {
      o0.x -= adjust_from_depth_buffer(0,0,255);
    }
  }

  o1.xyzw = cb0[2].xyzw * v1.xyzw;
  o2.xy = v2.xy * cb0[5].xy + cb0[5].zw;
  o3.xyzw = v0.xyzw;
  r0.xy = cb3[6].xy * cb1[6].yy;
  r0.xy = cb3[5].xy * cb1[6].xx + r0.xy;
  r0.xy = r0.ww / abs(r0.xy);
  r0.xy = cb0[6].xy * float2(0.25,0.25) + abs(r0.xy);
  o4.zw = float2(0.25,0.25) / r0.xy;
  r0.xyzw = max(float4(-2e+10,-2e+10,-2e+10,-2e+10), cb0[4].xyzw);
  r0.xyzw = min(float4(2e+10,2e+10,2e+10,2e+10), r0.xyzw);
  r0.xy = v0.xy * float2(2,2) + -r0.xy;
  o4.xy = r0.xy + -r0.zw;
  return;
}
```

</details>

_Can you see the problem?_

After some back and forth discussing with cicicleta, I came to the painful realization that I was simply returning too early. The coordinates for the `x` and `y` the represent where the item being drawn for `o0` simply having been calculated yet. Rather, what we should have been doing is having this check _after_ `o0` gets initialized properly. The redflag that should have tipped me off that I was doing something invalid is marked in my comments above.

So if we do something like this instead:

<details>
<summary>af8c3eb5b621448e-vs_replace - fixed</summary>

```hlsl
void main(
  float4 v0 : POSITION0,
  float4 v1 : COLOR0,
  float2 v2 : TEXCOORD0,
  out float4 o0 : SV_POSITION0,
  out float4 o1 : COLOR0,
  out float4 o2 : TEXCOORD0,
  out float4 o3 : TEXCOORD1,
  out float4 o4 : TEXCOORD2)
{
  float4 r0,r1,r20;
  uint4 bitmask, uiDest;
  float4 fDest;

  // BEGIN atlas
  //  UI icons - universal
  float menuIcon = v2.x >= (1515.0/2048.0) && v2.x<(1585.0/2048.0) && v2.y>=(229.0/2048.0) && v2.y<(290.0/2048.0);
  float highlightgreen = v2.x >= (800.0/2048.0) && v2.x<(980.0/2048.0) && v2.y>=(200.0/2048.0) && v2.y<(500.0/2048.0);
  float whitesquare = v2.x >= (1060.0/2048.0) && v2.x < (1175.0/2048.0) && v2.y >= (722.0/2048.0) && v2.y < (834.0/2048.0);

  r0.xyzw = cb2[1].xyzw * v0.yyyy;
  r0.xyzw = cb2[0].xyzw * v0.xxxx + r0.xyzw;
  r0.xyzw = cb2[2].xyzw * v0.zzzz + r0.xyzw;
  r0.xyzw = cb2[3].xyzw + r0.xyzw;
  r1.xyzw = cb3[18].xyzw * r0.yyyy;
  r1.xyzw = cb3[17].xyzw * r0.xxxx + r1.xyzw;
  r1.xyzw = cb3[19].xyzw * r0.zzzz + r1.xyzw;
  r0.xyzw = cb3[20].xyzw * r0.wwww + r1.xyzw;
  o0.xyzw = r0.xyzw;

  float4 toggles = IniParams.Load(int2(20,0));
  float4 texFilter = IniParams.Load(int2(10,0));

  // remove pause icon
  if (toggles.w == 1 && texFilter.x == 1) {
    if ((menuIcon || highlightgreen || whitesquare)) {
      if (o0.x >= 0.7 && o0.y >= 0.68)
        o0.xyzw = 1;
    }
  }

  if (toggles.z == 1) {
    if (texFilter.x == 1) {
      o0.x -= adjust_from_depth_buffer(0,0,255);
    }
  }

  o1.xyzw = cb0[2].xyzw * v1.xyzw;
  o2.xy = v2.xy * cb0[5].xy + cb0[5].zw;
  o3.xyzw = v0.xyzw;
  r0.xy = cb3[6].xy * cb1[6].yy;
  r0.xy = cb3[5].xy * cb1[6].xx + r0.xy;
  r0.xy = r0.ww / abs(r0.xy);
  r0.xy = cb0[6].xy * float2(0.25,0.25) + abs(r0.xy);
  o4.zw = float2(0.25,0.25) / r0.xy;
  r0.xyzw = max(float4(-2e+10,-2e+10,-2e+10,-2e+10), cb0[4].xyzw);
  r0.xyzw = min(float4(2e+10,2e+10,2e+10,2e+10), r0.xyzw);
  r0.xy = v0.xy * float2(2,2) + -r0.xy;
  o4.xy = r0.xy + -r0.zw;

  return;
}
```

</details>

<p align="center">
    <a href="figuringscreens_textureatlas/figuringscreens_boxandicongone.webp"><img src="figuringscreens_textureatlas/figuringscreens_boxandicongone.webp" width="50%" height="50%"></a>
    <p align="center"><i>oh thank god i thought i wouldn't be able to do this</i></p>
</p>

The important parts are:
- Moving the check to _after_ `o0` gets initialized
- Setting `o0` to a bogus value (I should probably zero it out instead)
- Adjusting the `x` and `y` checks to something sane after reloading and verifying

I have a dedicated toggle defined in the `d3dx.ini`:

```ini
[KeyPauseToggle]
Key = 0
type = cycle
w20 = 0, 1
```

## Icons

The next step is isolating the textures for the controller and keyboard:

<p align="center">
    <a href="figuringscreens_textureatlas/controllericons.webp"><img src="figuringscreens_textureatlas/controllericons.webp" width="25%" height="25%"></a>
    <a href="figuringscreens_textureatlas/keyboardicons.webp"><img src="figuringscreens_textureatlas/keyboardicons.webp" width="25%" height="25%"></a>
</p>

We can follow a similar setup with isolating specific textures within these, like we did with the pause icon. _Or_, we could be a bit lazier. One of the issues is that the pause button can be remapped to practically any key on the keyboard, so we'd have to make a bunch of different overrides to accommodate whatever the user _could_ have remapped it to, instead of sticking with the default (this is only true of the keyboard. The controller cannot be remapped).

In making a toggle for popping out the UI, we already have these texture hashes:

```ini
[TextureOverride_UIElements_Keyboard]
Hash=5982e027
filter_index=1

[TextureOverride_UIElements_Controller]
Hash=94a88283
filter_index=1
```

I just have them mapping to `1` so they get picked up as textures that should be affected by the `adjust_from_depth_buffer`:

```hlsl
  if (toggles.z == 1) {
    if (texFilter.x == 1) {
      o0.x -= adjust_from_depth_buffer(0,0,255);
    }
  }
```

So what we would do instead here is modify their filter index to be something else, like `2`:

```ini
[TextureOverride_UIElements_Keyboard]
Hash=5982e027
filter_index=2

[TextureOverride_UIElements_Controller]
Hash=94a88283
filter_index=2
```

And adjust our if statement setup like so:

```hlsl
  // specific to the general UI texture
  if (toggles.w == 1 && texFilter.x == 1) {
    if ((menuIcon || highlightgreen || whitesquare)) {
      if (o0.x >= 0.78 && o0.y >= 0.67)
        o0.xyzw = 1;
    }
  }

  // specific to keyboard/controller icons
  if (toggles.w == 1 && texFilter.x == 2) {
    if (o0.x >= 0.75 && o0.y >= 0.8) {
        o0.xyzw = 1;
    }
  }

  // can't forget to do this so the textures still pop out if the toggle is used
  if (toggles.z == 1) {
    if (texFilter.x == 1 || texFilter.x == 2) {
      o0.x -= adjust_from_depth_buffer(0,0,255);
    }
  }
```

The only major risk we have is if any of the keyboard icons _could_ appear in the upper right of the screen. But, replaying the entire game and trying to break it in some other ways already, I'm fairly confident that can't happen.

## But What If?

You may be asking, "Why not just do a general texture filter for the main UI texture instead of having to isolate all the small boxes and stuff?":

```hlsl
if (toggles.w == 1 && texFilter.x == 1) {
  if (o0.x >= 0.78 && o0.y >= 0.67) {
    o0.xyzw = 1;
  }
}
```

Well, that's because you'd end up with something like this:

<p align="center">
    <a href="figuringscreens_textureatlas/figuringscreens_distortedzone.webp"><img src="figuringscreens_textureatlas/figuringscreens_distortedzone.webp" width="50%" height="50%"></a>
</p>

That giant texture of general UI elements also includes the cursor and other related icons. So if they float into that "bad" zone, they'll get distorted. We'd effectively have to make filters for those (in the sense of `if (!cursor || !talkingBubble || ...)` etc), which would be more annoying.