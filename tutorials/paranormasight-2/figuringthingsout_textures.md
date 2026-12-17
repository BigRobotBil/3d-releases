# General Textures

Much like _Paranormasight 1_, we have some issues where textures split apart when they shouldn't, as well as textures flinging across the screen in places that breaks everything.

We have two areas:
- The Diving Mini-Game
- Hand Mirror Usage

## Diving Mini-Game

_Paranormasight 2_ decides to optimize by having most of its textures for scenes in one giant texture. So, this makes life a bit harder, and is going to make one of our vertex shaders annoyingly massive. If we look at the diving mini-game, once you're underwater, everything is terrible:

- screenshot of everything bad

So what we have to do is once again create a texture atlas and setup some rules to affect this texture when it's loaded. In the `d3dx.ini`, we put a special `filter_index` in it:

```ini
;Textures for the diving minigame
[TextureOverride_Diving_UIAndCollectables]
Hash = 4361a78d
filter_index = 50
```

And then in our major UI shader `af8c3eb5b621448e-vs`:

```hlsl
  //   Diving Related
  float divingExclamBubble = v2.x >= (908.0/2048.0) && v2.x < (994.0/2048.0) && v2.y >= (1494.0/4096.0) && v2.y < (1597.0/4096.0);
  float divingExclam = v2.x >= (990.0/2048.0) && v2.x < (1030.0/2048.0) && v2.y >= (1560.0/4096.0) && v2.y < (1623.0/4096.0);
  float divingTarget = v2.x >= (0.0/2048.0) && v2.x < (217.0/2048.0) && v2.y >= (2928.0/4096.0) && v2.y < (3145.0/4096.0);
  //   Diving Related

...

  if (texFilter.x == 50) {
    if (divingExclam || divingExclamBubble || divingTarget) {
      o0.x -= stereo.x * -stereo.y;
    }
  }
```

And this'll get the icons at least to appear where they need to. They are kinda pushed in a bit too far for my liking, but they're at least in the right place.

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