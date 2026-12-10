# PlateRunner for Home Assistant

This repository lets Home Assistant install [PlateRunner](https://platerunner3d.com), a print farm
dashboard for hobbyists and small sellers with a few 3D printers.

It holds only the description Home Assistant needs. PlateRunner itself is downloaded as a ready-built
image for Raspberry Pi (arm64) and PC (amd64).

## Install

Home Assistant calls these "apps" (they were called "add-ons" before 2026).

1. In Home Assistant, go to **Settings** > **Apps** and select **Install app**.
2. Open the menu in the top right and select **Repositories**.
3. Paste `https://github.com/Robhoul1405/platerunner-addons` and select **Add**.
4. Find **PlateRunner** in the list, select it, then **Install**.
5. Select **Start**, then open **PlateRunner** from the sidebar. Choose a password when asked, then add your printers under **Settings**.

© 2026 Robs 3D Works. All rights reserved.
