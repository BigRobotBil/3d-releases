# Blurs

_Paranormasight_ makes use of one of my favorite subtleties of "weird things in the background that you can kinda make out." It uses them throughout the game, but it also does it for "normal" stuff that you would expect to be slightly blurry. During the introduction to the game, you meet Yoko, and there's a scene where she's off in the background searching for something:

<p align="center">
    <a href="figuringscreens_blurs/figuringscreens_yoko_baseline.webp"><img src="figuringscreens_blurs/figuringscreens_yoko_baseline.webp"></a>
    <p align="center"><i>In some other screenshots of this scene, there's silhouettes of kids running around. They are randomly put there</i></p>
</p>

Now, in the third dimension, she herself may be becoming one of the seven mysteries the game hypes up:

<p align="center">
    <a href="figuringscreens_blurs/figuringscreens_yokodisappearing.webp"><img src="figuringscreens_blurs/figuringscreens_yokodisappearing.webp"></a>
</p>

This happens in other moments in the game as well, such as when Yakko is overhearing all of her classmates gossip about her friend's suicide:

<p align="center">
    <a href="figuringscreens_blurs/figuringscreens_yakko_distorted.webp"><img src="figuringscreens_blurs/figuringscreens_yakko_distorted.webp"></a>
</p>

Now, that isn't great. If we disable 3D completely, we can see that the effect is fine:

<p align="center">
    <a href="figuringscreens_blurs/figuringscreens_yoko_no3d.webp"><img src="figuringscreens_blurs/figuringscreens_yoko_no3d.webp"></a>
</p>

Checking the shaders via skipping over, we can see these are the ones responsible:

```xml
<VertexShader hash="8d498bf1b5df45e1">
  <PeerShaders>836ee6a7d9ce6a71 d9729a20511abd14 </PeerShaders>
  <Register id=110 handle=000002A698DCE7D0>00000000</Register>
</VertexShader>
```

<details>
<summary>8d498bf1b5df45e1-vs</summary>

```hlsl
void main(
  float4 v0 : POSITION0,
  float2 v1 : TEXCOORD0,
  out float2 o0 : TEXCOORD0,
  out float4 o1 : SV_POSITION0,
  out float4 o2 : TEXCOORD1)
{
  float4 r0,r1;
  uint4 bitmask, uiDest;
  float4 fDest;

  o0.xy = v1.xy * cb0[4].xy + cb0[4].zw;
  r0.xyzw = cb1[1].xyzw * v0.yyyy;
  r0.xyzw = cb1[0].xyzw * v0.xxxx + r0.xyzw;
  r0.xyzw = cb1[2].xyzw * v0.zzzz + r0.xyzw;
  r0.xyzw = cb1[3].xyzw + r0.xyzw;
  r1.xyzw = cb2[18].xyzw * r0.yyyy;
  r1.xyzw = cb2[17].xyzw * r0.xxxx + r1.xyzw;
  r1.xyzw = cb2[19].xyzw * r0.zzzz + r1.xyzw;
  r0.xyzw = cb2[20].xyzw * r0.wwww + r1.xyzw;
  o1.xyzw = r0.xyzw;
  r1.xyz = float3(0.5,0.5,-0.5) * r0.xwy;
  o2.zw = r0.zw;
  o2.xy = r1.xz + r1.yy;
  return;
}
```

</details>

At first, I had attempted to make a texture filter for Yoko's art there:

```ini
[PresetReduced3D]
separation = 1
convergence = 1
transition = 500
transition_type = cosine
release_transition = 500
release_transition_type = cosine

[ShaderOverride_Blur]
Hash=8d498bf1b5df45e1
if (ps-t0 == 100)
    preset = Reduced3D
endif

[TextureOverride_FarYoko]
Hash=8e23e815
filter_index=100
```

But, while that did "fix" the issue, there is of course a problem with adjusting the 3D while spinning around looking at things. So, this wasn't a great idea. Thinking I was at a deadend, I posted about this issue and got some feedback from Masterotaku, who suggested I do the obvious thing of actually looking at the shaders themselves to see if there was something to adjust (after the [Phoenix Wright](../ace-attorney-trilogy-1/README.md) fix, I have just been only looking at texture overrides, so I sorta forget another whole aspect of, you know, shaderhacking lmao). The next step was to look at seeing if the effect was fixable.

By default, when shader hunting, the mode is set to `skip`, and when skipping earlier, we could see that Yoko herself just disappears from existence. But, if we tell geo-11 to just skip this shader in general:

```ini
[ShaderOverride_Blur]
Hash=8d498bf1b5df45e1
Handling=skip
```

The blurring effect itself is actually gone:

<p align="center">
    <a href="figuringscreens_blurs/figuringscreens_yoko_noblur.webp"><img src="figuringscreens_blurs/figuringscreens_yoko_noblur.webp"></a>
</p>

Yoko appears without being distorted into another plane of existence, and this actually looks tolerable. So, we could ship the fix with this in mind. But if we look around, we'll start to see some of the blurring actually being gone from other places:

<p align="center">
    <a href="figuringscreens_blurs/figuringscreens_yakko_noblur.webp"><img src="figuringscreens_blurs/figuringscreens_yakko_noblur.webp"></a>
    <p align="center"><i>Look at the silhouette of the girl on the left</i></p>
</p>

<p align="center">
    <a href="figuringscreens_blurs/figuringscreens_yakko_blur.webp"><img src="figuringscreens_blurs/figuringscreens_yakko_blur.webp"></a>
    <p align="center"><i>Look at the silhouette of the girl on the left, now with the blurring fixed</i></p>
</p>

Chances are there's going to be more important scenes that will now be missing that blur. Is it the end of the world? Well, no. But, if we can fix it, that'd be better than getting rid of it. The next thing I had tried was:

```hlsl
  float4 stereo = StereoParams.Load(0);
  if (o1.w != 1) {
    o1.x -= stereo.x * (o1.w - stereo.y);
  }
```

(in this shader, `o1` is the `SV_POSITION0`. Normally it's `o0` in most cases, but not here.)

However, while this fixed Yoko's dimensional rift experience, it of course affected _everything_ the shader touched, and made all the character textures mono:

<p align="center">
    <a href="figuringscreens_blurs/figuringscreens_yokofixed_mono.webp"><img src="figuringscreens_blurs/figuringscreens_yokofixed_mono.webp"></a>
    <p align="center"><i>Yoko sticks out, but in a bad way again</i></p>
</p>

_There was another moment where all the characters effectively also turned mono, but of course I didn't get a screenshot, and I can't recreate it_

So, we can't go down this route. We either have to try fixing it again, or just disable the shader and move on. Thankfully, cicicleta suggested adjusting the `r0.x` instead:

```hlsl
  if (o1.w != 1) {
    r0.x += stereo.x * (r0.w - stereo.y);
  }
```

Right after `o1` gets its value. `r0` is used to calculate the `o2` variable, which corresponds to the `TEXCOORD1` output. Looking at the corresponding pixel shader (`836ee6a7d9ce6a71-ps`), we can guess that is `v2`:

```hlsl
  float2 v0 : TEXCOORD0,
  float4 v1 : SV_POSITION0,
  float4 v2 : TEXCOORD1,
```

The pixel shader uses `v2`  to do a bunch of sampling on the textures:

```hlsl
Texture2D<float4> t1 : register(t1);

Texture2D<float4> t0 : register(t0);
```

Which _I assuming_ if we debugged/played around with it more, we'd see how the blurring gets applied here. So adjusting the `x` of `r0` adjusted the calculations of `o2` in the vertex shader, which ultimately fixed what was going on.

Ultimately, we finally fix the effect:

<p align="center">
    <a href="figuringscreens_blurs/figuringscreens_yoko_fixedcorrectly.webp"><img src="figuringscreens_blurs/figuringscreens_yoko_fixedcorrectly.webp"></a>
</p>