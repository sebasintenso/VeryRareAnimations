# VeryRareAnimations (Fabric, Minecraft 1.21.11 y 26.2)

animaciones que queria dsd hace tiempo lol

Mod cliente que anima al jugador con animaciones Bedrock (`*.animation.json`, con Molang).
Funciona con skins custom, capas de la skin, armadura y capas.

Necesita: Fabric Loader 0.18.1 o más nuevo y Fabric API para 1.21.11. Java 21.

Compilar: sube el proyecto a GitHub (la pestaña Actions lo compila) o ejecuta `gradle build` con JDK 21.
Las animaciones están en `src/main/resources/assets/veryrareanimations/animations/`.
Un resource pack puede reemplazarlas con el mismo nombre de carpeta `assets/veryrareanimations/animations/`.

## Dos versiones
- Raíz del repositorio: Minecraft 1.21.11 (Java 21).
- Carpeta `mc-26.2/`: Minecraft 26.2 (Java 25, Fabric Loader 0.20.1+).
El workflow compila las dos y deja un .jar de cada una en Artifacts.
