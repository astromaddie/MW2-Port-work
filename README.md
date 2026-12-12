# MechWarrior 2: 31st Century Combat on Steam Frame

I adapted [BatMahn’s MW2-Port](https://github.com/BatMahn/MW2-Port) for seated VR. It runs directly on Steam Frame as a native ARM64 SteamOS app using OpenXR. You don’t need a PC to play.

Pick a Clan Wolf or Jade Falcon mission in the headset, or start with Cadet Training. Read the briefing and drop straight into the cockpit.

You’ll need your DOS installation and the original MechWarrior 2 CD. This repo doesn’t include game data or a ready-to-run build.

## Get the source

I keep my VR changes here as a patch series. Start in an empty directory with your Git name and email configured. Use the upstream revision below even if the desktop port has moved on.

```sh
git clone https://github.com/astromaddie/MW2-Port-work.git mw2-patches
git clone https://github.com/BatMahn/MW2-Port.git mw2-frame
cd mw2-frame
git switch -c steam-frame-vr 6eefc23f190a6d95ce979e7b9121ee51fac51cc2
git am ../mw2-patches/*.patch
```

The result matches the source tree I exported from `f7f97ef2b69ebd695153c3117b38111b4d74430f`. Your local commit IDs will differ. You’ll find the full controls and build notes in `docs/STEAM_FRAME.md` after applying the patches.

## Build for Steam Frame

I cross-compile on Linux. WSL2 works too. You’ll need Git, Make, CMake, Ninja, `pkg-config` and the `aarch64-linux-gnu` GCC and G++ cross-compilers.

Set `pulse` and `xr` below to your ARM64 development directories. The first needs `lib/pkgconfig/libpulse.pc` and the second needs the OpenXR headers and `lib/libopenxr_loader.so.1`. Use a fresh SDL checkout because the build script patches it to render directly to the OpenXR eye images.

```sh
pulse=/path/to/pulse-arm64
xr=/path/to/openxr-arm64
sdl="$PWD/../sdl-arm64"

git clone https://github.com/libsdl-org/SDL.git ../SDL
git -C ../SDL checkout --detach 4578269dbafef4b8bad41f42297d8516e5d1b223
PKG_CONFIG_PATH="$pulse/lib/pkgconfig" \
  bash scripts/build_frame_sdl.sh ../SDL ../sdl-build "$sdl"

make -j8 glview XR=1 CC=aarch64-linux-gnu-gcc \
  SDL3_DIR="$sdl" OPENXR_DIR="$xr" SDL3_LIBS="-L$sdl/lib -lSDL3"

mkdir -p package
install -m755 glview package/mw2-frame-vr
install -m755 scripts/launch_frame_vr.sh package/
cp -L "$sdl/lib/libSDL3.so.0" "$xr/lib/libopenxr_loader.so.1" package/
cp LICENSE package/
```

Include the SDL and OpenXR license files from your dependency checkouts in `package/`.

## Install on the Frame

Use `~/.local/share/mw2-frame-vr/` as the base directory. Copy the contents of `package/` into `app/` under that directory and keep the executable permissions.

Copy your DOS installation into `game/install/` and the full disc into `game/cd/`. Check that both of these files are in place.

```text
game/install/MW2.PRJ
game/cd/MECH2/MW2.PRJ
```

For the original soundtrack, put a matching BIN/CUE pair in `game/cd/`.

Add `app/launch_frame_vr.sh` to Steam as a non-Steam VR shortcut. Select the ARM64 Steam Linux Runtime 4 (`SteamLinuxRuntime_4-arm64`). Leave the launch options empty for Mission Select, or pass `CYANSCN1` to jump straight into a mission.

## First flight

Use the D-pad to choose a mission. Press A to read the briefing and A again to launch. Hold View on the left controller to recenter your seat.

| Control | In the cockpit |
| --- | --- |
| Left stick | Steer and change speed |
| Right stick | Turn the torso and aim up or down |
| Right grip in Hybrid mode | Hold and rotate your wrist to fine-tune your aim |
| Right / left trigger | Fire the selected weapon / weapon group |

Look down to see the live radar on the left panel. Press a key with the orange tip of your right index finger, then pull back to release it. You can also point at a key, hold the left grip and click the right trigger.

## Performance

I measured 119.75 stereo frames per second in `CYANSCN1` at 2160 × 2160 per eye with the Frame set to 120 Hz. That’s an eight-second average with scripted controller movement. Other missions and viewing angles can run differently.

See `FOLDER_SETUP.md` and `THIRD_PARTY.md` in the patched source for the disc layout and credits.

Other Steam Frame ports · [Ghost Bear’s Legacy](https://github.com/astromaddie/GBL-Port-work) · [Mercenaries](https://github.com/astromaddie/Mercs-Port-work)
