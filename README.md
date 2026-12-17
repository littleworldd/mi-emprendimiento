<div align="center">

<img src="docs/img/banner.jpg" alt="Mi Emprendimiento: app Android para pequeños negocios" width="100%">

# Mi Emprendimiento

**App Android para llevar las ventas, gastos, fiados e inversión de un pequeño emprendimiento, desde el celular y sin internet.**

[![Compilar APK](https://github.com/littleworldd/mi-emprendimiento/actions/workflows/compilar-apk.yml/badge.svg)](https://github.com/littleworldd/mi-emprendimiento/actions/workflows/compilar-apk.yml)
[![Última versión](https://img.shields.io/github/v/release/littleworldd/mi-emprendimiento?label=versi%C3%B3n&color=D81B60)](https://github.com/littleworldd/mi-emprendimiento/releases/latest)
[![Licencia: Todos los derechos reservados](https://img.shields.io/badge/licencia-todos%20los%20derechos%20reservados-red)](LICENSE)
![Android 8+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?logo=gradle&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

[**📥 Descargar APK**](https://github.com/littleworldd/mi-emprendimiento/releases/latest/download/MiEmprendimiento.apk) ·
[**🎞️ Ver presentación**](https://littleworldd.github.io/mi-emprendimiento/) ·
[**📄 Presentación en PDF**](docs/Presentacion-Mi-Emprendimiento.pdf)

</div>

---

## 📌 Sobre el proyecto

**Mi Emprendimiento** nació para resolver un problema concreto: la dueña de un pequeño emprendimiento necesitaba saber cuánto vendía, cuánto gastaba, quién le debía y si ya había recuperado lo invertido, sin depender de cuadernos ni de planillas complicadas.

La app está pensada para una usuaria real y no técnica: lenguaje cotidiano, botones grandes, todo en español y **ningún dato sale del teléfono** (la app ni siquiera pide permiso de internet).

## ✨ Funcionalidades

| | Funcionalidad | Detalle |
|---|---|---|
| 🛍️ | **Ventas** | Varios productos por venta (cantidad × precio), total automático y pago en efectivo, transferencia o fiado. |
| 📒 | **Deudas (fiados)** | Nombre del cliente obligatorio; al pagar se registra el método y la fecha del pago. |
| 🧾 | **Gastos** | Tipos de gasto editables y líneas de lo comprado con total calculado. |
| 📈 | **Ganancia** | Ganancia = ventas − gastos, por mes o del historial completo. |
| 💰 | **Inversión** | Se registra aparte y se muestra el porcentaje recuperado. |
| 📊 | **Reportes** | Ranking de productos (por unidades o por dinero), comparación de hasta 4 productos en los últimos 6 meses, gastos por tipo y ganancia mensual. |
| 💾 | **Respaldo** | Copia automática cada 30 días en Excel (`.xlsx`) y `.json` en *Descargas*, exportación manual y restauración desde `.json`. |
| ⚙️ | **Personalizable** | Productos, precios, tipos de gasto y nombre de la dueña editables. |

## 📱 Capturas

<div align="center">

| Inicio | Ventas | Nueva venta | Gastos |
|:---:|:---:|:---:|:---:|
| <img src="docs/img/01-inicio.jpg" width="200"> | <img src="docs/img/02-ventas.jpg" width="200"> | <img src="docs/img/03-nueva-venta.jpg" width="200"> | <img src="docs/img/04-gastos.jpg" width="200"> |
| **Reportes** | **Deudas** | **Inversión** | **Respaldo y Excel** |
| <img src="docs/img/05-reportes.jpg" width="200"> | <img src="docs/img/07-deudas.jpg" width="200"> | <img src="docs/img/08-inversion.jpg" width="200"> | <img src="docs/img/09-respaldo.jpg" width="200"> |

<sub>Capturas con datos de ejemplo.</sub>

</div>

## 🛠️ Tecnologías y lenguajes

| Lenguaje | Uso en el proyecto | % del código* |
|---|---|---:|
| **JavaScript** | Lógica de la app, cálculos, reportes y generador de Excel propio | ~75 % |
| **CSS** | Diseño móvil, componentes y animaciones | ~13 % |
| **Java** | Contenedor Android (WebView), guardado de datos y manejo de archivos | ~11 % |
| **HTML** | Estructura de la interfaz | ~1,5 % |

<sub>* Según el análisis de lenguajes de GitHub.</sub>

**Plataforma y herramientas:** Android SDK (minSdk 26 · targetSdk 34 · compileSdk 35), WebView, Gradle, GitHub Actions (CI/CD) y GitHub Releases.

## 🏗️ Arquitectura

App **híbrida**: la interfaz está hecha con tecnologías web y corre dentro de un contenedor Android nativo escrito en Java. Ambos se comunican mediante un puente `@JavascriptInterface`.

```mermaid
flowchart TB
    subgraph UI["Interfaz · HTML + CSS + JavaScript"]
        A[index.html] --> B[app.js<br/>vistas, cálculos, reportes]
        B --> C[xlsx.js<br/>generador de Excel]
    end
    subgraph NATIVO["Contenedor Android · Java"]
        D[MainActivity<br/>WebView]
        E[Puente AndroidApp<br/>loadData · saveData · saveFile · shareFile]
    end
    subgraph DATOS["Almacenamiento local"]
        F[(datos.json<br/>+ datos.prev.json)]
        G["Carpeta Descargas<br/>respaldos .xlsx y .json"]
    end
    B <-->|JavascriptInterface| E
    D --- E
    E --> F
    E --> G
```

### Decisiones técnicas destacadas

- **Privacidad por diseño:** sin permiso de internet; la WebView bloquea cualquier página externa.
- **Guardado a prueba de fallos:** escritura atómica (archivo temporal + renombrado) y copia previa por si el archivo principal se daña.
- **Excel sin dependencias:** `xlsx.js` arma el archivo `.xlsx` desde cero (ZIP + CRC32 + XML de Office Open XML), con formatos de dinero, fecha y porcentaje.
- **Actualizaciones sin pérdida de datos:** el APK se firma siempre con la misma llave, así cada versión se instala sobre la anterior.
- **CI/CD:** cada cambio en `main` compila el APK y lo publica como Release; el enlace de descarga apunta siempre a la última versión.

## 🚀 Instalación

> ⚠️ **Solo para uso autorizado.** Estas instrucciones documentan cómo se instala y compila el proyecto, pero no otorgan permiso para hacerlo. Descargar, instalar, compilar o usar esta app requiere autorización escrita del autor (ver [LICENSE](LICENSE)).

### Usar la app
1. Desde un celular Android, descarga el [**APK más reciente**](https://github.com/littleworldd/mi-emprendimiento/releases/latest/download/MiEmprendimiento.apk).
2. Ábrelo y acepta instalar apps de origen desconocido si el teléfono lo pide.
3. Para actualizar, instala la nueva versión encima: los datos se conservan.

### Compilar desde el código
Requisitos: **JDK 17** y **Android SDK**.

```bash
git clone https://github.com/littleworldd/mi-emprendimiento.git
cd mi-emprendimiento
./gradlew assembleRelease
# APK en app/build/outputs/apk/release/app-release.apk
```

> 💡 Para probar solo la interfaz, abre `app/src/main/assets/index.html` en el navegador: sin el puente Android, la app guarda los datos en `localStorage`.

## 📂 Estructura del proyecto

```text
mi-emprendimiento/
├── .github/workflows/
│   └── compilar-apk.yml          # CI/CD: compila y publica el APK
├── app/
│   ├── build.gradle              # Configuración Android y firma
│   └── src/main/
│       ├── AndroidManifest.xml   # Sin permiso de internet
│       ├── assets/
│       │   ├── index.html        # Estructura de la interfaz
│       │   ├── app.js            # Lógica, vistas y reportes
│       │   ├── estilos.css       # Estilos móviles
│       │   └── xlsx.js           # Generador de Excel propio
│       ├── java/cl/susana/emprendimiento/
│       │   └── MainActivity.java # WebView + puente JS ↔ Android
│       └── res/                  # Ícono, textos y tema
└── docs/                         # Presentación (GitHub Pages), PDF y capturas
```

## 👤 Autor

**Juan Pablo Caro Carrasco**
Estudiante de Ingeniería en Informática · Duoc UC · Santiago, Chile
GitHub: [@littleworldd](https://github.com/littleworldd)

## 📄 Licencia

© 2026 Juan Pablo Caro Carrasco. Todos los derechos reservados.

Este repositorio es público solo como portafolio: puedes ver el código, pero no copiarlo, modificarlo ni usarlo sin autorización escrita. Los archivos del Gradle Wrapper mantienen su propia licencia (Apache 2.0). Detalles en [`LICENSE`](LICENSE).

Contacto: [@littleworldd](https://github.com/littleworldd)
