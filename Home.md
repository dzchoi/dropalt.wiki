## 2. Custom key mappings
The keyboard firmware runs a Lua Virtual Machine (VM) that allows users to define custom key mappings and behaviors through user scripts. Scripts are compiled into bytecode using `daluac` and downloaded to the keyboard via `dfu-util`.



### 2.1. Setup

#### 2.1.1. Requirements
* `daluac`
* `dfu-util`

#### 2.1.2. Compilation
```
cd user_logic
daluac class.lua effect.lua lamp.lua keymap.lua export.lua >/tmp/bytecode.bin
```
```
$ daluac
Usage: daluac <script-file>...
       Compiles the script files (to stdout).
```
- Scripts are compiled in listed order.
- Each script is treated as an anonymous function and composed sequentially.
- Return values are passed as arguments to the next script.
- The first script receives the module name (`"keymap"`) as its only argument.
- The final script must return the interface functions (the keymap driver and the indicator lamp driver) in a table.

#### 2.1.3. Flashing
```
dfu-util -a0 -D /tmp/bytecode.bin
```



### 2.2. Writing Custom Scripts

#### 2.2.1. Keymap Module

The **Keymap module** is composed of several Lua scripts, each serving a specific purpose:

- **class.lua**  
  Provides the framework for defining custom keymaps and reusable classes.
- **effect.lua**  
  Framework for creating custom RGB lighting effects.
- **lamp.lua**  
  Framework for custom behaviors for indicator lamps events.
- **keymap.lua**  
  Contains user‑defined key mappings and RGB effects.
- **export.lua**  
  Exports the interface functions (keymap driver and lamp driver) to the firmware.

#### 2.2.2. Constructs to define custom keymaps

The firmware provides several constructs for defining custom key behaviors.  
These can be combined to create complex mappings such as Tap/Hold, Modifier conditions, or Sequences.

- **Lit(keyname)**  
  Represents a literal key.  
  ```lua
  Lit("ESC")   -- Escape key
  ```
  Refer to `usb/hid_keycodes.hpp` for all valid key names.

- **ModIf(modifier, whenTrue, whenFalse [, flavor])**  
  Conditional mapping based on whether a modifier is active.
  ```lua
  -- HOME behaves as END if FN is pressed, otherwise HOME
  mHome = ModIf(FN, Lit("END"), Lit("HOME"))
  ```

- **TapHold(tapKey, holdKey [, flavor])**  
  Defines behavior when a key is tapped vs. held.
  ```lua
  -- Tap `1` -> `1`, Hold `1` -> F1
  m1 = TapHold(Lit("1"), Lit("F1"))
  ```

- **TapSeq(key1, key2, ...)**  
  Defines sequential tap behaviors; key1 is sent on the first tap, key2 on the second tap, and so on.
  ```lua
  ```

#### 2.2.3. Assigning keymaps to key slots

  ```lua
  ```

- **Slot indices**  
  The PCB is inscribed with LED IDs, which serve as slot indices in the Lua scripts.  
  These indices are used to assign each keymap or indicator lamp.  

  ![Slot indices](images/slot_indices.png)

- **RGB LEDs**  
  The keyboard contains a total of **105 RGB LEDs**.  
  - LEDs **1–67** are located on the key slots.  
  - LEDs **68–105** represent the underglow lighting.

  ![RGB LEDs](images/rgb_leds.png)
