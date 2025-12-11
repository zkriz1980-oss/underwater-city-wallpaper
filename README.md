# Underwater City Live Wallpaper — Starter Scripts

This starter contains **Unity C# scripts** and a **JSON schedule** you can drop into any Unity project (2021–2023 LTS). 
It assumes **Built-in RP or URP** (no URP-only APIs used here).

## What’s inside
- `Assets_AddToYourProject/Scripts/TimeOfDay.cs` — drives sun rotation + day length
- `Assets_AddToYourProject/Scripts/CityZones.cs` — simple zone registry and random targets
- `Assets_AddToYourProject/Scripts/Pedestrian.cs` — lightweight NavMeshAgent walker
- `Assets_AddToYourProject/Scripts/SharkEventScheduler.cs` — triggers events from JSON
- `Assets_AddToYourProject/Scripts/SharkManager.cs` — spawns/moves sharks (stubbed steering)
- `Assets_AddToYourProject/Scripts/CrowdPanicManager.cs` — toggles panic on nearby agents
- `Assets_AddToYourProject/Config/shark_schedule.json` — sample schedule (editable)

## Quick import
1. Create/open your Unity **3D (URP or Built-in)** project.
2. Copy the **Assets_AddToYourProject/** folder into your project’s **Assets/** folder.
3. In Unity: 
   - Add a **Directional Light** (assign to `TimeOfDay.sun`).
   - Add an **Empty GameObject** → attach `TimeOfDay`, `SharkEventScheduler`.
   - Create a `CityZones` singleton in scene and define a few BoxColliders as zones.
   - Bake a **NavMesh** (Window → AI → Navigation) for sidewalks.
   - Prepare simple prefabs: **Pedestrian** (NavMeshAgent + Animator), **Shark** (Rigidbody).
   - Assign references in `SharkManager` and `CrowdPanicManager`.
4. Press Play: you should see pedestrians walking and shark events at scheduled times.

## Note about Live Wallpaper
This pack does **not** include Android wallpaper glue yet. Build and test the scene first. 
When ready, export as Android, then embed in a WallpaperService.
