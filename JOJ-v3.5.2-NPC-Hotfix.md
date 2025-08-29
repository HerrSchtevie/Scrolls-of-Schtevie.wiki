# 🛠️ Fixing the Immersive Wench Blackface & Cicero Replacer Issues (JOJ 3.5.2)

> ⚠️ **Disclaimer:**  
> This guide is a **temporary workaround** for JOJ 3.5.2.  
> - It modifies your **NPC Output** and requires rerunning tools.  
> - Follow at your own risk — if something breaks, you’ll need to retrace your steps or wait for 3.6.0.  
> - Support for this fix will be **limited**, since these issues are already resolved in the upcoming update.  

---

## Introduction
On **08.28.2025**, I put out a Discord poll asking whether you all wanted me to release a quick hotfix or just wait patiently for **version 3.6.0** (coming in a few weeks). The overwhelming majority voted to wait for 3.6.0.  

That means there will be **no official hotfix update** this weekend. Instead, I’m posting this guide so that anyone who wants to patch things up right now can do so themselves.  

👉 What this guide accomplishes:
- Fixes the **Immersive Wenches** blackface and invisibility issues.  
- Fixes the **CiceReal Cicero Replacer** not applying correctly.  

This is a **temporary workaround**. Once **JOJ 3.6.0** releases, this guide will be **removed** since the fixes are already included in the new build.  

---

## The Issue
The problem comes from [Lein's Wench Replacer](https://www.nexusmods.com/skyrimspecialedition/mods/93016), which doesn’t play nicely inside an NPC2 merge. When merged, the Wenches may appear with **blackface** or even turn **invisible**.  

Through testing, we confirmed the issue disappears when Lein’s replacer is swapped out for [Modpocalypse NPCs - Immersive Wenches](https://www.nexusmods.com/skyrimspecialedition/mods/24904).  

This process also fixes the [CiceReal Replacer](https://www.nexusmods.com/skyrimspecialedition/mods/35381) so female Cicero works as intended.  

---

## ⚙️ Step 1: Prepare MO2
1. In MO2, go to the **Outputs** separator.  
2. **Disable** the mod:  
   - `JOJ - NPC Output`  
3. Create a new empty mod in the **Outputs** separator: 
   - Right click in the `Outputs` separator > hover over `All mods` > click `Create empty mod inside`  
   - Name it `My NPC2 Output` (or something similar).  
   - Place it directly **underneath** `JOJ - NPC Output`.  

<img width="396" height="461" alt="image" src="https://github.com/user-attachments/assets/c0e19046-8795-4214-b289-7563254e8d6b" />

---

## ⚙️ Step 2: Open NPC Plugin Chooser 2 (NPC2)
1. Launch **NPC2**.  
2. Let it fully load. You may see a warning about `RU - City Trees` — this is safe to ignore.  

<img width="1916" height="1037" alt="image" src="https://github.com/user-attachments/assets/e99b5361-558f-4099-a093-2c3994e9bd2d" />

---

## ⚙️ Step 3: Fixing the Wenches
1. Scroll through the NPC list until you find the **Wenches**.  
   - All **Immersive Wenches** are listed *above*.  
   - All **Deadly Wenches** are listed *below* (ignore these for now).  
2. Select one of the Wenches from the list.  
3. In the preview panel, find the blank mugshot labeled:  
   - `Modpocalypse NPCs - Immersive Wenches`  
4. **Right-click** the mugshot → choose **Select All from This Mod**.  
5. Confirm the popup by clicking **Yes**.  

<img width="1915" height="1038" alt="image" src="https://github.com/user-attachments/assets/26534599-de6b-4364-b36e-c81a50e2668f" />

<img width="828" height="821" alt="image" src="https://github.com/user-attachments/assets/a5d628fc-907c-4732-9330-c2855663e47e" />

<img width="487" height="199" alt="image" src="https://github.com/user-attachments/assets/44ac0ec0-a478-446a-8bfb-0623a30cce47" />


---

## ⚙️ Step 4: Fixing Cicero
If you prefer **Male Cicero**, you can skip this part.  

1. In the search bar (top left), type `Cicero`.  
2. You’ll see 6 entries:  
   - Ignore `DBCiceroHorse`.  
   - Focus on the 5 that just say `Cicero`.  
3. For one of these, click the blank mugshot labeled:  
   - `CiceReal Replacer`  
4. **Right-click** → choose **Select All from This Mod**.  
5. Confirm with **Yes** in the popup.  

<img width="1647" height="999" alt="image" src="https://github.com/user-attachments/assets/52e80168-ea0c-4d57-9b6a-376f7db316d2" />

---

## ⚙️ Step 5: Finishing Setup in NPC2
1. Go to the **Settings** tab in NPC2.  
2. Change only these settings:  
   - **Output Directory**: `My NPC2 Output` (or whatever you named the empty mod earlier).  
   - **Output Plugin Name**: `My NPC2 Merge` (or any name you’ll recognize).  
3. Do **not** change other settings unless you know what you’re doing.  

<img width="719" height="737" alt="image" src="https://github.com/user-attachments/assets/d5716403-b8c3-4d6a-9772-28568e5eccc9" />

---

## ⚙️ Step 6: Run the Tool
1. Go to the **Run** tab → click **Run Patch Generation**.  
2. Wait for the green progress bar to complete.  
   - When you see `Finished`, you’re done.  
3. Close NPC2.  

<img width="549" height="175" alt="image" src="https://github.com/user-attachments/assets/2e5e07c6-f501-47a1-9c8b-956d76059810" />

---

## ⚙️ Step 7: Organize in MO2
1. After closing NPC2, MO2 will reload.  
2. Click the **refresh button** (top left in MO2).  
3. Scroll to the `Outputs` separator of MO2. Your new mod (`My NPC2 Output`) will be there, disabled.  
4. **Enable it.**  

<img width="397" height="452" alt="image" src="https://github.com/user-attachments/assets/206e2d1b-b186-4b36-9dbc-7369ef826e1f" />

6. In the **plugins panel** (right side of MO2), find the plugin you just generated (e.g., `My NPC2 Merge.esp`).  
7. Drag this plugin into the **Outputs** group:  
   - Place it at the **top of the group**, just above:  
     - `Lord's Vision - Synthesis Terrain` (for Lord’s Vision profile)  
     - or `Performance - Synthesis Terrain` (for Performance profile).  

<img width="396" height="209" alt="image" src="https://github.com/user-attachments/assets/2c40f068-bc7e-421b-b426-ef040ffd10e3" />

8. **Disable all of the Outputs below** this merge output:  

<img width="404" height="209" alt="image" src="https://github.com/user-attachments/assets/673f344c-5e4c-41df-b606-de32754482a8" />

---

## ⚙️ Step 8: Run Synthesis
1. Run **Synthesis**.  
2. If you’re unsure how to use it, check the [Tool Running Guide](https://github.com/HerrSchtevie/Scrolls-of-Schtevie/wiki/JOJ-Tool-Running-Guide).  
3. Once Synthesis completes, **close it**.  
4. **Re-enable all the plugins** you disabled in Step 7.  

<img width="388" height="211" alt="image" src="https://github.com/user-attachments/assets/eb796be4-77ff-4a0e-991b-39af164132d7" />

---

## ✅ Done!
You’ve now rebuilt the NPC merge without Lein’s Wench Replacer and with CiceReal applied properly.  
- **Immersive Wench blackface** should be gone.  
- **Cicero female replacer** should now function correctly.  

This fix is temporary. Once **JOJ 3.6.0** is released, you won’t need this guide anymore. It will be removed since the fixes are already baked into the official update.  