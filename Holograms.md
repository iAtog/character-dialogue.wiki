## Introduction 
To get support for holograms you must have [HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays) installed in your `plugins/` folder.

## Usage
You simply need to add a new section to the one in the dialog box.
```
dialogue:
  soldier:
    click: RIGHT
    display-name: Soldier
    dialog:
    - 'SEND: &e[NPC] &b%npc_name%&f: Hello %player_name%!'
    - 'SOUND: ENTITY_VILLAGER_YES,0.7,0.5'
    - 'WAIT: 1'
    - 'SEND: &e[NPC] &b%npc_name%&f: You are new around here, aren''t you?'
    - 'SOUND: ENTITY_VILLAGER_YES,0.7,0.6'
    - 'WAIT: 1'
    - 'SEND: &e[NPC] &b%npc_name%&f: I recommend going &bsouth &fto find the city.'
    - 'SOUND: ENTITY_VILLAGER_YES,1,0.4'
    - 'WAIT: 2'
    - 'SEND: &7'
    - 'SEND: &7          &7&lNext objective&f: enter the city.'
    - 'SOUND: BLOCK_NOTE_PLING,1,0.1'
    hologram:
      enabled: true
      y-position: 0.5
      lines:
      - '&b%npc_name%'
      - '&6&lCLICK'
```
### Values
- `enabled`: Represents whether or not the hologram is activated.
- `y-position`: Represents the height of the hologram from the player's head.
- `lines`: Represents hologram lines