# Wedding website findings

## Choppy confetti in Chrome

**Test date** — 2026-12-31 UTC

The ultrawide comparison used a simulated 5064 × 1273 viewport scaled to 48% inside a smaller Chrome window.

On the Mac tested, enabling graphics acceleration and relaunching Chrome improved animation timing in the regular Chrome profile. A local copy of the production site went from about 13 to 120 animation updates per second. A simple moving dot went from about 15 to 120 updates per second.

These counts measure browser animation updates. We did not independently count frames displayed on the monitor. Background load varied, YouTube playback was excluded, and the phone-sized test used desktop Chrome emulation.

The experimental site optimization made little difference to the original lag in this profile. It remained uncommitted at the time of testing.

**If the lag returns**, check Chrome’s graphics acceleration setting. After any change, relaunch Chrome and repeat the same confetti burst and moving-dot test. Keep the profile, viewport size, display scaling, playback state and background activity as similar as possible. If only the site stutters, investigate its animation layers. Other systems may have different causes.
