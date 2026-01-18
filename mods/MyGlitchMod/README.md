# MyGlitchMod - Glitch Note Mechanic

A Friday Night Funkin' V-Slice mod that ports the Psych Engine "Glitch Note" mechanic with visual shader effects.

## Features

- **Glitch Note Type**: Special note type that triggers visual glitch effects when hit by the opponent
- **4 Custom Shaders**:
  - `negative.frag` - Creates a negative/inverted visual effect with pixelation
  - `INV.frag` - Simple color inversion shader
  - `Glitchy3.frag` - Horizontal slice glitch effect
  - `glitch.frag` - Advanced RGB shift and glitch patterns
- **Chaotic Loop**: 20-iteration rapid shader alternation for intense visual effect
- **Camera Effects**: Camera zoom and angle shake on glitch note hits
- **Multi-Target**: Applies shaders to opponent character, health icon, and stage prop "Jake" (if present)

## Installation

1. Copy the `MyGlitchMod` folder to your `mods/` directory
2. Ensure the structure is:
   ```
   mods/MyGlitchMod/
   ├── shaders/
   │   ├── negative.frag
   │   ├── INV.frag
   │   ├── Glitchy3.frag
   │   └── glitch.frag
   ├── scripts/
   │   └── GlitchNote.hscript
   └── README.md
   ```
3. Enable the mod in the game's mod menu
4. Ensure shaders are enabled in game options

## Usage

### Creating Glitch Notes

In your chart, add notes with the note type `Glitch Note` or `Second Char Glitch` for opponent notes. When the opponent hits these notes, the glitch effects will trigger.

### How It Works

1. **On Note Hit**: When opponent hits a glitch note:
   - Camera zooms in slightly (0.03)
   - Camera HUD rotates briefly
   - Initial negative shader applied
   - If health > 10%, starts chaotic loop

2. **Chaotic Loop (20 iterations)**:
   - Rapidly alternates between INV and glitch shaders every 0.01 seconds
   - Each iteration lasts 0.07 seconds
   - Applied to: opponent character, health icon, stage prop "Jake"

3. **Visual Effects**:
   - Random glitch intensity (1-3)
   - RGB color shifting
   - Horizontal slice distortion
   - Negative/inverted colors
   - Pixelation effects

## Technical Details

### Ported from Psych Engine

This mod is a direct port of a Psych Engine Lua script to V-Slice HScript, maintaining:
- Exact 20-iteration chaotic loop timing
- Same shader parameters and effects
- Original camera shake and zoom behavior
- Multiple character targeting (dad, iconP2, Jake)

### Variable Names Used

The port uses V-Slice's correct variable names:
- **Opponent character**: `PlayState.instance.currentStage.getDad()`
- **Opponent health icon**: `PlayState.instance.iconP2`
- **Stage character**: `PlayState.instance.currentStage.getNamedProp('Jake')`

### Shader Parameters

Shaders update continuously with song time via `iTime` uniform. Special parameters:
- `binaryIntensity`: Controls pixelation/glitch intensity
- `negativity`: Controls color inversion amount
- `AMT`: Glitch effect amount (Glitchy3)
- `SPEED`: Animation speed (Glitchy3)
- `invert`: Toggle inversion (INV)

## Requirements

- Friday Night Funkin' V-Slice
- Shaders enabled in game options
- Chart with "Glitch Note" or "Second Char Glitch" note types

## Credits

- **Original Psych Engine Script**: Unknown
- **V-Slice Port**: Ported to HScript for V-Slice compatibility
- **Shaders**: Adapted from original GLSL shaders for V-Slice

## Troubleshooting

**Shaders not appearing?**
- Check that shaders are enabled in game options
- Verify shader files are in the correct directory
- Check console for shader loading errors

**Effects not triggering?**
- Ensure notes have the correct note type: `Glitch Note` or `Second Char Glitch`
- Verify notes are opponent notes (not player notes)
- Check that health is above 10%

**Jake character not affected?**
- Stage must have a prop named exactly "Jake" in its stage data
- If your stage doesn't have Jake, only opponent and icon will be affected

## License

This is a fan-made mod for Friday Night Funkin'. Please respect the original game's license and terms.
