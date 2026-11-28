# Research and design decisions

Checked 29 November 2026. Selected direction: **Satr-e-Noor**, a new editorial-cinematic ink / ivory / muted-copper system. This is a research-informed creative choice, not a claim of measured 2026 trend rankings. No reference artwork or exact identity was copied.

## Sources and applications
- [Google Fonts: digital Nastaliq](https://fonts.googleblog.com/2023/03/why-are-there-so-few-digital-nastaliq.html): Nastaliq has complex design and engineering needs. Application: Noto Nastaliq Urdu, connected whole-line reveals rather than breaking joined letters, generous vertical space, font readiness before recording, Roman Urdu fallback.
- [W3C Arabic/Persian layout requirements](https://www.w3.org/International/alreq/): connected-script layout context; this document is not an Urdu-specific specification.
- [School of Motion composition](https://schoolofmotion.com/blog/fundamental-composition-rules-for-designers): hierarchy, grids, negative space and focal points. Application: one dominant ivory Urdu line, quiet captions, thin aligned frames, controlled empty space.
- [Material duration and easing](https://m1.material.io/motion/duration-easing.html): natural motion, consistency and duration appropriate to change. This is a legacy Material 1 resource. Application: smooth cubic entrances and restrained movement, not linear slides or excessive effects. Cinematic fade durations are our own choices.
- [Islam Channel rebrand](https://islamchannel.tv/islam-channel-rebrand/): 18 April 2021 reference on balancing identity heritage and changing viewing habits across media. Applied as consistency and dignity, not copied branding or theological endorsement.
- [YouTube end screens](https://support.google.com/youtube/answer/6388789?hl=en): subscribe/video elements are added in YouTube Studio. Our outro is a rendered visual plate, not a clickable end screen.

A Monotype trends page denied access; no findings are attributed to it. No claim is made that a particular palette is a verified current popularity leader.

## Existing work studied read-only
- [map-motion-studio](https://github.com/mohdsohailbaig786-lab/map-motion-studio): numbered 108-study organization and reusable geography format.
- [arabia-video](https://github.com/mohdsohailbaig786-lab/arabia-video): canvas and MediaRecorder MP4-first export pattern. No audio controls carried over.
- [madinah-video](https://github.com/mohdsohailbaig786-lab/madinah-video): Nastaliq configuration and video-studio editing pattern.
- [ghazwat-video](https://github.com/mohdsohailbaig786-lab/ghazwat-video): exists; rendering source and repository structure inspected.
These repositories were not modified.

## Concrete design system
Ink #0c1018; blue-black #17252f; ivory #f1ede3; copper #be967c. Restrained companion accents #c0b7a1 and #a2b8c2; alternate grounds #20222e / #1c2c32. Noto Nastaliq Urdu 500 with fallbacks; Georgia Roman display, system UI. Thin frames, subtle radial lighting/vignette, seeded particles, no stacked expensive blur. Ease-out cubic reveals and periodic loop phases; timing is individually editable.

Intro: typographic focal point and arch. Outro: calm subscribe reminder. Particles: layered small points. Dome: abstract architectural silhouette and moving halo. Geometry: fine repeat lines. Maps: approximate coordinate links and decorative contours, never historical-route/terrain claims. Titles: whole-line Urdu reveal. Lower thirds: readable dark plate. Rays: sparse translucent wedges. Bokeh: restrained drifting discs. Gradients: broad quiet movement. Transitions: soft geometric wipes. Each engine has nine parameter variations, producing 108 usable entries rather than 108 bespoke films.

## Performance and content boundaries
One canvas player, lazy still thumbnails, no framework, no image/video assets, 540p default, optional 720p. External Google font adds first-load data. Physical Redmi 8 performance is unmeasured. No music, instruments, microphone, faces or sacred figurative art. Full honorifics must remain unabbreviated. All source artwork is procedural. Exports are silent native MediaRecorder output, real MP4 when supported, otherwise WebM. Nothing is published to YouTube.
