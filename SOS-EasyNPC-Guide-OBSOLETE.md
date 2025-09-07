# 🧑‍🎨 EasyNPC Customization Guide – Journals of Jyggalag

---

> ⚠️ **WARNING — OBSOLETE GUIDE** ⚠️  
>
> As of **Journals of Jyggalag v3.5.2**, this guide is **no longer in use** in ANY Scrolls of Schtevie modlists.  
>  
> SOS lists **no longer uses EasyNPC**. This guide remains here only as a **general reference** for anyone who still wishes to use EasyNPC on their own.  
>
> The current system is **[NPC Plugin Chooser 2](https://www.nexusmods.com/skyrimspecialedition/mods/157055)** by **Piranha91**.  
> Please refer to his official [README](https://github.com/Piranha91/NPC-Plugin-Chooser-2/blob/master/README.md) for full documentation and usage.  

---

Welcome, Champion of Order.

This guide walks you through how to **rebuild or customize your NPC appearance merge** using [EasyNPC](https://www.nexusmods.com/skyrimspecialedition/mods/56095). This tool gives you full visual control over how characters appear in your game.

---

## 🧠 What is EasyNPC?

EasyNPC is a GUI-based tool that lets you:

- Compare NPC overhauls side-by-side  
- Resolve mod conflicts easily  
- Generate your own merged plugin and FaceGen data  
- Eliminate blackface bugs and reduce plugin count  

---

## ✨ Why It’s Included

We understand that people will want to mod the list, and we try to make that process as easy as possible. At the same time, there’s a mutual understanding that while support may be available for **Rule 11** modifications, it is not guaranteed.  

That’s why all **Scrolls of Schtevie Modlists** include **all the NPC overhauls** used in the original merge. This gives you the freedom to:

- Use the default setup  
- Customize your aesthetics  
- Build your own merge safely  


---

### ⚠️ DISCLAIMER – Rule 11

> **You are modifying the modlist at your own risk.**

While support may be available on our [Discord](https://discord.gg/8ZCa7w8BZQ), we are not obligated to help troubleshoot issues resulting from custom edits.

---

> 💡 **Quick Tip:**  
> If you only want to add a replacer or two—or overwrite my choices—it’s often easier to simply place your replacer plugin *below* `NPC Appearances Merged.esp` in the **right plugin panel** of MO2, then rerun Synthesis. A guide for running Synthesis can be found in the [JOJ Tool Running Guide](https://github.com/HerrSchtevie/Scrolls-of-Schtevie/wiki/JOJ-Tool-Running-Guide). 
> If you plan to change a large number of NPCs or adjust multiple choices, please proceed with the full process below.

---

## 📸 Step 0: Install Mugshots for EasyNPC

### 📸 Step 0: (Optional) Add Mugshots for EasyNPC

EasyNPC works perfectly without mugshots — but having them makes it much easier to visually select NPC appearances during customization. If you’d like to add mugshots, follow these steps:

1. Download community-made mugshot packs from the following Nexus pages:
   - [SirLach's EasyNPC Mugshot Packs](https://www.nexusmods.com/skyrimspecialedition/mods/74398?tab=description)  
     *Includes mugshots for many major NPC overhauls used in JOJ.*
   - [Natural Lighting Mugshots (for EasyNPC)](https://www.nexusmods.com/skyrimspecialedition/mods/97595)  
     *Well-lit mugshots with a clean background for a variety of NPCs.*

2. Create the following folder structure inside your modlist tools directory:

`Journals of Jyggalag > tools > EasyNPC > Mugshots`

3. Extract all mugshot folders into the `Mugshots` folder. Make sure each folder name matches the mod/plugin name used in your load order.

> ⚠️ **Note:** Mugshots are not required for EasyNPC to function. They simply make it easier to preview NPC faces while customizing.

> 🎯 If you're adding your own NPC overhauls not included in JOJ, you'll need to find or generate mugshots for those separately.

---

## 🛠️ Step 1: Enable NPC Overhaul Mods

1. In **MO2**, scroll to the `Easy NPC` separator in the left panel.  
2. **Enable each mod one at a time, in order**, from top to bottom. Enabling mods one-by-one ensures the plugin order in the right panel mirrors the order of mods in the left panel, which helps preserve a clean and consistent plugin load order during the merge process.

![image](https://github.com/user-attachments/assets/fcfac2f5-6153-4a4e-99f9-54f7d82909c6)

3. In the right panel (Plugins), the plugins can just stay at the very bottom below `Outputs`:  

![image](https://github.com/user-attachments/assets/af811e84-4e57-49af-809b-502c252ae3b3)

---

## 🛹 Step 2: Clean Previous Merge

1. In the **right panel**, disable:  
   - `All Synthesis Patches, ParallaxGen.esp, PG_1.esp, Occlusion.esp, DynDOLOD.esp` *(temporarily)*

2. In the **left panel**, locate `JOJ - NPC Merge` under the `Outputs` separator  
   - Right-click > **Open in Explorer**  
   - Delete **everything inside the folder**  

3. Close and Reopen MO2 to fully refresh

---

## ▶️ Step 3: Run EasyNPC

1. Launch **EasyNPC** from the MO2 executable dropdown.
2. Let it fully load.
3. **Deselect all plugins**:  
   - Click the checkbox next to **"Load?"** (this will highlight all plugins), then press **Spacebar** to deselect everything (must be pressed more than once usually, you'll know it's working on it when the Easy NPC screen freezes while it loads).
4. Manually **reselect only the following plugins**:
5. Your plugin numbers may be **slightly different** from mine.  
   - This depends on what **you’ve done to modify the list**, or honestly, what **I’ve changed since writing this guide**.  
   - Either way, your numbers will still be **close enough to follow along**.

### 🧩 Core Skyrim & Creation Club Plugins
**Plugins 1–80**:
- `Skyrim.esm`
- `Update.esm`
- `Dawnguard.esm`
- `HearthFires.esm`
- `Dragonborn.esm`
- All **Creation Club content plugins**
- `_ResourcePack.esl`

### 🛠 Unofficial Patches
- `Unofficial Skyrim Special Edition Patch.esp` *(Plugin 87)*
- `Unofficial Skyrim Creation Club Content Patch.esl` *(Plugin 88)*

### 🧑‍🎤 NPC & Quest Mods
- `Legacy of the Dragonborn.esm` *(Plugin 124)*
- `3DNPC.esp` *(Plugin 129)*
- `Wyrmstooth.esm` *(Plugin 133)*
- `Immersive Wenches.esp` *(Plugin 205)*
- `Skyrim Extended Cut - Saints and Seducers.esp` *(Plugin 212)*
- `PAN_LamaesGaze.esp` *(Plugin 270)*
- `AI Overhaul.esm` *(Plugin 288)*  
  > ⚠️ **Do not** set this as the default data source for any NPCs.
- `Better Argonian Horns.esp` *(Plugin 441)*
- `Apex_Khajiit.esp` *(Plugin 1844)*
- `CS_Visions.esm` *(Plugin 2583)*
- `ICNs_ImmersiveCollegeNPCs.esp` *(Plugin 2620)*
- `Children of the Hist.esp` *(Plugin 3398)*
- `All TSOS, MOS, first 5 Project ja-Kha'jay esps, and Modpocalypse NPCs (v3) Immersive Wenches.esp` *(Plugins 3399 - 3415)*

### 🧝 NPC Overhauls & Replacers
- All plugins **below Plugin 3459 – `Occlusion`**  
  These will include all of your NPC overhauls and appearance replacers.  
  Your plugin numbers may differ slightly depending on which mods you're using.  
  If you followed all the instructions under **"Step 1: Enable NPC Overhaul Mods"**, they’ll all appear here.

---

> 🟡 **Note:**  
> If you see a **yellow warning icon** next to a plugin and you’re unable to enable it, **hover over the warning**. It will tell you what **master plugin** needs to be enabled in order to load it.
 
![easynpc3](https://github.com/user-attachments/assets/93e3ed5c-8104-4232-bec5-fd7315a16d21)
![easynpc4](https://github.com/user-attachments/assets/ba5eacbf-7f7f-47e1-8331-34726f336a12)
![image](https://github.com/user-attachments/assets/fbe84399-418d-4565-beff-b2d958a19b29)
![image](https://github.com/user-attachments/assets/813f9f98-0903-4d26-9454-62ae7d5f6a87)
![image](https://github.com/user-attachments/assets/74d70b3a-15be-4fec-85c4-ce8241e11231)
![image](https://github.com/user-attachments/assets/0e8bbb1e-55ec-426b-a48a-6c2840e85c8c)
![image](https://github.com/user-attachments/assets/e8c6ec4b-3d1a-4803-aa6e-5a2800ec409f)
![image](https://github.com/user-attachments/assets/389874b5-1bbd-4d2d-8c73-f4d193b4fd02)
![image](https://github.com/user-attachments/assets/a42ac1ef-467b-4119-8817-bf539d25f67a)
![image](https://github.com/user-attachments/assets/5e106055-30f7-4e0c-a5cb-63769caf8b7c)
![image](https://github.com/user-attachments/assets/a214731f-83be-4be8-a81d-897df91cb5d9)
![image](https://github.com/user-attachments/assets/c13ac653-99b1-4faa-9d60-7a8916340afc)
![image](https://github.com/user-attachments/assets/fba40b5c-d63b-4ae3-909a-752c8783ddad)
![image](https://github.com/user-attachments/assets/78805128-df04-4d5e-8dd3-c3ec74338e8a)

---

## 🎨 Step 4: Prepare and Build Your Profile

### 🧹 Maintenance Before Merge

Before editing any NPCs, you need to **clear out leftover data** from any previous merges:

1. Go to the **Maintenance** tab.
2. Select the following options:
   - ✅ Reset NPC Defaults  
   - ✅ Reset Face Selection  
   - ✅ Delete Logs  
   - ✅ Trim Autosave  

![image](https://github.com/user-attachments/assets/0ab2f1c2-dd21-43a6-b397-763bb62ad1be)

Once done, return to the **Profiles** tab to begin customizing your NPCs.

---

### 🧱 Building Your Profile

1. Navigate to the **Profiles** tab.
2. Scroll through the list of NPCs and choose the **face appearance** you prefer for each one.

> 🧩 You are free to **mix and match** appearances from any NPC overhaul in your load order.

---

### ⚡ Skip Manual Sorting with a Pre-Built Profile (Optional but Recommended)

If you want to **save time** and avoid manually sorting through hundreds of NPCs, you can use my included pre-built profile file:

This `.txt` file contains my default NPC appearance selections and will dramatically speed up the merge process.

---

### 📝 How to Use It:

1. In EasyNPC, go to the **Profiles** tab.
2. Click the **folder icon** in the **top-right corner** labeled **“Load Profile.”**
3. Select the included `JOJ NPC Merge Profile.txt` from
  
   ```
   Your Drive:\Journals of Jyggalag\tools\EasyNPC\JOJ - NPC Merge Profile.txt
   ```

---

This will load my curated selections for all NPCs, including:

- ✅ Proper default sources (no `AI Overhaul.esp` issues)
- ✅ Balanced visual selections
- ✅ Stability-tested configurations

Once it’s loaded, you’re free to make additional changes — just scroll through or **use the search** to find specific NPCs you want to alter by name.  
Any NPCs you don’t change will remain exactly as I’ve configured them in the profile.

> 🧠 Continue with the guide below for more on how to safely make changes without causing blackface or instability.

---

### 🧠 Understanding Sources

Each NPC has **two selectors**:

- 🔷 **Default Source (Blue Box)**  
  - Controls where the **AI/Dialogue, data assets, meshes/textures** come from.
- 👑 **Face Source (Green Crown)**  
  - Controls the actual **appearance** of the NPC (based on mugshots).

> ⚠️ **IMPORTANT:**  
> No NPC should ever have `AI Overhaul.esm` set as their **Default Source**.  
> This will cause blackface and other visual bugs. This is already done for you if you use my `JOJ - NPC Merge Profile.txt`

#### 🔍 To quickly find and fix this if you're not using my JOJ - NPC Merge Profile:

1. Click the **funnel icon** under the Profile tab.
2. In the search bar, enter: `default plugin: AI Overhaul`
3. This will filter the list to show **only NPCs** using `AI Overhaul.esm` as their **Default Source**.
4. For **every single NPC**, you must change the Default Source (Blue Box) to one of the following:
   - ✅ `Unofficial Skyrim Special Edition Patch.esp` *(preferred — this should be used whenever possible)*
   - ✅ `Skyrim.esm` *(only use this if USSEP is not available for that NPC)*

> ⚠️ **Important:**  
> **Every NPC in your list must use either `USSEP` or `Skyrim.esm` as their Default Source. Again, this is done for you if you use my JOJ - NPC Merge Profile**

![image](https://github.com/user-attachments/assets/2987257b-07a6-44e2-90d5-eef551e2bb78)

> 💬 **"Plugin not loaded"** warnings can be ignored unless you are actively editing that NPC.  
> These typically appear when mugshots don’t load, but they will not break your merge.

---

### 💾 Save Your Custom Profile

Once you're happy with your selections, it's a good idea to **save your NPC merge profile**.  
That way, if you want to make changes later, you can just reload your custom profile and continue — rather than building it from scratch or relying on mine again.

1. Click the **Save icon** in the **top-right corner** of the EasyNPC Profile tab.
2. Save the file as something like:  
   `My JOJ NPC Merge.txt` (you can name it whatever you want)
3. In the future, just click the **Load icon** to reload this file and make changes directly to your existing selections.

This is especially helpful if you're making small tweaks later on or revisiting your NPC setup after a long break.

> 💡 Pro tip: Save a copy before and after major changes, so you can revert easily if needed.

---

## 🛡️ Step 5: Build the Merge File

1. Go to the **Build** tab  
2. Review the **Alerts** tab:
   - Warnings about "suspicious masters" can typically be ignored unless you're encountering build errors
   - The Archive `Wintersun - Faiths of Skyrim - Textures.bsa`, alert can be safely disregarded.    
   - If any required NPC records are missing or unresolved, resolve those before continuing  

3. Under **Output Settings**:
   - **Mod Name**: `JOJ - NPC Merge`  
   - ✅ **Pack files into archives** (recommended)  
   - ✅ **Attempt conversion of wigs to head parts**  

4. When ready, click **Build** in the upper right corner  

![image](https://github.com/user-attachments/assets/5042fdf9-de20-4866-a8c9-4f02b3c65404)

---

## ✅ Step 6: Finalize and Organize

After the build completes, you'll get a success message:

> “Your NPC Merge is ready at:  
> `YourDrive:\Journals of Jyggalag\mods\JOJ - NPC Merge`

![image](https://github.com/user-attachments/assets/bb761581-0ad2-4eec-a5d3-74e2e1ec21ba)

---

### 📦 Post-Build Steps in MO2

1. **Close EasyNPC**
2. **Refresh** your MO2 panels (click the refresh icon or restart MO2)

---

You’ll now see **6 new plugins** added to your load order:

- `NPC Appearances Merged - Textures0.esp`  
- `NPC Appearances Merged - Textures1.esp`  
- `NPC Appearances Merged0.esp`  
- `NPC Appearances Merged1.esp`  
- `NPC Appearances Merged2.esp`  
- `NPC Appearances Merged.esp`

---

### 📁 Organize Your Merge Plugins

1. **Move all 6 plugins** into the `NPC Appearances` plugin group  
2. **Place them directly underneath** `Modpocalypse NPCs (v3) Immersive Wenches.esp` (you cannot move them higher than this)
3. Make sure they are ordered **exactly like this**:

![image](https://github.com/user-attachments/assets/2ded106e-834e-4fec-9152-b1ab36112833)

4. **Why some plugins are above and some are below the merge:**  
   - Plugins **above** `NPC Appearances Merged.esp` are **part of the merge file**, but must remain enabled so EasyNPC can fetch the correct resources from them.  
   - This is especially important for **beast race overhauls**.  
   - Certain plugins, like TSOS and MOS, caused errors when their master files were disabled. These errors were resolved by leaving them enabled **above** the merge file.  
   - Plugins **below** `NPC Appearances Merged.esp` are there specifically to **overwrite the merge data** with their own changes, or are patches for the Master plugins.

---

### ❌ Final Cleanup (IMPORTANT)

Once the new merge is active:

- **Disable ALL mods under the EasyNPC separator**  
  These were only needed for the merge. Leaving them enabled will cause plugin duplication, blackface bugs, and instability.

![image](https://github.com/user-attachments/assets/a4846cf5-7f56-4086-8aa5-cc1d439b738e)
  
---

### 🛠 EasyNPC Debug (Required After Merge)

Once your new NPC merge is built and organized, you must run **EasyNPC Debug** to resolve FaceGen conflicts.

1. Launch **EasyNPC Debug** from the MO2 executables dropdown.

![image](https://github.com/user-attachments/assets/e764f866-c6f3-474a-8c8e-c5287a55cc66)

2. Allow it to fully load.
2. In the yellow box labeled **"Conflicting overrides detected"**, click the dropdown.
4. Click the **red "Apply Workaround"** button.

![image](https://github.com/user-attachments/assets/ef902be8-5c0e-4233-bfcf-e503fbbd9a3a)

5. Wait for the process to complete, then close the window.

![image](https://github.com/user-attachments/assets/693a78d9-d6ea-45a1-bceb-3cb7bffc8697)

> ⚠️ **This step is required.**  
> Skipping it may lead to blackface bugs, mismatched NPC data, or missing headparts in-game.

---

### ✅ Final Steps

1. **Rerun Synthesis** after your new EasyNPC merge is complete and the debug fix has been applied.  
   📘 *See my [Tool Running Guide](https://github.com/HerrSchtevie/Scrolls-of-Schtevie/wiki/JOJ-Tool-Running-Guide) for instructions on how to rerun Synthesis.*
2. Don’t forget to **re-enable all plugins** in the `Outputs` plugin group once everything else is complete!

![image](https://github.com/user-attachments/assets/9ad9d6dc-eb46-4871-9188-559e7ff84bf7)

---

## 🗞️ Conclusion

You're done!

Your NPCs are now fully customized with FaceGen data, clean plugin architecture, and no blackface bugs.

### 🔥 REMINDER – RULE 11

You chose to modify the modlist:

- You are responsible for any issues this causes  
- Re-read this guide carefully if something breaks  
- Support is not guaranteed

---

Thanks for taking the time to customize your experience — that’s the spirit of modding. Enjoy your tailored adventure in the Journals of Jyggalag. 👑

-Herr Schtevie
![Jyggalag red](https://github.com/user-attachments/assets/16abb99e-2b78-45b9-8896-4969ebd1e38d)