<p align="center">
  <img src="docs/images/banner.webp" width="860" alt="MagiPlant">
</p>

<h3 align="center">Grow it by day. Guard it by night.</h3>

<p align="center">A tower defence game about keeping one plant alive.</p>

<p align="center">
  <img src="https://img.shields.io/badge/play-in%20your%20browser-7bc043?style=flat-square" alt="Play in your browser"> 
  <img src="https://img.shields.io/badge/made%20with-Unity%206-3f8ef0?style=flat-square" alt="Made with Unity 6"> 
  <img src="https://img.shields.io/badge/began%20at-a%2036--hour%20game%20jam-f08a2c?style=flat-square" alt="Began at a 36-hour game jam">
</p>

<p align="center">
  <a href="https://jlords32.itch.io/magiplant"><b>Play the jam demo</b></a> &nbsp;&bull;&nbsp;
  <a href="#how-it-plays">How it plays</a> &nbsp;&bull;&nbsp;
  <a href="#open-it-in-unity">Open it in Unity</a> &nbsp;&bull;&nbsp;
  <a href="#folders">Folders</a> &nbsp;&bull;&nbsp;
  <a href="#credits">Credits</a>
</p>

<p align="center">
  <img src="docs/images/play.webp" width="720" alt="Towers along a lit path at night">
</p>

<p align="center"><sub>Towers lighting the path at night.</sub></p>

MagiPlant began at the UTS TechFest 2025 Game Jam, where a team of three had 36 hours to build it. The [jam demo](https://jlords32.itch.io/magiplant) runs in the browser. This repository is the Unity project.

## How it plays

| | |
| --- | --- |
| **Day** | Water your plant to help it level up |
| **Night** | No more watering. Enemies come along the paths |
| **Water and sunlight** | The two things you spend |
| **Towers** | Single shot, double shot and sniper |
| **Buildings** | A water generator keeps water coming in |

## Open it in Unity

You need Unity 6000.1.8f1.

```sh
git clone https://github.com/MeNMaHomies/MagiPlant.git
```

Add the folder in Unity Hub, then open `Assets/Scenes/__OFFICIAL__/Main Menu.unity` and press Play.

## Folders

| Folder | What is in it |
| --- | --- |
| `Assets/Scripts/Managers` | Waves, building, tiles, time, score and sound |
| `Assets/Scripts/Tower` | Aiming, attack patterns and projectiles |
| `Assets/Scripts/Enemies` | Moving, attacking and animation |
| `Assets/Scripts/Algorithms` | A* path finding and its priority queue |
| `Assets/Scripts/Player` | The plant and how it grows |
| `Assets/ScriptableObjects` | Numbers for towers, enemies and buildings |
| `Assets/Scenes/__OFFICIAL__` | The scenes that ship |

## Credits

- Enemies from **32rogues** by Seth Boyles
- Herbs from **Herbs Pack 32x32** by SirCatIsCat
- **World of Solaria** crops demo
- Music: Forest Ambient by 16Pixel and Apple Cider by Zane Little Music
- Sounds: crop harvest by the Blender Foundation, water splash by Michel Baradari and level up by wobbleboxx

These belong to the people who made them and keep their own terms.
