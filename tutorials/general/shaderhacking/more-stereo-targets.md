# More Stereo Targets

Some games do not initially render in stereo, or some objects that should render simply do not. I've mostly seen this occur with older games or games that need to be converted with dgvoodoo.

## TextureOverride

_Note: This was put together by masterotaku. I take no credit at all for it. Just documenting it here so it's apparent, and so I can easily copy and paste it from somewhere instead of opening one of my fixes_

Within `d3dx.ini`:

```ini
[TextureOverrideAllNonSquareRT]
match_type = Texture2D
match_bind_flags = +render_target
match_width = !height
StereoMode = 1

[TextureOverrideAllNonSquareDT]
match_type = Texture2D
match_bind_flags = +depth_stencil
match_width = !height
StereoMode = 1
```

This will look for `Texture2D` elements the don't have a uniform shape to them (hence `NonSquare`) within render targets and depth stencils (what these ultimately mean is more tailored to how DX11 does rendering and where those resources are within the rendering pipeline). By applying `StereoMode` with a value of `1`, the items will be picked up by geo-11 and stereoized.

However, after learning more, I understand that this block is part of what Nvidia would do as a failsafe to try and generate stereo without any oversight:

```ini
[TextureOverrideAllNonSquareRT]
match_type = Texture2D
match_bind_flags = +render_target
match_width = !height
StereoMode = 1

[TextureOverrideAllSquareRT]
match_type = Texture2D
match_bind_flags = +render_target
match_width = height
StereoMode = 2

[TextureOverrideAllNonSquareDT]
match_type = Texture2D
match_bind_flags = +depth_stencil
match_width = !height
StereoMode = 1

[TextureOverrideAllSquareDT]
match_type = Texture2D
match_bind_flags = +depth_stencil
match_width = height
StereoMode = 2
```

`StereoMode` is referenced in the `d3dx.ini` in a comment field:

```ini
; NVidia stores surface creation mode heuristics in the game profile. setting
; this option overrides the creation mode for a given texture / buffer.
; 0 = NVAPI_STEREO_SURFACECREATEMODE_AUTO - use driver registry profile settings.
; 1 = NVAPI_STEREO_SURFACECREATEMODE_FORCESTEREO - create stereo surface.
; 2 = NVAPI_STEREO_SURFACECREATEMODE_FORCEMONO - create mono surface.
;StereoMode=2
```

Meaning anything with a `1` forces it to stereoize, and anything with `2` forces it mono. A shortcut can sometimes be taken by applying something like this (such as shadows), but it's ultimately a gamble. But for getting a game to actually render in stereo, sometimes you'll need to use the above in the `d3dx.ini` to get something going, since geo-11 isn't recognizing surfaces that can/should be stereoized.

- [3D Vision Best Practices](https://developer.download.nvidia.com/whitepapers/2010/3D_Vision_Best_Practices_Guide.pdf)
- [The In and Out: Making Games Play Right with Stereoscopic 3D Technologies](https://developer.download.nvidia.com/presentations/2009/GDC/GDC09-3DVision-The_In_and_Out.pdf)
- [StereoTextureEnable Driver Flags](https://wiki.bo3b.net/index.php%3Ftitle=Driver_Profile_Settings.html#StereoTextureEnable_.280x70edb381_.2F_0x70e1518c_.2F_0x70c0125e.29)

## Existing Fixes

Fixes I have created that use this:
- [RefRain - prism memories -](../../../Fixes/geo-11/RefRain/README.md)
- [Valkryia Chronicles](../../../Fixes/geo-11/Valkyria-Chronicles/README.md)
  - Fix is a strong term for this one, and I have to re-evaluate if it was even needed here