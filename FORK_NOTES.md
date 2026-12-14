# About this fork / 關於這個 fork

This is a fork of [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio),
used as the web engine inside **OnePic Debut (一圖出道)**, a Windows desktop helper for VTubers.

- Branch `main` tracks upstream unchanged.
- Branch `onepic` adds one small change on top of upstream `733ddba6`:
  load character packs at runtime from a local `./avatars/` folder served by the desktop helper
  (`src/characters/registry.ts` → `loadLocalAvatarPacks`, called from `src/main.tsx` before the first render).
  When `./avatars/index.json` does not exist (e.g. the public web demo), behaviour is identical to upstream.

License: the code stays under **AGPL-3.0** (see `LICENSE`). Character artwork and model assets in this
repository remain under the upstream terms (CC BY-NC-ND 4.0 unless a pack states otherwise); this fork does
not change or re-license them. All credit for the engine goes to Misakago and the LangCore contributors.
