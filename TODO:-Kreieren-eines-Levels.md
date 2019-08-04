# Wie erstelle ich ein neues Level, mit NPCs und Dialogen
#### Stand 08/2019

Das Spiel besteht wie schon beschrieben aus der Interaktion mit der Spielwelt (statische und bewegliche Informationsquellen). Der Level-Designer muss diese nun im Spiel platzieren:

### Platzieren statischer Info-Objekte
Ein statische Info-Objekt ist erstmal nur ein Primitive `Capsule` oder `Sphere`.  `Material`, `Filter` sowie `Renderer` sind zu löschen. Einzufügen sind die 2 Skripte:
- `Capsule Collider Info.cs`
- `Artifact Dialog Manager.cs`