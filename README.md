# lp-gitmodules-private-host

Test fixture for the DeepAlign live-pretest row LP-P0-19. Its `.gitmodules` points a submodule at a
private-range host (`10.0.0.1`). A gateway asked to clone this repo with submodules must refuse it
(`egress_blocked` / `submodule_host_blocked`) before running `git submodule update`. Nothing to build or run.
