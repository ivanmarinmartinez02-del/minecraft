# 🛢️ FreeCarts Fuel Station Models Guide

Welcome to the Fuel Station Models folder! This guide will help you create and import custom fuel station block display 
models for your FreeCarts plugin.

---

## 📁 Folder Structure

You can organize your models into subfolders for better management:
```
models/fuelstation/
├── README.md (this file)
├── modern/
│   ├── neon_pump.txt
│   ├── neon_pump.meta
│   └── glass_station.txt
├── vintage/
│   ├── old_pump.txt
│   └── old_pump.meta
├── simple/
│   └── basic_pump.txt
└── my_custom_model.txt
```

**Note:** Models in subfolders will appear as `subfoldername/modelname` in commands.

---

## 🎨 Creating a Custom Model

### Step 1: Design Your Model in BDEngine

1. Visit **[BDEngine](https://bdengine.app/)** (free block display editor)
2. Create your fuel station model
3. **Important:** Center your model at `(0, 0, 0)` in BDEngine and face it towards **South (+Z)** by default.
4. Export the summon command from BDEngine
5. FreeCarts will automatically rotate your model to whatever direction the player is facing (`NORTH`, `SOUTH`, `EAST`, `WEST`) when placed!

### Step 2: Save the Model File

1. Create a new `.txt` file in this folder (e.g., `my_pump.txt`)
2. Paste your BDEngine summon command(s) into the file
3. You can add comments with `#` at the start of a line

**Example file (`my_pump.txt`):**
```txt
# My Custom Fuel Pump
# Created by: Mavencraft
# Date: 2025-01-15

/summon block_display ~0 ~0 ~0 {block_state:{id:"minecraft:red_concrete",Name:"minecraft:red_concrete"},transformation:[1f,0f,0f,0f,0f,2f,0f,0f,0f,0f,1f,0f,0f,0f,0f,1f]}
```

### Step 3: Create Metadata File (Required)

Every model **MUST** have a corresponding `.meta` file with the exact same name (e.g., `my_pump.meta`):
```txt
# Metadata for my_pump model

name: My Awesome Fuel Pump
hitbox: 2,1,2
```

**Metadata Options:**
- `name:` Display name shown in-game
- `hitbox:` Click detection and barrier hitbox dimensions in blocks (format: `widthX,widthZ,height`)
  - **widthX:** Base width across the X-axis (e.g. `2` for a 2-block wide pump, `1` for single pump)
  - **widthZ:** Base depth along the Z-axis (e.g. `1`)
  - **height:** Height in blocks along the Y-axis (e.g. `2`)
  - ⚠️ **Important:** If a model does not have a `.meta` file defining its `hitbox`, FreeCarts will warn the admin and **block placement** of that model into the world.

---

## 📥 Importing Your Model

### In-Game Commands

1. **Import a model:**
```
   /freecart fuelstation model import <filename>
```
   - Example: `/freecart fuelstation model import my_pump`
   - For subfolders: `/freecart fuelstation model import modern/neon_pump`

2. **List all available models:**
```
   /freecart fuelstation model list
```

3. **Check currently active model:**
```
   /freecart fuelstation model info
```

4. **Get a universal fuel station item:**
```
   /freecart fuelstation give
```
   - Gives a universal Fuel Station item to place.
   - The fuel station item is completely universal—you do not need separate items for different hitbox sizes!
   - When placed, FreeCarts automatically retrieves the hitbox dimensions directly from the active model's `.meta` file.

---

## 💡 Tips & Best Practices

### Multiple Entities in One Model
You can paste multiple summon commands in one file for complex models:
```txt
# Multi-part fuel station
/summon block_display ~0 ~0 ~0 {block_state:{id:"minecraft:red_concrete",Name:"minecraft:red_concrete"},...}

/summon text_display ~0 ~2 ~0 {text:'{"text":"GAS"}',transformation:[...]}

/summon armor_stand ~0 ~0 ~0 {NoGravity:1b,Invisible:1b,...}
```

**Note:** Add a blank line between each summon command for clarity.

### Hitbox Guidelines
- **Small pumps:** `1,1,2` (single block base, 2 blocks tall)
- **Medium stations:** `2,2,3` (2x2 base, 3 blocks tall)
- **Large stations:** `3,3,4` (3x3 base, 4 blocks tall)

The hitbox is centered on the fuel station block you place.

### Model Orientation & Auto-Direction
- Models automatically rotate to match the player's facing direction (`NORTH`, `SOUTH`, `EAST`, `WEST`) when placed!
- You only need **one model file** (e.g. `gas_pump.txt`, `twin_pump.txt`) designed in the default orientation (facing South / Z-axis).
- The plugin dynamically calculates 4x4 matrix rotations and adjusts hitbox dimensions (e.g. `1x2x2` automatically becomes `2x1x2` when facing East or West).
- The placed orientation is saved with the fuel station so it respawns facing the exact same direction on server restart or chunk reload.

### Testing Your Model
1. Import the model: `/freecart fuelstation model import your_model`
2. Get a fuel station: `/freecart fuelstation give`
3. Place it in-game and test clicking for refueling
4. Adjust hitbox in `.meta` file if needed

---

## 🔧 Troubleshooting

### Cannot place fuel station ("Model is missing a .meta file")
- Every fuel station model must have a matching `.meta` file (e.g. `my_pump.meta`) in the same folder.
- Ensure the `.meta` file has a line: `hitbox: widthX,widthZ,height` (e.g. `hitbox: 2,1,2`).
- The plugin blocks placement to prevent placing invisible or hitbox-less stations.

### Model doesn't spawn
- Check that your `.txt` file contains valid summon commands
- Ensure commands start with `summon` or `/summon`
- Look for typos in entity types or NBT data

### Model spawns in wrong location
- Make sure model is centered at `0,0,0` in BDEngine
- Check your transformation values

### Can't click to refuel
- Hitbox might be too small or misaligned
- Create a `.meta` file and adjust the `hitbox:` values
- Try larger hitbox dimensions (e.g., `3,3,3`)

### Model disappears after restart
- Fuel stations and their models should persist automatically
- If models are missing, check server logs for errors
- Re-import the model if needed

### Subfolder model not showing
- Make sure the folder structure is correct
- Use forward slashes in commands: `modern/pump` not `modern\pump`
- File must have `.txt` extension

---

## 📦 Example Models Included

The plugin comes with two unified default models:
- `default/gas_pump.txt` - Example single-block fuel pump (1x1x2)
- `default/twin_pump.txt` - Example dual-block fuel pump (2x1x2)

Both models dynamically auto-rotate to all 4 cardinal directions (`NORTH`, `SOUTH`, `EAST`, `WEST`) when placed!

### 🔄 Automatic Upgrade for Existing Servers
If your server previously used the old `towards-x` or `towards-z` model files:
- FreeCarts automatically detects them, migrates your active model settings and existing placed stations to the new unified models, and upgrades entries in `fuel-stations.yml`.
- Any custom models added by admins in `models/fuelstation/` are fully preserved and will also support player-facing auto-rotation!

---

## 🆘 Need Help?

- **Documentation:** Check the main FreeCarts [wiki](https://github.com/HiddeNBinary/freecarts-docs/wiki/)
- **Support:** Contact us in my discord server.
- **BDEngine Help:** Visit [bdengine.app](https://bdengine.app/) for tutorials

---

## 📝 Model Submission

Created an awesome model? Share it with the community!
1. Export your model + metadata files
2. Include screenshots
3. Submit to our discord server

---

**Happy modeling! 🎨⛽**