This is for the people who want to capture their _**'now playing'**_ on _**OBS**_ or _**other streaming software**_

# Notes for both way
## 1. Notes
* _**Reload or Press [CMD(CTRL) + R] on the pop out window, If it's bugging**_
* [**Shortcuts works in both page.**](https://github.com/S4WA/SoundCloud-Player/wiki/Keyboard-Shortcuts-Cheat-Sheet#inside-of-the-extension-window)
* No need extra steps (adding sources on OBS) from next time. Just launch OBS and pop out the window.

## 2. Known Issues
* You have to keep showing the window otherwise the text scrolling animation pauses. (**= Can't minimize**)

***

# Using the Compact Display on the Main Page
## 1. Install the extension from [Chrome Webstore Page](https://chrome.google.com/webstore/detail/soundcloud-player/oackhlcggjandamnkggpfhfjbnecefej).
## 2. Pin the extension & Pop out the window.

![image](https://user-images.githubusercontent.com/24929259/197392502-f5966ec5-f455-4f49-a087-b51ea79a3105.png)

![image](https://user-images.githubusercontent.com/24929259/197392057-5890fae0-46b8-48c0-b2b5-8f3948854f79.png)

## 3. **Enable Compact Mode**
Go to **Settings page**, Click **Displays** -> **General** -> **Theme**, and **Select 'Compact' Theme**.

## 4. Window capture the **'[chrome.exe]: SoundCloud Player'**

![image](https://user-images.githubusercontent.com/24929259/197392187-20f837ca-d114-4d78-b28b-b4aa2dc3835e.png)

## 5. Trim the window on both OBS & Window itself.
Open **filters** for captured 'soundcloud player' **on OBS**.

Add ``Crop/Pad`` on **'Effect Filters'**.

Uncheck **Relative**.

Set X: ``0``, Y: ``30``, Width: ``265``, Height: ``67``.

![image](https://user-images.githubusercontent.com/24929259/197400685-0b2a6bb3-2223-43ed-9206-137be9ca1b58.png)

**If relative is enabled, You have to resize the window itself too.**

![image](https://user-images.githubusercontent.com/24929259/197392823-0854a14c-7724-44b9-933a-901a3dd72007.png)

## 6. Complete.
![image](https://user-images.githubusercontent.com/24929259/197392915-c77787b0-9610-4056-83bb-869fa3e87dd1.png)

_**Press [CMD(CTRL) + R] on the pop out window, If its style is bugging or something**_

***

# Using the green screen (SoundCloud Player Embed)
## 1. Pop out the window, Go to Settings page and Click 'Capture Me'
![image](https://user-images.githubusercontent.com/24929259/197404453-a36b3f1c-03b3-49ce-b7d0-f80ee1298fff.png)

## 2. Resize its window size
Keep resizing until you can see the red areas.
![image](https://user-images.githubusercontent.com/24929259/197404495-2cce42eb-ef23-4af5-a4eb-9e676c0e5c8d.png)

## 3. Capture the window(**'[chrome.exe]: SoundCloud Player Embed'**) on OBS & Trimming
Add a window capture, Select **'[chrome.exe]: SoundCloud Player Embed'** and Open **filters** of it.

Add ``Chroma Key`` on **'Effect Filters'**.

Then add ``Crop/Pad`` on **'Effect Filters'**.

Edit 'Crop/Pad', **Uncheck _'Relative'_**, Set X: ``0``, Y: ``46``, Width: ``1700``, Height: ``485``.


## 4. Complete
![image](https://user-images.githubusercontent.com/24929259/197404573-6642c4e9-e0ab-407a-ba00-2be5961663e0.png)

## 5. Note
Details for embed's appearance
Still applies | Ignores
--- | ---
Custom Font | Custom 'Track Display'

**Q. _Can you change its appearance?_**

**A. _No._**

