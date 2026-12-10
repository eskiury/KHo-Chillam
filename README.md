# K'Ho Chillam

![Godot](https://img.shields.io/badge/Godot-478CBF?logo=godotengine&logoColor=white) ![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white)

A tower defense game our team made in three days with Godot and C# at the Global Game Jam 2026 (MálagaJam), where the theme was masks. The towers are masks: each one has an element (normal, fire, poison or ice) and a way of shooting (direct, bomb or rebound).

You can play it on [itch.io](https://f4loi.itch.io/kohchilam).

<p align="center">
  <img width="45%" alt="Gameplay" src="https://github.com/user-attachments/assets/cba69c14-759a-4e73-b889-5cdb080588d9" />
  <img width="45%" alt="Gameplay" src="https://github.com/user-attachments/assets/e1f3bfb0-3300-401e-8ae6-dc3ab8d78546" />
</p>

## What I did

I worked on the towers, the inventory and HUD, and the game design.

[`TowerBaseScene.cs`](src/Scripts/Game/Base/TowerBaseScene.cs) is the spot where a tower goes. Clicking an empty spot with a mask selected builds a tower there, and clicking a built one opens its stats panel. When a tower is built, it loads the 3D model for its mask and element and tints it with the element's material.

[`Hotbar.cs`](src/Scripts/Shop/Hotbar.cs) is the inventory. When you add a mask, it looks for another one of the same type and level and merges them into one a level higher, up to level 3. It checks again after every merge, so one new mask can set off a chain.

## Credits

Made by our team at the Global Game Jam 2026. Code comments are in Spanish.

Javier Escutia · [Portfolio](https://eskiury.github.io) · [LinkedIn](https://www.linkedin.com/in/javierescutia/)
