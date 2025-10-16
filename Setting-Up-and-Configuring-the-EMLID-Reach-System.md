## Overview
This guide walks you through the setup and configuration of the **EMLID Reach RS2+** and **RS3** devices for field data collection.  
It is designed for technicians and researchers working in environmental or geospatial monitoring projects.

You’ll learn how to:

- Prepare the equipment and site
- Set up the base (RS2+)
- Configure the rover (RS3)
- Create or load a survey project
- Import and export geospatial data

---

## Step 1: Prepare the Site

Before setting up the equipment:

1. Choose a **high, unobstructed location** (no trees, power lines, or poles).
2. Place a **stake** flush with the ground and mark the center with a nail.
3. If returning to a previous site, locate the exact point using the saved coordinates.

> **Tip:** Consistent placement ensures accuracy in repeated surveys.

---

## Step 2: Set Up the EMLID Reach RS2+ (Base)

1. Mount the **tripod**, **leveling base**, and **rotating adapter** on the stake.  
2. Use the **optical sight** to align with the center nail.  
3. Adjust the tripod legs and leveling screws until the **bubble level is centered**.  
4. Attach the **15 cm extension tube** and place the **RS2+ receiver** on top.  
   - Ensure the antenna is connected to the port labeled **“LORA.”**
5. Power on the RS2+ by holding the **Power button** until all indicator lights (Wi-Fi, SIM) turn on.
6. Measure the **antenna height** (from ground nail to top of the extension tube) and record it.
7. Connect your phone to the RS2+ Wi-Fi network (e.g., “Reach:18”).

---

## Step 3: Configure the RS2+ Base Settings

### A. When revisiting a known site:
1. Open the **EMLID Reach app** and refresh the device list.  
2. Go to **Base Settings → Coordinate Input Method → Manual**.  
3. Enter the measured **antenna height** (e.g., `1.68s` m).  
4. Input the previously saved **latitude, longitude, and altitude** coordinates.  

![emlid_poner_coordenadas](https://github.com/user-attachments/assets/41e8ad96-ae44-4e28-865e-6d0a0cbe7e86)


5. Save the configuration.

### B. When setting up a new site:
1. Open the **EMLID Reach app** and select **Base Settings**.  
2. Choose **Averaging Method: Single (SINGLE)**.  
3. Enter the antenna height.  
4. Set the **Averaging Time** to 45 seconds or 1 minute.  

![emlid_tiempo](https://github.com/user-attachments/assets/c22e8a3c-1be3-40e6-b708-fb51e4b0def4)


5. Once coordinates appear, **take a screenshot** or **note them down** for future reference.

![emlid_mediasingle](https://github.com/user-attachments/assets/48cbb4fe-aebd-4b99-a7b5-ee096a54de8b)


> **Note:** The PDOP value should remain below 2. High values indicate signal interference (trees, clouds, rain, or nearby structures).

---

## Step 4: Set Up and Configure the EMLID Reach RS3 (Rover)

1. Assemble the **yellow survey pole** and attach the **RS3 receiver** on top.  
2. Connect the antenna to the **“LORA”** port.  
3. Mount the **mobile phone holder** on the pole (same direction as the indicator lights).  
4. Power on the RS3 and wait until all lights are steady.  
5. On your phone, look for the Wi-Fi network labeled with “52” (RS3).  
6. If not visible, open the **EMLID app** and refresh until the RS3 appears.  
7. Enable the **Wi-Fi hotspot** in the RS3 settings.  
8. Once connected, wait for the message *“Tilt Compensation Ready.”*  
   - This indicates the receiver is calibrated and ready to use.

---

## Step 5: Create or Load a Survey Project

1. In the app, go to **Survey → Projects**.  
2. To create a new project:
   - Tap **“+”**, name the project, and enter the author name.  

![emlid_proyecto](https://github.com/user-attachments/assets/f99ac294-4d11-4932-bb0e-e34e60b9ced6)

   - Select the coordinate system (e.g., `ITRF2008 / UTM Zone 14N`).  

![emlid_itrf](https://github.com/user-attachments/assets/85c3faec-8a7d-47ff-a26e-607efadccb5c)

   - Choose the vertical datum (e.g., `Mexico GGM10 height`).  

![emlid_altura](https://github.com/user-attachments/assets/bdb4ec0a-a8ee-4b54-936e-711e5640cfa3)

   - Save.  
3. To reuse an existing project, select it from the list.

---

## Step 6: Import and Export Data

### Import existing points:
1. In your project, tap the three-dot menu (**⋮**) → **Import**.  
2. Choose the file format (`.KML`, `.SHP`, etc.).  
3. The imported points will appear on the map.

### Export collected points:
1. Tap the three-dot menu (**⋮**) → **Export**.  
2. Select the desired format (`.CSV`, `.KML`, `.SHP`).  

> **Pro Tip:** Keep consistent file naming (e.g., `ProjectName_Date_Format`) for easy retrieval.

---

## Step 7: Using the Rover in the Field

### To stake out (reposition a known point):
1. Select a point and tap **Stake Out**.  
2. Follow the on-screen directional arrows.  
3. Hold the pole upright, facing the indicator lights for orientation.

### To record a new point:
1. Tap the **“+”** icon, name the point, and press **Save**.  
2. Ensure the pole’s bubble level is centered.  
3. Add a short description (e.g., “Tree Plot A1”).  

> **Note:** Keep the tilt compensation active for maximum positional accuracy.

---

## Tools and Technologies Used

- **MadCap Flare** — for content structuring and single-sourcing documentation.  
- **Confluence** — for collaborative editing and publishing.  
- **GitHub Pages & Markdown** — for version control and public documentation display.  
- **Figma / Draw.io** — for diagrams and equipment setup illustrations.  

---

## Related Resources

- [Emlid Reach RS2+ User Manual](https://docs.emlid.com/reachrs2/)  
- [Emlid Reach RS3 Documentation](https://docs.emlid.com/reachrs3/)  