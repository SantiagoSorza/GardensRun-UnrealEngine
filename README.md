# Garden's Run

Videojuego top-down de captura y recoleccion, con estetica chibi low-poly. El jugador representa en Sam, que debe recuperar las frutas y verduras que escaparon.

# Detalles técnicos
Motor: Unreal Engine 5.8.4
Lenguaje: Blueprints (sin C++)
Plataforma objetivo: PC (Steam)
Modo de juego: Un jugador
Niveles: `Lvl_TopDown` (tutorial) y `Lvl_Game` (principal)

# Plugins y dependencias

Aura (asistente de IA para Unreal Engine, de Ramen): Apoyo con IA en el desarrollo dentro del editor
Enhanced Input: Controles (`IMC_Default` e Input Actions) 
UMG (Unreal Motion Graphics, integrado en el motor): HUD y tienda 

# Requisitos de Aura

Windows 10/11 de 64 bits
Cuenta de Aura (gratuita)

# Cómo abrir el proyecto

1. Instalar Unreal Engine 5.8 desde Epic Games Launcher
2. Abrir el archivo `.uproject` del proyecto
3. Abrir el nivel `Lvl_TopDown`
4. Presionar Play

# Controles

Moverse: WASD
Interactuar: E
Succionar y usar tijeras: Clic izquierdo
Protegerse con la pala: Clic derecho
Jetpack: Espacio 
Inventario: Tab 

## Blueprints principales


`BP_TopDownCharacter`: Personaje del jugador
`BP_InventoryComponent`:Inventario
`BP_NPC`: Base de las frutas
`BP_Cofre`: Cofres y recompensas
`BP_CebollaLarga`: Mini jefe
`BP_Tienda` Y `WBP_Tienda`: Tienda de mejoras
`WBP_HUD`: Interfaz en pantalla
`BP_SaveGame`: Guardado de partida
`BPI_Interact`: Interfaz de interaccion

# Equipo

- Karen Sofia Sarmiento Duarte
- Daniel Alejandro Rodriguez Astaiza
- Karol Juliana Bolivar Nieves
- Santiago Sorza Gonzalez

Ingenieria Multimedia, Universidad de Boyaca. Tunja, 2026.
