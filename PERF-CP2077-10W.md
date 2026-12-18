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

## Settings toggles (per game: launcher Graphics -> Latency and power, and in-game panel; same values, kept in sync)

| Toggle | Default | Effect |
|---|---|---|
| Prime-core frame threads | on | Frame threads keep prime cores on 2-prime layouts |
| Relaxed present fallback | on | MAILBOX -> FIFO_RELAXED -> IMMEDIATE when refresh cap unlocked |
| Telemetry log (ONYX-style) | off | ~10 s line: battery mA/V/W/%, CPU per-core load+MHz, GPU MHz+load, cpu/gpu/soc temps, RAM% (n/a where Android hides sysfs unrooted; ONYX root mode reads more) |
| MetalFX resolution log | off | Logs internal -> output resolution + implementation on change |

## Cloud saves: why they do not work in Machlator (but do in Bannerlator)

Root cause is deliberate stubbing, not a bug: there is no Steam/GOG cloud sync client in the runtime.

- Steam: `runtime/frameworks/darwin_compat_shims.cpp` registers ISteamRemoteStorage
  FileWrite/FileRead/FileExists as false/0 and IsCloudEnabledForAccount/App as false
  ("Cloud off (local saves)"), so games fall back to local save paths.
- GOG (CP2077): `runtime/profiles/cp2077/gog_services.cpp` CloudSaveReady() returns false,
  SaveDataToCloud is a no-op, Fetch/DeleteCloudSavedGameData return false. The offline
  GOG shim replaces libGalaxy; there is no Galaxy client session to sync through.
- The launcher's Steam sign-in (SteamStore.kt, refresh token kept) is for downloading
  games; nothing uploads/downloads the game's HOME/save folders to Steam Cloud.
- Bannerlator runs the Windows build under Wine with the real Steam/GOG client paths,
  so the client's own cloud sync works there.
- Workaround today: Saves panel Export/Import zip (SaveArchive.kt/SavesUi.kt), or copy
  saves manually. A real fix needs a cloud sync client (Steam Cloud API via the stored
  refresh token, or GOG Galaxy cloud endpoints) syncing the save folders before/after
  a run, with conflict handling -- too large/risky to bolt on here; not attempted.
- No upstream GitHub issue mentions cloud saves (searched 2026-12-17).

### CP2077 cross-progression (CDPR account) specifically

Cross-progression sign-in/sync in the macOS build goes through CD Projekt's
libGameServicesGOG + libGalaxy. Machlator replaces libGameServicesGOG with an offline
shim (`runtime/profiles/cp2077/gog_services.cpp`, installed by cp2077_profile.cpp):
SignIn() immediately calls back "offline", RequestPlatformToken returns no token,
CloudSaveReady() is false and Save/Fetch/DeleteCloudSavedGameData are no-ops.
So the game never gets a CDPR/GOG session and cross-progression cannot start --
regardless of networking/TLS/DNS, which are not the blocker (curl/NSURLSession shims
exist; keychain SecItemAdd is refused in darwin_compat_shims.cpp, which would also
break token persistence if a login ever completed).
Bannerlator runs the Windows build with the real Galaxy/CDPR login flow, hence it works.
Partial fix in this branch: gog OpenWebBrowser now hands the login URL to the phone's
browser (was: return -1) and logs it. Completing login still needs a real Galaxy
session/token exchange and cloud save API implementation -- not small/safe, not attempted.
