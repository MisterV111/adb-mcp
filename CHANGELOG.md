# Changelog

## [Unreleased] - ICG Extensions

### Added

#### Premiere Pro (7 tools)

1. **set_clip_speed** - Set playback speed/time remapping on a video clip
2. **set_audio_clip_volume** - Set audio gain in dB on an audio clip
3. **add_lumetri_color** - Apply Lumetri Color effect with basic correction parameters (exposure, contrast, highlights, shadows, saturation, temperature)
4. **create_sequence** - Create a new empty sequence with specified settings
5. **nest_clips** - Nest selected clips into a sub-sequence
6. **add_adjustment_layer** - Create an adjustment layer on a video track
7. **get_sequence_info** - Return detailed sequence info (duration, tracks, all clips with positions)

#### Photoshop (6 tools)

1. **add_curves_adjustment_layer** - Curves adjustment layer with per-channel control
2. **add_hue_saturation_adjustment_layer** - Hue/Saturation/Lightness adjustment layer with colorize option
3. **add_levels_adjustment_layer** - Levels adjustment layer with input/output/gamma per channel
4. **create_clipping_mask** - Clip a layer to the one below it
5. **convert_to_smart_object** - Convert a layer to a Smart Object
6. **set_layer_blend_mode** - Change blend mode without affecting other layer properties

### Files Modified

- `mcp/pr-mcp.py` - Added 7 Premiere Pro tool definitions
- `uxp/pr/commands/core.js` - Added 7 Premiere Pro command handlers
- `mcp/ps-mcp.py` - Added 6 Photoshop tool definitions
- `uxp/ps/commands/adjustment_layers.js` - Added 3 adjustment layer handlers (curves, hue/sat, levels)
- `uxp/ps/commands/layers.js` - Added 3 layer operation handlers (clipping mask, smart object, blend mode)
