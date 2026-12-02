# TextEdit

A C++ asset authoring tool built to create and edit custom image, song and tilemap formats used across `T1tanEngine` games (Pong, Tetris, Pac-Mac W.I.P.)

![Image File](https://github.com/user-attachments/assets/9dc464b4-502c-45de-aff7-d20e001e9b3c)
![Song File](https://github.com/user-attachments/assets/848f2cc8-4b97-41ec-8a4c-4bf225dd3b17)
![Tilemap File](https://github.com/user-attachments/assets/6f1689df-bbe3-4966-b1b9-c4df14f1cb0b)

## Why Custom Formats?
Lightweight custom assets tailored to 2D games. All formats are designed to minimize redundancy

## Supported Formats
- **T1tan Record Keys - T1RK (.trk) :** contains BPM, number of sections, for each section number of tracks, for each track volume, number of notes, and for each note frequency (in Hz) and duration (in beats).
        After every section is over, number of tracks and track arrangement. This allows the engine to create a single Audio stream which can be made of multiple tracks, can loop without redundancy and can change speed easily.
- **T1tan Sprite Map - TSM8 (.tsm) :** contains the number of pixel each row contains, then twice as many rows each long that number. Each byte is a pixel: the first half contains the palette color index,
        the second contains the shader multiplier. This allows the engine to create different textures with different palettes from the same file, and to have different shades with smaller palettes.
- **T1tan Tile Map - T1TM (.ttm):** contains the number of rows, then each row begins with number of columns of that row, which then contains a quantity and a tileset index.
        The engine, after pairing it with a Tileset texture, can create a texture from the file by repeating as much as the quantity indicates the tileset index indicated right after.

## Key Features
- Create, inspect, and modify custom image, song and tilemap files directly
- Validation checks to ensure exported files parse cleanly in `T1tanEngine`
- Direct asset pipeline integration with Pong, Tetris and Pac-Man

## Usage
Both Windows dialog and CLI arguments are supported
```bash
# Launch Editor
./TextEdit.exe
# Open File
CTRL + O

# OR open with cmd
.\TextEdit.exe file.trk

# Save File (CHOOSE THE RIGHT FORMAT)
CTRL + S


