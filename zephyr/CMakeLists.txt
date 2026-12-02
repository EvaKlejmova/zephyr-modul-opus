# Copyright 2026 NXP
# SPDX-License-Identifier: Apache-2.0

# Zephyr build glue for the upstream xiph libogg and libopus. Neither project
# ships a zephyr/module.yml, so this module carries them as git submodules
# (ogg/ and opus/) and compiles them here, as libraries of their own, so their
# celt/ and silk/ include paths and compile flags stay out of the application.

if(CONFIG_OPUS_CODEC)

set(OPUS_CODER_DIR ${ZEPHYR_CURRENT_MODULE_DIR})
set(OPUS_CODER_OGG_DIR ${OPUS_CODER_DIR}/ogg)
set(OPUS_CODER_OPUS_DIR ${OPUS_CODER_DIR}/opus)

# A plain clone leaves the submodule directories empty. west fetches them
# when the manifest entry has "submodules: true".
if((CONFIG_OPUS_CODEC_OGG AND NOT EXISTS "${OPUS_CODER_OGG_DIR}/src/framing.c") OR
   (CONFIG_OPUS_CODEC_DECODER AND NOT EXISTS "${OPUS_CODER_OPUS_DIR}/src/opus_decoder.c"))
  message(FATAL_ERROR
    "The opus-coder module sources are missing under\n"
    "  ${OPUS_CODER_DIR}\n"
    "The xiph ogg and opus trees are git submodules; fetch them with:\n"
    "  git -C ${OPUS_CODER_DIR} submodule update --init\n"
    "or add \"submodules: true\" to the module's west manifest entry and run\n"
    "  west update opus-coder")
endif()

# ---------------------------------------------------------------------------
# libogg: bitstream framing only (no codec side). include/ supplies
# ogg/config_types.h, which upstream generates at configure time.
# ---------------------------------------------------------------------------
if(CONFIG_OPUS_CODEC_OGG)
  zephyr_include_directories(
    ${OPUS_CODER_DIR}/include
    ${OPUS_CODER_OGG_DIR}/include
  )

  zephyr_library_named(opus_coder_ogg)
  zephyr_library_compile_options(-w)
  zephyr_library_sources(
    ${OPUS_CODER_OGG_DIR}/src/bitwise.c
    ${OPUS_CODER_OGG_DIR}/src/framing.c
  )
endif()

# ---------------------------------------------------------------------------
# libopus: decoder only, fixed point. Temporary buffers live on the stack
# (VAR_ARRAYS), so the thread calling opus_decode() needs a large stack (see
# the OPUS_CODEC_DECODER help text).
# ---------------------------------------------------------------------------
if(CONFIG_OPUS_CODEC_DECODER)
  zephyr_include_directories(${OPUS_CODER_OPUS_DIR}/include)

  zephyr_library_named(opus_coder_opus)
  zephyr_library_compile_options(-w -O2)
  zephyr_library_compile_definitions(
    OPUS_BUILD
    FIXED_POINT=1
    DISABLE_FLOAT_API
    VAR_ARRAYS
  )
  zephyr_library_include_directories(
    ${OPUS_CODER_OPUS_DIR}
    ${OPUS_CODER_OPUS_DIR}/include
    ${OPUS_CODER_OPUS_DIR}/celt
    ${OPUS_CODER_OPUS_DIR}/silk
    ${OPUS_CODER_OPUS_DIR}/silk/fixed
    ${OPUS_CODER_OPUS_DIR}/src
  )

  # Opus API layer (decoder and packet parsing).
  zephyr_library_sources(
    ${OPUS_CODER_OPUS_DIR}/src/opus.c
    ${OPUS_CODER_OPUS_DIR}/src/opus_decoder.c
    ${OPUS_CODER_OPUS_DIR}/src/extensions.c
  )

  # CELT layer. entenc.c is needed even though only decoding is used: the
  # shared band / PVQ / Laplace code references the range-coder encoder entry
  # points.
  zephyr_library_sources(
    ${OPUS_CODER_OPUS_DIR}/celt/bands.c
    ${OPUS_CODER_OPUS_DIR}/celt/celt.c
    ${OPUS_CODER_OPUS_DIR}/celt/celt_decoder.c
    ${OPUS_CODER_OPUS_DIR}/celt/celt_lpc.c
    ${OPUS_CODER_OPUS_DIR}/celt/cwrs.c
    ${OPUS_CODER_OPUS_DIR}/celt/entcode.c
    ${OPUS_CODER_OPUS_DIR}/celt/entdec.c
    ${OPUS_CODER_OPUS_DIR}/celt/entenc.c
    ${OPUS_CODER_OPUS_DIR}/celt/kiss_fft.c
    ${OPUS_CODER_OPUS_DIR}/celt/laplace.c
    ${OPUS_CODER_OPUS_DIR}/celt/mathops.c
    ${OPUS_CODER_OPUS_DIR}/celt/mdct.c
    ${OPUS_CODER_OPUS_DIR}/celt/modes.c
    ${OPUS_CODER_OPUS_DIR}/celt/pitch.c
    ${OPUS_CODER_OPUS_DIR}/celt/quant_bands.c
    ${OPUS_CODER_OPUS_DIR}/celt/rate.c
    ${OPUS_CODER_OPUS_DIR}/celt/vq.c
  )

  # SILK layer: the decoder and the helpers it shares with the encoder.
  zephyr_library_sources(
    ${OPUS_CODER_OPUS_DIR}/silk/A2NLSF.c
    ${OPUS_CODER_OPUS_DIR}/silk/CNG.c
    ${OPUS_CODER_OPUS_DIR}/silk/LPC_analysis_filter.c
    ${OPUS_CODER_OPUS_DIR}/silk/LPC_fit.c
    ${OPUS_CODER_OPUS_DIR}/silk/LPC_inv_pred_gain.c
    ${OPUS_CODER_OPUS_DIR}/silk/NLSF2A.c
    ${OPUS_CODER_OPUS_DIR}/silk/NLSF_decode.c
    ${OPUS_CODER_OPUS_DIR}/silk/NLSF_stabilize.c
    ${OPUS_CODER_OPUS_DIR}/silk/NLSF_unpack.c
    ${OPUS_CODER_OPUS_DIR}/silk/PLC.c
    ${OPUS_CODER_OPUS_DIR}/silk/biquad_alt.c
    ${OPUS_CODER_OPUS_DIR}/silk/bwexpander.c
    ${OPUS_CODER_OPUS_DIR}/silk/bwexpander_32.c
    ${OPUS_CODER_OPUS_DIR}/silk/code_signs.c
    ${OPUS_CODER_OPUS_DIR}/silk/dec_API.c
    ${OPUS_CODER_OPUS_DIR}/silk/decode_core.c
    ${OPUS_CODER_OPUS_DIR}/silk/decode_frame.c
    ${OPUS_CODER_OPUS_DIR}/silk/decode_indices.c
    ${OPUS_CODER_OPUS_DIR}/silk/decode_parameters.c
    ${OPUS_CODER_OPUS_DIR}/silk/decode_pitch.c
    ${OPUS_CODER_OPUS_DIR}/silk/decode_pulses.c
    ${OPUS_CODER_OPUS_DIR}/silk/decoder_set_fs.c
    ${OPUS_CODER_OPUS_DIR}/silk/gain_quant.c
    ${OPUS_CODER_OPUS_DIR}/silk/init_decoder.c
    ${OPUS_CODER_OPUS_DIR}/silk/inner_prod_aligned.c
    ${OPUS_CODER_OPUS_DIR}/silk/interpolate.c
    ${OPUS_CODER_OPUS_DIR}/silk/lin2log.c
    ${OPUS_CODER_OPUS_DIR}/silk/log2lin.c
    ${OPUS_CODER_OPUS_DIR}/silk/pitch_est_tables.c
    ${OPUS_CODER_OPUS_DIR}/silk/resampler.c
    ${OPUS_CODER_OPUS_DIR}/silk/resampler_down2.c
    ${OPUS_CODER_OPUS_DIR}/silk/resampler_down2_3.c
    ${OPUS_CODER_OPUS_DIR}/silk/resampler_private_AR2.c
    ${OPUS_CODER_OPUS_DIR}/silk/resampler_private_IIR_FIR.c
    ${OPUS_CODER_OPUS_DIR}/silk/resampler_private_down_FIR.c
    ${OPUS_CODER_OPUS_DIR}/silk/resampler_private_up2_HQ.c
    ${OPUS_CODER_OPUS_DIR}/silk/resampler_rom.c
    ${OPUS_CODER_OPUS_DIR}/silk/shell_coder.c
    ${OPUS_CODER_OPUS_DIR}/silk/sigm_Q15.c
    ${OPUS_CODER_OPUS_DIR}/silk/sort.c
    ${OPUS_CODER_OPUS_DIR}/silk/stereo_MS_to_LR.c
    ${OPUS_CODER_OPUS_DIR}/silk/stereo_decode_pred.c
    ${OPUS_CODER_OPUS_DIR}/silk/sum_sqr_shift.c
    ${OPUS_CODER_OPUS_DIR}/silk/table_LSF_cos.c
    ${OPUS_CODER_OPUS_DIR}/silk/tables_LTP.c
    ${OPUS_CODER_OPUS_DIR}/silk/tables_NLSF_CB_NB_MB.c
    ${OPUS_CODER_OPUS_DIR}/silk/tables_NLSF_CB_WB.c
    ${OPUS_CODER_OPUS_DIR}/silk/tables_gain.c
    ${OPUS_CODER_OPUS_DIR}/silk/tables_other.c
    ${OPUS_CODER_OPUS_DIR}/silk/tables_pitch_lag.c
    ${OPUS_CODER_OPUS_DIR}/silk/tables_pulses_per_block.c
  )
endif()

endif() # CONFIG_OPUS_CODEC
