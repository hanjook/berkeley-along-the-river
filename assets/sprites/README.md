# Animated scene actors

These silk-normalized sprite images are reused from the team's existing local website export. Separate figures and boats are overlaid using multiply blending. Routes, drawn sizes and durations are defined in `../../app.js`; motion styles are in `../../styles.css`.

The static generated painting stays unchanged. This display layer translates sprites, flips their direction and adds small step/bob cycles; it is not newly generated video or articulated character animation. The motion button pauses both the routes and secondary movement. Reduced-motion preferences disable animation initially.
