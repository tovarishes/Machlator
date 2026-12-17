# Cyberpunk 2077 at a ~10 W cap (Snapdragon 8 Elite Gen 5, nubia NX741J)

Measured with ONYX whole-device power, 720p output, game v2.51 (14 runs, 2026-12-17):

| Config | FPS avg | 5% low | Power |
|---|---|---|---|
| Machlator Custom/Low textures/FSR 3 | 32.83 | 21.16 | 10.39 W |
| Bannerlator Low/Low/FSR 2 | 27.23 | 19.72 | 10.00 W |
| Machlator Low/Low/FSR 3 (most efficient) | 25.27 | 18.12 | 7.03 W |
| Machlator Custom/Low/MetalFX->SGSR 2 (best image, slower) | 15.90 | 11.29 | 8.10 W |
| Bannerlator DLSS-spoof->NeuralScale/NPU (needs ~16 W) | 44.74 | 30.10 | 15.88 W |

Lessons encoded in this branch:
- On a 2-prime + 6-performance layout, 3-4 busy frame threads used to make
  `pick_masks` give up binding entirely; frame threads now keep the prime cores.
- A low-power governor profile can pin the GPU at its minimum clock (342 MHz)
  while drawing *more* power (15.10 FPS @ 10.33 W vs 32.83 @ 10.39 W boosted):
  check GPU clock in ONYX before blaming settings. Identical settings, governor state.
- Successful MetalFX temporal encodes now log internal -> output resolution and
  implementation (FSR 3.1 vs SGSR 2), so image-quality/FPS trade-offs are visible in logs.
- Present-unlocked now falls back MAILBOX -> FIFO_RELAXED -> IMMEDIATE.

Recommended <=10 W settings: Machlator, Low textures, Resolution Scaling = AMD FSR 3,
frame generation off, power profile that lets the GPU boost (not the lowest-power one).
