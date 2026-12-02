# opus-coder: xiph Opus for Zephyr

A [Zephyr](https://zephyrproject.org) module that builds the upstream
[xiph libopus](https://github.com/xiph/opus) decoder and
[libogg](https://github.com/xiph/ogg) container library for Zephyr targets.

The xiph projects ship no Zephyr build glue of their own. This module carries
them unmodified as git submodules and adds only the glue: `zephyr/module.yml`,
the CMake that lists their sources, Kconfig, and the one header libogg
otherwise generates at configure time.

| Component | Version | Path   |
|-----------|---------|--------|
| libogg    | v1.3.6  | `ogg/`  |
| libopus   | v1.5.2  | `opus/` |

libopus is built **fixed point, decoder only** (no encoder, no float API), so
it runs on cores without an FPU and also builds for `native_sim`.

## Getting it

### With west (recommended)

Add the module to your west manifest, or to a file in `zephyr/submanifests/`:

```yaml
manifest:
  projects:
    - name: opus-coder
      url: git@github.com:EvaKlejmova/zephyr-modul-opus.git
      revision: main
      path: modules/opus-coder
      submodules: true
```

`submodules: true` is required: without it the `ogg/` and `opus/` directories
stay empty and the build stops with an error saying so. Then:

```sh
west update opus-coder
```

While the repository is private, `west update` needs credentials for it
(an SSH key registered with GitHub for the URL above), plus network access to
`github.com/xiph` for the submodules.

### Without west

```sh
git clone --recurse-submodules git@github.com:EvaKlejmova/zephyr-modul-opus.git opus-coder
west build ... -- -DEXTRA_ZEPHYR_MODULES=/path/to/opus-coder
```

If the clone was made without `--recurse-submodules`:

```sh
git -C opus-coder submodule update --init
```

## Using it

Enable the library in your `prj.conf`:

```
CONFIG_OPUS_CODEC=y
# Both default to y once OPUS_CODEC is on:
CONFIG_OPUS_CODEC_DECODER=y   # <opus.h>
CONFIG_OPUS_CODEC_OGG=y       # <ogg/ogg.h>
```

The options only appear when the module is part of the workspace (they depend
on `ZEPHYR_OPUS_CODER_MODULE`), so a consumer can `depends on` that symbol and
simply disappear from menuconfig when the module is absent.

### Resource requirements

- **Stack.** libopus is built with `VAR_ARRAYS`: its scratch buffers live on
  the stack of the thread that calls `opus_decode()`. Give that thread at
  least 32768 bytes for stereo.
- **Heap.** The decoder state (~27 KB stereo) comes from `malloc()`, and
  libogg buffers whole Ogg pages there, sometimes more than once. A page can
  be tens of KB (~28 KB at 128 kbps stereo with ffmpeg's one second pages).
  `CONFIG_COMMON_LIBC_MALLOC_ARENA_SIZE=262144` covers such files together
  with the decoder; with less, high bitrate files stop early with
  `ogg_stream_pagein` failing.

`CONFIG_OPUS_CODEC` selects `REQUIRES_FULL_LIBC`.

## Updating the xiph versions

```sh
git -C opus fetch --tags && git -C opus checkout v1.5.x
git -C ogg  fetch --tags && git -C ogg  checkout v1.3.x
git add opus ogg
git commit -m "Update libopus to v1.5.x and libogg to v1.3.x"
```

If a new release adds or renames source files, update the lists in
`zephyr/CMakeLists.txt` to match.

## Licensing

The Zephyr glue in this repository (`zephyr/`, `include/`) is licensed under
Apache-2.0, see [LICENSE](LICENSE). libogg and libopus keep their own
BSD-3-Clause licenses, see `ogg/COPYING` and `opus/COPYING`.
