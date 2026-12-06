# Puerta

Spanish (B1–B2) before YouTube/Instagram. An iOS Shortcuts gate sends you to this quiz; after N correct answers it runs the `Desbloquear` shortcut, which unlocks the app for 15 minutes.

Quiz: `https://stanlocht.github.io/puerta/?app=youtube` (params: `app`, optional `n` = correct answers needed).
Progress (spaced repetition, Leitner boxes) is stored in localStorage on the device.

## iPhone setup

### 1. Focus
Settings → Focus → new Focus **Leren**.

### 2. Shortcut `Desbloquear` (receives text input)
1. Date → Current Date
2. Format Date → ISO 8601
3. Save File → to `Shortcuts/puerta/unlock.txt`, Ask Where to Save **off**, Overwrite **on**
4. If *Shortcut Input* is `youtube` → Open App **YouTube**, Otherwise → Open App **Instagram**

### 3. Shortcut `Puerta` (receives text input: `youtube` / `instagram`)
1. Get File `puerta/focus.txt` (Error If Not Found **off**)
2. If File **does not contain** `on` → Stop This Shortcut
3. Get File `puerta/unlock.txt` (Error If Not Found **off**)
4. If File has any value → Get Dates from File → Get Time Between *Dates* and *Current Date* in **Minutes** → If < 15 → Stop This Shortcut
5. URL `https://stanlocht.github.io/puerta/?app=` + *Shortcut Input* → Open URLs

### 4. Automations (Shortcuts → Automation, all **Run Immediately**)
- **When Leren turns on** → Text `on` → Save File `puerta/focus.txt` (overwrite)
- **When Leren turns off** → Text `off` → Save File `puerta/focus.txt` (overwrite)
- **App: YouTube is opened** → Text `youtube` → Run Shortcut `Puerta` with Text
- **App: Instagram is opened** → Text `instagram` → Run Shortcut `Puerta` with Text

The 15-minute check prevents a loop when `Desbloquear` reopens the app.
