# Roadmap

## Next
- **Play a park**: build rides and paths through the park's toolbar; Full Simulation; saving and loading.
- **The sky**: vertical blue stripes over the sea in the fly-by, under
  `--headless` only (the presenter's window shows a smooth sky); check the
  sky's span routine in `cseg` against the original.
- **A conformance harness** (REPO_RULES section 9): dry-run bind count, first
  presented frame, the profile screen, each checked from `--shot`.
- **Hi-res front end**: above 640x480 (`--res`) the profile screen's button
  labels are not drawn; find whether the original does the same, and check a park.
- **The pad on real hardware**: the stick-as-pointer mapping is untested with
  a controller.
- **The netlab recipe** still passes `-DPCRECOMP_GEN_OPT=OFF`; pass `--slot` and
  `-DPCRECOMP_GEN_OPT=ON` (or drop it from the recipe).

## Later
- **Linux and macOS**: a Wine route (clang-cl or mingw cross-build, as in
  redalert2-recomp's `setup.sh --wine`), tried and tested before `setup.sh` offers it.
- Full screen (needs a real desktop, not `--headless`), Direct3D hardware
  renderers, the 3DNow! paths (lifted as no-ops today).
- Online features (`wea*.dll`, the Bullfrog servers are long gone).
