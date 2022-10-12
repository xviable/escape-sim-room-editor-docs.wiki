> [Logic Objects](https://github.com/xviable/escape-sim-room-editor-docs/wiki/Logic-Objects) > **Open Link**

---

# Open Link
Used to open a website link via the Steam Overlay. This Logic prop needs to be targeted directly by a button that the player presses ingame to prevent rooms from spamming players with links. There are only a few whitelisted websites you can link with this component and they are named below. If the link you pasted into the Link (Steam/Wiki) turns red once you click out of the field it means there is something wrong with it and the game will ignore the Open Link component and not open the link.
Intended purpose is for showing off your other created rooms, linking a guide to the current room or giving the players more information needed for a puzzle via a Wikipedia page.

<img src="https://user-images.githubusercontent.com/2043673/193337090-1fdb77df-912b-4797-8808-f8ca1e9cabec.png" width="700" />

### Properties
- **Link (Steam/Wiki)**

  Changes the website that the link will go to.

  **Allowed Links**
  - steamcommunity.com/
  - store.steampowered.com/
  - en.wikipedia.org/
  
  **Link Examples**
  - https://steamcommunity.com/app/1435790/workshop
  - https://en.wikipedia.org/wiki/Main_Page