# Texture Matching

While I've done texture matching to achieve certain effects elsewhere, I wanted to highlight a case I ran into with fixing this game. Initially, I had settled for one approach that had a notable visual problem: when a specific texture loads in, the convergence is quickly adjusted so the item doesn't appear awful on the eyes, which causes a bit of a "slice" in the visuals to appear for a brief moment.

This isn't _bad_, but it's also not great either. An example of how these items appear in game is like so:

<p align="center">
    <a href="figuringscreens_texturematching/figuringscreens_lighter_bgbroken.webp"><img src="figuringscreens_texturematching/figuringscreens_lighter_bgbroken.webp"></a>
    <p align="center"><i>No matter which pair you view, blood will run from your eyes</i></p>
</p>

Without fixing anything in game, these appear in this broken state, but if we adjust the convergence to be 0:

<p align="center">
    <a href="figuringscreens_texturematching/figuringscreens_lighter_bgfixed.webp"><img src="figuringscreens_texturematching/figuringscreens_lighter_bgfixed.webp"></a>
    <p align="center"><i>It's like I'm really there!</i></p>
</p>

Now it looks good! However, to get there, the convergence dynamically adjusts for the time this texture is on screen, so there's a hot second where the 3D is adjusting. It's akin to a flash of light going by. And, initially, I wanted to ship the fix with this as the solution. But, I decided to try and see if I could adjust these textures within a shader and mitigate this problem completely.

---

When I initially tried to fix the blurring issue, I thought I had accomplished everything by making things mono using:

```hlsl
  if (o1.w != 1) {
    o1.x -= stereo.x * (o1.w - stereo.y);
  }
```

I tried the same on the textures to see what would happen, and they sure are right there:

<p align="center">
    <a href="figuringscreens_texturematching/figuringscreens_lighter_mono.webp"><img src="figuringscreens_texturematching/figuringscreens_lighter_mono.webp"></a>
</p>

However, the 3D effect that was at least there with the convergence shift is completely gone, and I did like that effect. Well, what if we [borrow something](../ace-attorney-trilogy-1/figuringthingsout_matchingtextures.md) to just push the texture to a depth we want?

<p align="center">
    <a href="figuringscreens_texturematching/figuringscreens_lighter_nobg.webp"><img src="figuringscreens_texturematching/figuringscreens_lighter_nobg.webp"></a>
    <p align="center"><i>There was a background here at one point, anyway</i></p>
</p>

Well, that didn't work. Likely because in this case, the texture is already being presented in stereo, so it already has a valid `x` coordinate to some degree, and its depth is already some place. So, instead, we just need to adjust it using:

```hlsl
  if (texFilter.x == 309) {
    o0.x -= stereo.x * -stereo.y;
  }
```

Which is shifting the `x` coordinate to the depth multiplied by the reciporical of the convergence then subtracted from the existing `o0.x`, and it appears to give us the same depth for the texture as the convergence shift to zero we were doing. Thus, we end up back to what the shift to `0` did, without having geo-11 dynamically do it, causing that brief "flash" to occur.

The formula there should be adjusting the `x` for the texture by the same amount in each eye, instead of whatever was going on before. It is at a fixed depth, however, given that we're just multiplying the depth by the convergence (recall that the `x` and `y` are depth and convergence values respectfully from the StereoParams).

I have still opted to keep the texture filtering setup for these intact, since I already went through 80% of the game noting these down. Since I don't want to go back through the game to verify I don't break something else by doing a [general override](../ace-attorney-trilogy-1/figuringthingsout_matchingtextures.md#there-is-a-better-way), I can just reuse what I've done:

```ini
[TextureOverride_SpaceBackground]
Hash=7e26e11b
filter_index=309

[TextureOverride_Item_Lock]
Hash=eb1ce8ed
filter_index=309

[TextureOverride_Item_MockingBirdInDrawer]
Hash=92300576
filter_index=309

[TextureOverride_Item_NailPolish]
Hash=ba86e31e
filter_index=309

[TextureOverride_Item_Lighter]
Hash=3be13d43
filter_index=309
```

(There's more if you delve into the `d3dx.ini` in the fix)

There is one item I went and made a general filter for, however:

```ini
;;;;;
; a catch-all for all the large textures used to talk over characters
; examples being the old building for whispering canal, various death stills, etc
; hopefully this doesn't catch anything else awful
[TextureOverride_LargeTexture]
match_type = Texture2D
match_format = BC3_UNORM
match_width = 2048
match_height = 1024
match_bind_flags = -render_target -depth_stencil +shader_resource
filter_index = 309
```

For _large_ textures that are used, they all have the same width/height and other properties, and they _do not_ get reused as general backgrounds.\*

\* There is of course a small exception to this, for the one time the game does use one of these for the characters to talk in front of. But I didn't find it terrible

### An Exception

However, there is one location in the game I have opted to leave the zero-convergence section in, and that is the moment where your character initially gets the first curse stone. The spirit appears in front of the screen, very close, and then moves away a bit. Trying the above with having the texture at the fixed location, it just hurt my eyes no matter what. The zeroing of the convergence definitely isn't as jarring/noticable with this, so I found it find to leave here.

This is controlled by:

```ini
[PresetNoConvergence]
convergence = 0
transition = 100
transition_type = cosine
release_transition = 500
release_transition_type = cosine

; it sure is a great name I selected
[ShaderOverride_Whatever2]
Hash=d36be4d1d43e17a5
if (ps-t0 == 999)
    preset = No3D
else if (ps-t0 == 8675)
    preset = NoConvergence
endif

; appears in front of the camera during Kinshobri Park 3
[TextureOverride_WhisperingCanalSpirit]
Hash=3dd73cbe
filter_index=8675
```

The "flash" that I described before, I felt adds to this effect (it's also not as jarring, since the texture isn't a big rectangle).

## Killing 3D

3D is only removed in the following locations:
- The story chart
- The pause menu's _main_ screen

I wanted to kill it in the Files/Persons of Interest, but the original marker I was using for that location was used elsewhere, and having 3D rapidly ramp up and down for a certain UI element was troublesome. Admittedly, there is nothing in the menus that will actually engage 3D at all _unless_ the player is using the toggle to pop out the UI.

I wanted to at least give the impression that this fix was polished by giving the illusion I handled everything I could think of, but alas.

This is controlled in the `d3dx.ini` via:

```ini
; START - Kill 3D 

; pause menu related
[TextureOverride_UIElements_Pause_LoadIcon]
Hash=d7332197
filter_index=999

; This also has textures for item collection, which was the main problem using it
; [TextureOverride_StoryChartInfoChunk]
; Hash=a31c45a3
; filter_index=999

; will always be present, I think?
[TextureOverride_StoryChart_Panel_KinshiboriParkPt1]
Hash=651ca574
filter_index=999

; END - Kill 3D
```