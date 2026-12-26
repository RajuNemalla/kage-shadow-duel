KAGE: Shadow Duel 影の決闘

A lightweight, zero-dependency 2D silhouette fighting game built with HTML5 Canvas, procedural skeletal animation, spring-simulated physics, hitstop/slow-motion combat feel, and synthesized Web Audio API sound effects.

Live Demo: https://rajunemalla.github.io/kage-shadow-duel/

Features

Procedural Articulated Fighters: Real-time pose interpolation (lerp) across idle, movement, crouch, jump, block, knockback, KO, and multi-phase attack states (windup → active → recovery).

Spring-Physics Scarves: Dynamic 8-segment cloth simulation reacting to velocity, wind, and facing direction.

High-Impact Combat Feel: Hitstop freeze frames, automatic slow-motion on critical counters and K.O.s, manual Focus Slow-Mo (E), directional shockwave rings, anime-style slash arcs, and screen shake.

Adaptive AI Opponent: Two difficulty tiers (Normal and Master) with distance-based spacing, reactive blocking, and varied attack selection.

Zero External Assets: All visuals and audio (punches, kicks, blocks, whooshes, bass drops, dojo gong) are generated procedurally via Canvas 2D and the Web Audio API in a single HTML file.

Controls

Key

Action

A / D or ← / →

Move

W / ↑

Jump

S / ↓

Crouch

J / Z

Punch (combos into Hook)

K / X

Kick (Low Kick while crouching)

L / Space

Block

E

Toggle Focus Slow-Motion

Tech Stack

Rendering: HTML5 Canvas 2D (DPR-scaled, responsive viewport)

Audio: Native Web Audio API synthesizer

Deployment: GitHub Pages (single-file architecture)

Architecture Notes

All game systems live inside a single self-contained index.html:

Fixed-Ratio Stage Scaling: Maintains a logical 1200×680 arena scaled cleanly across desktop and mobile viewports.

Time-Scale Loop: Separates raw input polling from scaled simulation dt, ensuring inputs stay crisp during hitstop and slow-motion.

Hitbox/Hurtbox Combat: Checks active-phase strike bounds against crouching/standing hurtboxes with counter-hit bonuses and chip damage on block.

Roadmap

Mobile touch controls overlay

Additional combat moves (dash, uppercut, aerial kick)

Local match telemetry (combo stats, win rate, reaction timing)
