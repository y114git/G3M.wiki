# Asset Merge Support

This document describes which GameMaker assets and properties are supported when merging mods in DELTAHUB.

## Overview

DELTAHUB uses [UndertaleModTool](https://github.com/krzys-h/UndertaleModTool) (UTMT) for reading, modifying, and writing GameMaker data files (`data.win`). The merge process exports modified assets from each mod, then imports them into the base game file in priority order.

---

## ✅ Fully Supported Assets

### Code/GML
| Feature | Status |
|---------|--------|
| Script code | ✅ Full |
| Object event code | ✅ Full |
| Room creation code | ✅ Full |
| New code entries | ✅ Full |
| Code replacement | ✅ Full |

### Sprites
| Property | Status |
|----------|--------|
| Image data (PNG) | ✅ Full |
| Origin (originX, originY) | ✅ Full |
| Collision mask | ✅ Full |
| Bounding box (margins) | ✅ Full |
| Playback speed | ✅ Full |
| Separate texture masks | ✅ Full |
| NineSlice data | ✅ Full |
| TexturePageItem properties | ✅ Full |
| New sprites | ✅ Full |

### Sounds
| Property | Status |
|----------|--------|
| Audio data (OGG, WAV) | ✅ Full |
| Volume | ✅ Full |
| Pitch | ✅ Full |
| Preload flag | ✅ Full |
| Audio group assignment | ✅ Full |
| Compression flags | ✅ Full |
| New sounds | ✅ Full |

### Fonts
| Property | Status |
|----------|--------|
| Glyph textures (PNG) | ✅ Full |
| Glyph metrics (character, x, y, w, h, shift, offset) | ✅ Full |
| Font size | ✅ Full |
| Bold/Italic flags | ✅ Full |
| Range start/end | ✅ Full |
| Kerning pairs | ✅ Full |
| Ascender/Descender (GMS2.3+) | ✅ Full |
| SDF properties (GMS2.3+) | ✅ Full |
| LineHeight (GMS2.3+) | ✅ Full |
| New fonts | ✅ Full |

### Rooms
| Property | Status |
|----------|--------|
| Room size (width, height) | ✅ Full |
| Speed | ✅ Full |
| Backgrounds | ✅ Full |
| Views | ✅ Full |
| Game objects (instances) | ✅ Full |
| Tiles | ✅ Full |
| Layers (GMS2) | ✅ Full |
| Creation code | ✅ Full |
| New rooms | ✅ Full |

### GameObjects
| Property | Status |
|----------|--------|
| Sprite assignment | ✅ Full |
| Parent object | ✅ Full |
| Visibility/Solid/Persistent flags | ✅ Full |
| Physics properties | ✅ Full |
| Events (all types) | ✅ Full |
| New game objects | ✅ Full |

### Backgrounds/Tilesets
| Property | Status |
|----------|--------|
| Image data (PNG) | ✅ Full |
| Tile width/height | ✅ Full |
| Tile IDs | ✅ Full |
| Tileset configuration | ✅ Full |
| New backgrounds | ✅ Full |
| New tilesets | ✅ Full |

### Shaders
| Property | Status |
|----------|--------|
| GLSL ES (Fragment/Vertex) | ✅ Full |
| GLSL (Fragment/Vertex) | ✅ Full |
| HLSL9 (Fragment/Vertex) | ✅ Full |
| HLSL11 binary data | ✅ Full |
| Vertex shader attributes | ✅ Full |
| New shaders | ✅ Full |

### Paths
| Property | Status |
|----------|--------|
| Points (x, y, speed) | ✅ Full |
| Closed/Smooth flags | ✅ Full |
| Precision | ✅ Full |
| New paths | ✅ Full |

### Timelines
| Property | Status |
|----------|--------|
| Moments | ✅ Full |
| Actions | ✅ Full |
| New timelines | ✅ Full |

### Extensions
| Property | Status |
|----------|--------|
| Extension files | ✅ Full |
| Extension functions | ✅ Full |
| Extension options | ✅ Full |
| New extensions | ✅ Full |

### Audio Groups
| Property | Status |
|----------|--------|
| Group name | ✅ Full |
| Group path | ✅ Full |
| New audio groups | ✅ Full |

### Texture Group Information
| Property | Status |
|----------|--------|
| Group name | ✅ Full |
| Texture pages list | ✅ Full |
| Sprites list | ✅ Full |
| Spine sprites list | ✅ Full (pre-2023.1) |
| Fonts list | ✅ Full |
| Tilesets list | ✅ Full |
| Directory (GMS 2022.9+) | ✅ Full |
| Extension (GMS 2022.9+) | ✅ Full |
| Load type (GMS 2022.9+) | ✅ Full |
| New texture group info | ✅ Full |

---

## ❌ Not Supported

These asset types are not currently supported for export/import:

| Asset Type | Reason |
|------------|--------|
| Sequences | GMS2.3+ specific, rarely used in mods |
| Animation Curves | GMS2.3+ specific, rarely used in mods |
| Particle Systems | GMS2.3+ specific, complex structure |
| Spine sprites | Requires external Spine runtime |
| SWF sprites | Flash/SWF format deprecated |

---

## 🔄 Merge Behavior

### Priority System
When multiple mods modify the same asset:
- Higher priority mod's version is used
- Lower priority mod's changes are overwritten

### Import Order
Assets are imported in this order to ensure proper reference resolution:
1. Graphics (Sprites, Backgrounds)
2. Shaders
3. Fonts
4. Sounds
5. Audio Groups
6. Texture Group Information
7. Paths
8. Rooms
9. Game Objects
10. Timelines
11. Extensions
12. Tilesets
13. **GML Code (last)**

> ⚠️ **Important**: GML code is imported last so that all resource references (sprites, sounds, fonts, etc.) are already registered when the code compiler runs.
> 
> 📌 **Note**: Texture Group Information is imported after Audio Groups but before Paths, as it references sprites, fonts, and tilesets that have already been imported.

---

## 📝 Notes for Modders

### Best Practices
1. **Minimal changes**: Only include assets you actually modified
2. **Test individually**: Always test your mod without other mods first
3. **Compatibility**: Check if your mod conflicts with popular mods

### Technical Details
- All assets are exported as individual files (PNG, JSON, GML, etc.)
- Metadata is stored in JSON format with UTF-8 encoding
- Binary data (audio, HLSL) is preserved exactly as-is
- Texture page items are recreated during import

### Troubleshooting
If a merged mod doesn't work correctly:
1. Check DELTAHUB logs for import errors
2. Verify the original mod works standalone
3. Check for conflicting modifications between mods
4. Try adjusting mod priority order
