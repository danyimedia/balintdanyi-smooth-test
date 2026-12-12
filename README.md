# balintdanyi.com: smooth-animation test copy

A copy of `danyimedia/balintdanyi` (taken at commit `96c0954`, "529: creative director") with nine animation fixes built in. It exists so the fixes can be tried at their own address without touching the live site.

Nothing here is connected to balintdanyi.com: the `CNAME` file is removed and the page is marked `noindex`.

## What is different from the live site

Each fix is its own commit, so any one of them can be ported on its own. All changes are in `index.html`.

1. **Logo ink is baked, not scanned.** The six case logos were measured pixel by pixel at run time (60 to 140 ms each, in the middle of the loader). Their ink boxes now sit in the `CASES` table as `ink:[x, y, w, h, W, H]`. A logo with no `ink`, or whose file size no longer matches `W` x `H`, is still measured at run time as before, but only once the loader has gone.
2. **Blur is split from move and fade.** `ldWordIn` and `ldWordUp` used to animate `opacity`, `transform` and `filter: blur()` together, which forces the whole animation onto the main thread in Chromium. The blur now runs as its own animation (`ldWordInBlur`, `ldWordUpBlur`) with the same duration, curve and delay, so the look is unchanged and the move and fade stay on the compositor.
3. **The name flies by `transform`, not `top`.** The loader name's flight to the header set `top` and animated it. It now jumps `top` to the landing value and animates a `translateY` back to zero over the same time and curve, so the travel is sub-pixel and off the main thread. The landing position is the same as before.
4. **About: the intro picture band rests while a slide covers it** (desktop). From the ROLE slide to the end of the page the band is under an opaque slide, yet its cards were moved every frame. It is hidden while covered and placed again, still under cover, on the way back up.
5. **About: the client-logo belt is promoted** (`will-change: transform` on `.a4-lg2`). The logos were re-drawn on every frame and Chrome showed frames with content missing on the ROLE slide.
6. **Loader: the extras wait for the statement.** The two Vimeo players and the About frames used to start under the name's arrival on any cached visit. They now start when the statement's last word has landed.
7. **Loader: no font-size transition on the contact title under the sheet.** It forced a layout on every frame of the name's first half second.
8. **Loader: the name starts once the six hero loops have shown a frame** (desktop only, at most 450 ms later). Their video decoders were starting in the same quarter second as the name.
9. **About: a picture band comes back a few cards at a time, out of sight** (desktop). Turning a band on put all its cards on screen in one frame and Chrome froze for about a tenth of a second while it decoded them (the first VISION opening, and the INTRO band's return from fix 4). The band is now switched on a little early, under its slide or behind its closed slit, and eight cards are let through per frame. VISION's early start is off in Safari, where it was not measured.

## Not ported

- The case stubs in `case/` redirect to `/`, which only works on the real domain. They are untouched and will not work at this copy's address.
- The commit "test copy setup" (this file, the `noindex` tag, the removed `CNAME`) is for this copy only.
