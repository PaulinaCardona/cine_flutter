# 🎬 CineFlutter — Catálogo de Películas

> Reto: "Mi Universo en Flutter" — Temática: Catálogo de Películas  
> Construido con **únicamente StatelessWidget**. Sin StatefulWidget ni setState.

---

## 📱 Pantallas

| # | Pantalla | Descripción | Widgets destacados |
|---|----------|-------------|-------------------|
| 1 | **SplashScreen** | Bienvenida con logo animado y carga automática | `Column`, `Container` con sombra, `CircularProgressIndicator` |
| 2 | **HomeScreen** | Lista principal con banner hero | `Stack`, `ListView.builder`, `Row`, `Expanded` |
| 3 | **DetailScreen** | Detalle completo de película | `Stack` + `Positioned`, `SingleChildScrollView`, `Image.network` |
| 4 | **FavoritesScreen** | Películas guardadas con estadísticas | `ListView.builder`, `GridView`, `Stack` decorativo |
| + | **GenresScreen** | Exploración por categorías | `GridView.builder`, scroll horizontal, `BottomSheet` |

---

## ✅ Requisitos cumplidos

### 1. Estructura y Navegación
- ✅ `Scaffold` en **cada pantalla** (AppBar, body, backgroundColor)
- ✅ **Únicamente `StatelessWidget`** — cero `StatefulWidget`, cero `setState`
- ✅ Navegación entre las 4 pantallas con `Navigator.push` / `Navigator.pop`
- ✅ Navegación automática de Splash → Home (Future.delayed)

### 2. Composición de Layouts
- ✅ `Column` con `mainAxisAlignment: MainAxisAlignment.center` (SplashScreen)
- ✅ `Column` con `crossAxisAlignment: CrossAxisAlignment.start` (HomeScreen, DetailScreen)
- ✅ `Row` con `mainAxisAlignment: MainAxisAlignment.spaceBetween` (HomeScreen, FavoritesScreen)
- ✅ `Container` con decoración: bordes, sombras, colores, borderRadius
- ✅ `Text`, `Image.network`, `Icon` para mostrar información y recursos visuales

### 3. Widgets Adicionales
- ✅ `SizedBox` para espacios fijos entre widgets (reemplaza Container vacíos)
- ✅ `ListView.builder` en HomeScreen y FavoritesScreen (lista desplazable)
- ✅ `Stack` + `Positioned` en HomeScreen (banner) y DetailScreen (header) — texto sobre imagen
- ✅ `Image.network` con `errorBuilder` y `loadingBuilder` para manejo de errores
- ✅ `LayoutBuilder` + `MediaQuery` para diseño responsivo sin overflow
- ✅ `Expanded` para distribución flexible de espacio

### 4. Documentación y Análisis
- Ver sección de jerarquía de widgets abajo ↓

---

## 🌳 Jerarquía de widgets — HomeScreen

La **HomeScreen** es la pantalla principal del catálogo. Su widget padre raíz es `Scaffold`.

```
Scaffold                                     ← PADRE RAÍZ
│
├── AppBar                                   ← Barra superior
│   ├── title: Row
│   │   ├── Container (logo rojo)
│   │   │   └── Icon (movie_filter)
│   │   ├── SizedBox
│   │   └── Text ("CineFlutter")
│   └── actions: [IconButton ❤, IconButton ☰]
│
└── body: Column                             ← Cuerpo principal
    │
    ├── [hijo 1] SizedBox → Stack            ← Banner Hero (texto sobre imagen)
    │   ├── Image.network                    │  imagen de fondo
    │   ├── Container (gradiente)            │  capa oscura encima
    │   ├── Positioned (izquierda-abajo)     │  texto superpuesto
    │   │   └── Column
    │   │       ├── Container (badge rojo)
    │   │       ├── SizedBox
    │   │       └── Text (título película)
    │   └── Positioned (derecha-arriba)      │  rating superpuesto
    │       └── Column [Icon ⭐, Text]
    │
    ├── [hijo 2] SizedBox → ListView.builder ← Chips de géneros (horizontal)
    │   └── Container (chip) × N
    │       └── Text (nombre género)
    │
    ├── [hijo 3] Padding
    │   └── Row (mainAxisAlignment: spaceBetween)
    │       ├── Text ("Todas las películas")
    │       └── Text ("8 títulos")
    │
    └── [hijo 4] Expanded                    ← Ocupa el espacio restante
        └── ListView.builder                 ← Lista desplazable de películas
            └── MovieCard (widget) × N       ← Widget reutilizable
                └── GestureDetector
                    └── Container (decorado con sombra)
                        └── Row
                            ├── SizedBox → Stack      ← Póster + badge favorito
                            │   ├── ClipRRect
                            │   │   └── Image.network
                            │   └── Positioned → Icon ❤
                            ├── SizedBox
                            └── Expanded
                                └── Padding
                                    └── Column (crossAxisAlignment: start)
                                        ├── Text (título)
                                        ├── SizedBox
                                        ├── Row [Icon, Text (director)]
                                        ├── SizedBox
                                        ├── Container (tag de género)
                                        ├── SizedBox
                                        └── Row (mainAxisAlignment: spaceBetween)
                                            ├── Row [Icon ⭐, Text rating]
                                            ├── Text (año)
                                            └── Text (duración)
```

**Widget padre:** `Scaffold`  
**Hijos directos del body:** `Column` con 4 hijos: el Stack (banner), el ListView horizontal (chips), el Row (título de sección), y el Expanded con ListView.builder.  
**Widget responsivo clave:** `Expanded` envuelve al `ListView.builder` para que ocupe exactamente el espacio restante de la pantalla sin causar overflow.

---

## 🗺️ Flujo de Navegación

```
SplashScreen
     │ (automático tras 2.5 seg con FadeTransition)
     ▼
HomeScreen ──────────────────────────────────────────┐
     │                                               │
     │ tap en película                 tap en ☰      │
     ▼                                 ▼             │
DetailScreen                      GenresScreen       │
     │ Navigator.pop                   │             │
     └─────────────────────────────────┘             │
                                                     │
     │ tap en ❤                                      │
     ▼                                               │
FavoritesScreen                                      │
     │ tap en película                               │
     ▼                                               │
DetailScreen                                         │
     └─────────────────────────────────────────────── ◄──
```

---

## 📂 Estructura del proyecto

```
cine_flutter/
├── lib/
│   ├── main.dart                  ← Punto de entrada, MaterialApp
│   ├── models/
│   │   └── movie.dart             ← Clase Movie (modelo de datos)
│   ├── data/
│   │   └── movies_data.dart       ← Lista de películas (datos constantes)
│   ├── widgets/
│   │   ├── movie_card.dart        ← Widget reutilizable: tarjeta de película
│   │   └── star_rating.dart       ← Widget reutilizable: estrellas de rating
│   └── screens/
│       ├── splash_screen.dart     ← Pantalla 1
│       ├── home_screen.dart       ← Pantalla 2
│       ├── detail_screen.dart     ← Pantalla 3
│       ├── favorites_screen.dart  ← Pantalla 4
│       └── genres_screen.dart     ← Pantalla bonus
├── pubspec.yaml
└── README.md
```

---

## 🚀 Cómo ejecutar

### En FlutLab (online)
1. Ve a [flutlab.io](https://flutlab.io) → **New Project** → **Hello World**
2. Copia cada archivo en la estructura mostrada arriba
3. Haz clic en **▶ Run**

### Local
```bash
flutter pub get
flutter run
```

---

## 🎨 Paleta de colores

| Variable | Hex | Uso |
|----------|-----|-----|
| Fondo principal | `#1A1A2E` | Fondo de todas las pantallas |
| Fondo secundario | `#16213E` | Cards, AppBar |
| Acento principal | `#E94560` | Botones, favoritos, badges |
| Texto secundario | `#8892B0` | Subtítulos, metadatos |
| Acento azul | `#0F3460` | Fondos de chips |

---

## 👨‍💻 Tecnologías

- **Flutter** SDK ≥ 3.0.0
- **Dart** (sin packages externos)
- Únicamente widgets del framework Flutter estándar
