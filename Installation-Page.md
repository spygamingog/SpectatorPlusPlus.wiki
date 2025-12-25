# Installation Guide

## 📥 Download
Download the latest version from:
- [Modrinth](https://modrinth.com/plugin/spectator-plus-plus) (Recommended)
- [GitHub Releases](https://github.com/SpyGamingOG/SpectatorPlusPlus/releases)

## ⚙️ Requirements
- **Server Software**: PaperMC 1.21.11+ (or Purpur/Folia)
- **Java Version**: Java 21+
- **Optional**: MultiVerse-Core for automatic world set detection

## 🛠️ Installation Steps

### Step 1: Download the Plugin
1. Go to the download page
2. Download `SpectatorPlusPlus.jar`
3. Save to your computer

### Step 2: Install on Server
1. Stop your Minecraft server
2. Place `SpectatorPlusPlus.jar` in the `plugins/` folder
3. Start the server

### Step 3: Verify Installation
1. Check server console for:
[SpectatorPlusPlus] Loading SpectatorPlusPlus v1.0.0
[SpectatorPlusPlus] Enabled!
2. Check that `plugins/SpectatorPlusPlus/` folder is created
3. Test with `/spectate` command (requires permission)

## 🎯 First-Time Setup

### For Server Owners
1. **Set Permissions**:
```bash
# Using LuckPerms
lp group default permission set spectatorplusplus.use true
```
2. **Configure Lobby**:
```bash
/spectator lobby set
```
3. **Test Features**:
- Try entering spectator mode
- Test compass GUI
- Test body spectating

## 🔄 Updating

### Updating from Older Versions

1. Stop server
2. Delete old SpectatorPlusPlus.jar
3. Place new version in plugins/
4. Start server
5. Check config.yml for new options
6. Backup Configuration
7. Before updating, backup:
- plugins/SpectatorPlusPlus/config.yml
- plugins/SpectatorPlusPlus/data/ (if exists)

Need help? Check the [Troubleshooting](https://troubleshooting/) page.

### **Configuration Page**

**Configuration Guide**
**📁 Configuration Files**
- Spectator++ uses the following configuration files:
- config.yml - Main configuration
- data/ - Player data (auto-generated)

### ⚙️ config.yml Reference
<details> <summary>View Complete Configuration</summary>
```yaml
# Spectator++ Configuration
# Version: 1.0.0

# Lobby location for leaving spectator mode
# If not set, uses world spawn
lobby:
  world: world
  x: 0
  y: 64
  z: 0
  yaw: 0
  pitch: 0

# Spectator behavior settings
spectator:
  fly-speed: 0.1  # Flight speed (0.1 = normal creative speed)
  walk-speed: 0.2 # Walking speed
  can-fly: true   # Allow flight
  invisible-to-others: true      # Hide from non-spectators
  can-see-other-spectators: true # Spectators can see each other
  chat-visible-to-spectators-only: true # Chat privacy
  
# World set detection (MultiVerse support)
world-sets:
  auto-detect: true      # Automatically find connected worlds
  suffix-nethers: "_nether"  # Nether world suffix
  suffix-ends: "_the_end"    # End world suffix
  
# Compass GUI settings
compass-gui:
  title: "&6Spectate Players"  # GUI title
  rows: 6                      # GUI rows (1-6)
  show-spectators: false       # Show other spectators in GUI
  
# Plugin messages (Supports color codes with &)
messages:
  enter-spectator: "&aYou are now in spectator mode!"
  leave-spectator: "&cYou have left spectator mode!"
  no-permission: "&cYou don't have permission!"
  player-not-found: "&cPlayer not found!"
  lobby-set: "&aLobby location set!"
  lobby-removed: "&cLobby location removed!"
  already-spectator: "&cYou are already in spectator mode!"
  not-spectator: "&cYou are not in spectator mode!"
</details>

### 🔧 Key Settings Explained
Flight Speed (spectator.fly-speed)
Default: 0.1

Range: 0.05 to 1.0

Description: Controls spectator flight speed (0.1 = normal creative speed)

Visibility (spectator.invisible-to-others)
Default: true

Options: true or false

Description: Makes spectators invisible to non-spectators

World Set Detection (world-sets.auto-detect)
Default: true

Description: Automatically find connected worlds (world_nether, world_the_end)

GUI Rows (compass-gui.rows)
Default: 6

Range: 1 to 6

Description: Number of rows in compass GUI (9-54 slots)

### 🎨 Customizing Messages
All messages support color codes using & symbol:

```yaml
messages:
  enter-spectator: "&a&lSPECTATOR MODE &r&7» &aYou are now spectating!"
  leave-spectator: "&c&lSPECTATOR MODE &r&7» &cYou left spectator mode!"
```