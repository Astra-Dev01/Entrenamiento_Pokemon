# ⚡ Entrenamiento Pokémon – Lógica de la Aplicación

Aplicación de **consola en Python** que simula la gestión del entrenamiento de un Pokémon. El entrenador administra la energía de su Pokémon mediante un menú: entrenar, curar, combatir y consultar estadísticas.

## 📌 Descripción

Proyecto introductorio de lógica de programación. Practica el uso de funciones, el control de estado (energía, nivel y victorias), estructuras de decisión y un menú interactivo dentro de un ciclo principal.

## 🎮 Menú principal

```
1. Entrenar
2. Curar
3. Combatir
4. Ver estadísticas
5. Salir
```

## 📜 Reglas del juego

El entrenador ingresa su nombre y comienza con **100 de energía**, **nivel 1** y **0 victorias**.

| Opción | Acción | Efecto |
|---|---|---|
| **1. Entrenar** | Entrena al Pokémon | −5 energía, +1 nivel |
| **2. Curar** | Restablece la energía | Energía vuelve a 100 |
| **3. Combatir** | Participa en un combate | Requiere al menos 5 de energía: −5 energía y +1 victoria; si no alcanza, el combate se pierde |
| **4. Ver estadísticas** | Muestra el estado actual | Entrenador, energía, nivel y victorias |
| **5. Salir** | Finaliza el programa | Muestra un resumen final |

## 🧩 Diseño

- **Estado**: `nombre_entrenador`, `energia`, `nivel` y `combates_ganados`.
- **Funciones por responsabilidad**: `mostrar_menu`, `entrenar_pokemon`, `curar`, `participar_en_combate`, `ver_estadisticas`, `salir` y `resumen_final`.
- **Ciclo principal** (`main`) que muestra el menú y procesa la opción con `match/case` hasta que el usuario elige salir.

## 📁 Estructura del repositorio

| Archivo | Descripción |
|---|---|
| `Entrenamiento_Pokemon.py` | Código fuente de la aplicación. |

## 🛠️ Tecnologías

- Python 3.10 o superior (usa `match/case`)

## 🚀 Cómo ejecutarlo

1. Clona el repositorio:
```bash
   git clone https://github.com/Astra-Dev01/Entrenamiento_Pokemon.git
   cd Entrenamiento_Pokemon
```
2. Ejecuta el programa:
```bash
   python Entrenamiento_Pokemon.py
```

## 🔮 Posibles mejoras

- Validar la entrada del menú (hoy un texto no numérico detiene el programa).
- Permitir varios Pokémon con sus propios atributos (tipo, nivel, energía).
- Combates con resultado variable (rival, daño, azar) en lugar de victoria fija.
- Curación gradual y límite de entrenamientos por energía.
- Separar la lógica en clases (`Entrenador`, `Pokemon`).

## 👤 Autor

Desarrollado por [Astra-Dev01](https://github.com/Astra-Dev01).
