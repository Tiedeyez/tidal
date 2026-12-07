# Changelog

## 1.1.2

- **Fixed: a config error with the companion theme on Hyprland 0.57** (shipped with Omarchy 4.6). The theme set the shadow's `render_power` to 0, which Hyprland 0.57 rejects (it now accepts 1 to 4). It is 1 now; shadows stay off, so nothing on screen changes. Checked with `Hyprland --verify-config` on 0.57.2.
- DISCLOSURE: the theme's `icons.theme` and unlock image are only read by Omarchy 4.5 and earlier; 4.6 ignores them.

## 1.1.1

- **The falls show straight after a standard install.** Until now Tidal drew only while the companion Tidal theme was active, and that theme has to be copied in by hand, so `omarchy plugin add --enable` on its own showed nothing. With no `themes` setting it now draws on every theme until the companion theme is in your themes folder, and from then on only while Tidal is the active theme, as before. A `themes` setting still decides for itself. Found by the Omarchy marketplace review.
- The brink behind the bar is on by default only under the companion theme, which is what makes the bar transparent; on another theme the falls start beneath your bar. `"barWater": true` forces it.
- If you had the plugin enabled without the theme, you will now see the falls on your current theme. `omarchy plugin disable tiedeyez.tidal` turns them off; `"themes": ["tidal"]` restores the old rule.

## 1.1.0

- **Fixed: a blank desktop on NVIDIA.** NVIDIA's driver refused the falls shader (a constant table and whole-number `min`/`max`, neither of which is in the oldest GLSL the shader is also built for), so the desktop stayed plain dark blue. The dither is now worked out with arithmetic and the whole-number helpers are written out. Checked on an RTX 4070 SUPER; on Intel the picture is identical to 1.0.0, pixel for pixel.
- **A koi in the pool.** Every 40 seconds a small gold koi leaps from the pool and drops back. `"koi": false` turns it off.
- **Pause and resume.** `omarchy-shell tiedeyez.tidal pause | resume | toggle` holds the water still, for a clean screenshot or to save power.

## 1.0.0

- The first release: the falls, the brink behind the bar, the pool and mist, and the Omarchy wordmark rising out of the water.
