<div align="center">

# 🌐 ComfyUI-Global-Translation

**Traducción multilingüe de la interfaz de ComfyUI**

> Añade traducciones para nodos, blueprints y subgrafos de flujos de trabajo, menús, ajustes e interfaces de nodos de terceros en el idioma seleccionado en ComfyUI.

[![Stars](https://img.shields.io/github/stars/a63976659/ComfyUI-Global-Translation?style=social&logo=github)](https://github.com/a63976659/ComfyUI-Global-Translation)
[![Version](https://img.shields.io/badge/version-3.5.3-2f74c0)](pyproject.toml)
[![License](https://img.shields.io/badge/license-MIT-3da92f)](LICENSE)
[![Language packs](https://img.shields.io/badge/language%20packs-15-8a2be2)](#uso)
[![Bilibili](https://img.shields.io/badge/bilibili-猪的飞行梦-00A1D6?logo=bilibili&logoColor=white)](https://space.bilibili.com/2114638644)

### 🌍 语言 · Language

[简体中文](README.md) · [English](README.en-US.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja-JP.md) · [한국어](README.ko-KR.md) · [Русский](README.ru-RU.md) · [Français](README.fr-FR.md) · [Deutsch](README.de-DE.md) · **Español** · [Italiano](README.it-IT.md) · [Português](README.pt-BR.md) · [العربية](README.ar-SA.md) · [Türkçe](README.tr-TR.md) · [فارسی](README.fa-IR.md) · [עברית](README.he-IL.md)

> Autor: **猪的飞行梦** — Este proyecto es una modificación basada en [AIGODLIKE-ComfyUI-Translation](https://github.com/AIGODLIKE/AIGODLIKE-ComfyUI-Translation) y [ComfyUI-DD-Translation](https://github.com/Dontdrunk/ComfyUI-DD-Translation). Agradecimiento especial a sus autores por su destacada contribución a la comunidad de código abierto. Este proyecto seguirá siendo de código abierto.

</div>

---

## Índice

- [Descripción general](#descripción-general)
- [Características principales](#características-principales)
- [Muestra](#muestra)
- [Instalación](#instalación)
- [Uso](#uso)
- [Alcance de la traducción](#alcance-de-la-traducción)
- [Arquitectura](#arquitectura)
- [Notas](#notas)
- [Registro de cambios](#registro-de-cambios)
- [Comunidad y soporte](#comunidad-y-soporte)
- [Licencia](#licencia)
- [Aviso legal](#aviso-legal)

---

## Descripción general

ComfyUI-Global-Translation es un complemento de traducción multilingüe de la interfaz. Sigue el ajuste de idioma de ComfyUI (Ajustes → General → `Comfy.Locale`) y añade traducciones para los nodos, los menús, el panel de ajustes, el gestor y las interfaces de nodos de terceros. También traduce los textos de interfaz que los nodos de terceros actualizan dinámicamente. El alcance de la traducción depende del diccionario de cada idioma.

### ¿Por qué elegir este complemento?

| Característica | Este complemento | Otros complementos de traducción |
|------|--------|-------------|
| Compatible con traducción oficial | ✅ Añade traducciones en el idioma seleccionado en ComfyUI | ❌ Puede entrar en conflicto |
| Funciones del menú contextual | ✅ Siguen funcionando tras traducir | ❌ Algunas funciones fallan |
| Compatible con UI antigua y nueva | ✅ Arquitectura de doble botón | ❌ Solo una versión |
| Activar o desactivar la traducción | ✅ El cambio recarga la página | — |
| Protección de títulos personalizados | ✅ No sobrescribe los cambios del usuario | ❌ Pueden sobrescribirse |

---

## Características principales

### 🎯 Sistema de traducción inteligente

- **Detección inteligente** — reconoce automáticamente el texto ya traducido, evitando traducciones repetidas y recursión infinita
- **Compatibilidad nativa** — coexiste perfectamente con la traducción oficial de ComfyUI sin interferencias mutuas
- **Conciencia de contexto** — aplica la estrategia más adecuada según el tipo de elemento (nodos, menús, widgets, etc.)
- **Combinación de traducciones** — las traducciones del mismo nodo se combinan por campos. Si se identifica el complemento al que pertenece el nodo, su diccionario tiene prioridad
- **Traducción de paneles personalizados** — traduce botones, etiquetas de controles, marcadores de posición y ventanas emergentes de los paneles de los nodos
- **Traducción del menú contextual** — el menú muestra los textos traducidos, mientras que las acciones de desconectar o renombrar siguen usando los elementos y valores originales

### 🎨 Interfaz de usuario atractiva

- **Control tipo píldora segmentada** — un interruptor redondeado tipo píldora con un control deslizante azul que se desliza suavemente entre los segmentos "activado/desactivado", aspecto moderno
- **Efecto arcoíris** — en estado activo muestra una fluida animación de degradado de arcoíris
- **Diseño gris minimalista** — en estado inactivo emplea un elegante degradado gris
- **Modo nativo discreto** — opcionalmente una paleta sobria acorde al tema predeterminado de ComfyUI
- **Retroalimentación en tiempo real** — el texto y el color del botón reflejan al instante el estado actual de la traducción

### 🔧 Gestión flexible de la traducción

- **Cambio en tiempo real** — activar/desactivar la traducción sin reiniciar
- **Estado persistente** — los ajustes se guardan automáticamente y sobreviven a los reinicios
- **Integración en el panel de ajustes** — configurar el estilo del interruptor y la traducción de opciones desplegables en los ajustes de ComfyUI (el idioma sigue el ajuste oficial de ComfyUI)
- **Interruptor por complemento** — activa o desactiva la traducción de nodos por archivo
- **Actualizar los diccionarios** — recargue la página después de añadir o modificar un archivo de traducción

### 🛡️ Estable y fiable

- **Manejo robusto de excepciones** — todas las operaciones críticas están protegidas
- **Tolerancia a errores en diccionarios** — si un diccionario tiene una estructura incorrecta o no se puede leer, el complemento lo omite y registra su nombre
- **Protección del contenido del usuario** — conserva el texto editable, los prompts y los nombres de archivos y carpetas de la barra lateral de flujos de trabajo
- **Compatibilidad multi-versión** — admite las interfaces antigua y nueva de ComfyUI

---

## Muestra
Solo se muestran los efectos en chino e inglés; para los demás idiomas, cámbielos y compruebe usted mismo. El interruptor sigue el ajuste de idioma de ComfyUI.

### Botones de activación de la traducción

<img width="150" height="100" alt="interruptor-zh-1" src="https://github.com/user-attachments/assets/775bb652-3b66-404c-9531-e6147d1dbeff" />
<img width="150" height="100" alt="interruptor-en-1" src="https://github.com/user-attachments/assets/c1bdce29-fb07-4861-9f05-ba87049e4557" />
<img width="150" height="100" alt="interruptor-zh-2" src="https://github.com/user-attachments/assets/40c692c6-142b-4512-94a6-ba95800254d8" />
<img width="150" height="100" alt="interruptor-en-2" src="https://github.com/user-attachments/assets/18c970d0-a8f8-450d-894c-19aecbd2f80b" />
<img width="150" height="100" alt="interruptor-zh-3" src="https://github.com/user-attachments/assets/2e84be85-f06e-4bcd-9d58-bfb6f2ca6170" />
<img width="150" height="100" alt="interruptor-en-3" src="https://github.com/user-attachments/assets/bedb11e2-1e34-4558-8bdb-d11f6d3a18fe" />

### Interfaz de gestión

<img width="2000" height="1500" alt="pantalla-de-ajustes" src="https://github.com/user-attachments/assets/1c1607a1-9153-4f9a-aeec-cd49458dd5b4" />
<img width="2000" height="1500" alt="pantalla-de-ajustes-en" src="https://github.com/user-attachments/assets/71d1c68a-3e3f-41a7-867b-8d42543faba1" />

---

## Instalación

### Método 1: clonar con Git (recomendado)

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/a63976659/ComfyUI-Global-Translation.git
```

Reinicie ComfyUI tras la instalación.

#### Método 1 — guía detallada para principiantes:

1. Abra la carpeta de complementos `ComfyUI\custom_nodes`
2. En Win11, clic derecho en un área vacía y elija "Abrir en terminal". En Win10, escriba `cmd` en la barra de direcciones y pulse Enter.
3. Pulse **Code** arriba a la derecha de esta página y copie la dirección (también puede copiar la URL)
4. En la terminal escriba `git clone `, pegue la dirección y pulse Enter. Ejemplo: `git clone https://github.com/a63976659/ComfyUI-Global-Translation.git`
5. Instalación completa, reinicie ComfyUI. (Si falla, active un proxy/VPN y reinténtelo.)



### Método 2: ComfyUI Manager

1. Abra ComfyUI Manager
2. Cambie los datos a: Canal (remoto)
3. Pulse Gestor de nodos
4. Busque **猪的飞行梦**
5. Pulse Instalar y reinicie ComfyUI

### Método 3: descarga manual (no recomendada, sin actualizaciones)

1. En la página de GitHub pulse **Code → Download ZIP**
2. Descomprima en `ComfyUI/custom_nodes/ComfyUI-Global-Translation`
3. Reinicie ComfyUI

---

## Uso

### Interruptor de traducción

Pulse el interruptor de traducción de la barra de herramientas para cambiar su estado. Con el teclado, use Tab para seleccionarlo y luego Entrar o Espacio para activarlo. Si el cambio se guarda correctamente, la página se recarga de forma automática.

- **Traducción activada** — el botón muestra "traducción activada" y el texto de la interfaz se traduce al idioma actual (sigue el ajuste de idioma oficial de ComfyUI)
- **Traducción desactivada** — el botón muestra «traducción desactivada» y vuelve a mostrar los textos originales de ComfyUI y de los nodos de terceros

### Idioma de traducción

El idioma de traducción ya no se configura dentro del complemento; **sigue automáticamente el ajuste de idioma oficial de ComfyUI** (Ajustes → General → Idioma / `Comfy.Locale`):

- El complemento es compatible con los 14 idiomas que admite oficialmente ComfyUI: chino simplificado, chino tradicional, inglés, japonés, coreano, ruso, francés, español, italiano, portugués (Brasil), turco, árabe, persa, hebreo; los idiomas no cubiertos recurren al inglés
- El complemento incluye un diccionario de alemán (`de-DE`). Los ajustes oficiales de idioma de ComfyUI aún no ofrecen la opción de elegir alemán.
- Tras cambiar el idioma oficial en los ajustes de ComfyUI, la página se actualiza automáticamente; la traducción y los textos del complemento se aplican a la vez, sin reiniciar manualmente

### Panel de ajustes

En ComfyUI Ajustes → «🌐 Ajustes de traducción» hay dos opciones. Los textos de interfaz se localizan al idioma actual con un orden de secciones coherente en todos los idiomas:

| Opción | Descripción | Elecciones |
|-------|------|------|
| 🎨 Estilo del interruptor | Elija la apariencia; se redibuja al instante sin recargar | pill (píldora segmentada) / gradient (arcoíris) / plain (nativo discreto) |
| 📋 Opciones desplegables | Si se traduce también el texto de las opciones de los desplegables COMBO | Activado / Desactivado (recarga automática al cambiar) |

El **Gestión de traducción de plugins**, debajo de las opciones, muestra los archivos de traducción de nodos disponibles. Desmarque un archivo para desactivar sus traducciones. Cuando la lista se haya cargado y tenga elementos seleccionables, puede pulsar «Guardar y recargar». Se conservan las opciones desactivadas de otros idiomas. Si falla el guardado, el panel avisa y permite volver a intentarlo.

### Referencia de estilos de botón

| Estilo | Activado | Desactivado | Ideal para |
|-----|---------|---------|----------|
| **Píldora segmentada** | Control azul sobre el segmento "activado", texto blanco en negrita | Control azul deslizado a "desactivado", texto gris | Moderno y minimalista, estado de un vistazo |
| **Degradado arcoíris** | Animación de arcoíris fluido, blanco en negrita | Animación gris fluida, texto oscuro en negrita | Quieres algo llamativo |
| **Nativo discreto** | Fondo del color del tema de ComfyUI | Fondo oscuro, texto gris | Quieres integrarte en la interfaz |

> Pulse cualquier parte del botón segmentado para cambiar su estado. Cuando se guarde el cambio, el control deslizante se moverá al nuevo estado y la página se recargará. Si falla el guardado, se conserva el estado anterior y puede volver a intentarlo.

---

## Alcance de la traducción

### Qué se traduce

| Categoría | Cobertura | Estado |
|------|---------|------|
| **Nombres de nodos** | Títulos y nombres visibles de todos los nodos del flujo de trabajo | ✅ |
| **Propiedades de nodos** | Puertos de entrada/salida, etiquetas de widgets, descripciones | ✅ |
| **Blueprints y subgrafos** | Títulos de blueprints y subgrafos de plantillas oficiales con una entrada en el diccionario, además de puertos expuestos, etiquetas de widgets y marcadores de posición en subgrafos oficiales y personalizados | ✅ |
| **Menús** | Menú principal, menú contextual, menús de clic derecho | ✅ |
| **Panel de ajustes** | El cuadro de diálogo de ajustes de ComfyUI | ✅ |
| **Gestor** | La interfaz de ComfyUI Manager | ✅ |
| **Biblioteca de plantillas** | Nombres de plantillas de flujo de trabajo | ✅ |
| **Elementos de interfaz** | Botones, etiquetas, textos de ayuda, cuadro de búsqueda | ✅ |
| **Paneles personalizados** | Botones, etiquetas, desplegables, textos de ayuda, ventanas emergentes en paneles DOM creados por nodos | ✅ |
| **Información de cola** | Texto dinámico como el tamaño de la cola | ✅ |

### Estructura de los archivos de traducción

```
es-ES/
├── Nodes/          # Traducción de nodos (título, entradas, salidas, widgets, paneles personalizados)
│   └── internal.json
├── Categories/     # Traducción de categorías de nodos
│   ├── Internal.json
│   └── Other.json
└── Menus/          # Traducción de menús e interfaz
    ├── Comfy设置菜单及管理器菜单.json
    ├── Comfy条件选项.json
    ├── ComfyUI-子图.json
    ├── Comfy模版汉化-zdfxm.json
    └── ...
```

> Los demás directorios de idioma (`zh-CN/`, `zh-TW/`, `en-US/`, `ja-JP/`, `ko-KR/`, `ru-RU/`, `fr-FR/`, `it-IT/`, `pt-BR/`, `ar-SA/`, `tr-TR/`, `fa-IR/`, `he-IL/`) comparten la misma estructura y se cargan según el idioma actual; `en-US/` sirve para devolver al inglés los nodos de complementos no chinos.

### Añadir traducciones personalizadas

Cree un archivo JSON bajo `es-ES/Nodes/`:

```json
{
  "YourNodeClassName": {
    "title": "Nombre visible del nodo",
    "inputs": {
      "input_name": "traducción del nombre de entrada"
    },
    "outputs": {
      "output_name": "traducción del nombre de salida"
    },
    "widgets": {
      "widget_name": "traducción del nombre del widget"
    },
    "ui": {
      "English text in panel": "texto traducido en el panel"
    }
  }
}
```

> **Consejos de redacción**
>
> - Las claves de `widgets` deben usar el **nombre real** del widget (el nombre del parámetro en el código fuente, p. ej. `target_language`), no el display_name mostrado en pantalla (p. ej. `Target Language`). Para complementos de API V3 (io.Schema), escriba ambas claves —nombre real y display_name— para la mejor compatibilidad
> - El campo `ui` traduce el texto inglés dentro de los paneles personalizados del nodo (creados con `addDOMWidget`): la clave es el inglés mostrado en pantalla, el valor es la traducción
> - No añada "traducciones idénticas" (valor igual a la clave, p. ej. `"cfg": "cfg"`) — no tienen sentido
> - Revise la ortografía de las claves; una clave distinta del código fuente (p. ej. una `t` de más en `perturb_atttn`) hará que el widget no se traduzca en silencio

Cree un archivo JSON bajo `es-ES/Menus/` para añadir traducciones de menús:

```json
{
  "English Menu Text": "texto de menú traducido",
  "Another Item": "otro elemento"
}
```

La raíz de cada archivo de diccionario debe ser un objeto JSON. Si no hay una traducción válida, se muestra el texto original. Los archivos que no se puedan leer o que tengan una estructura incorrecta se omiten y se anotan en el registro. Los diccionarios se ordenan por nombre de archivo. Cuando una clave se repite, se usa la traducción del último archivo en ese orden. Si se identifica el complemento al que pertenece un nodo, se da prioridad a su diccionario y se completan los campos que falten con otras entradas.

> Tras añadir, modificar o eliminar un diccionario, recargue la página del navegador para aplicar los cambios. Tras actualizar el complemento, reinicie ComfyUI y luego recargue la página.

### Traducción de blueprints y subgrafos

Desde **Nodos → Comfy Blueprints** en la barra lateral izquierda, arrastre un blueprint al lienzo. También puede abrir directamente una plantilla oficial o un flujo de trabajo propio que contenga subgrafos. Tanto el lienzo clásico como la nueva vista de nodos traducen, en el idioma activo, los puertos expuestos, las etiquetas de widgets y los marcadores de posición de los campos de texto. Esto incluye los controles expuestos desde subgrafos anidados.

- Los títulos de los blueprints oficiales y de los subgrafos de plantillas oficiales que el complemento reconoce se buscan en `Menus/` en el idioma activo. Los subgrafos personalizados conservan los títulos elegidos por el usuario. El diccionario en chino simplificado contiene ejemplos de títulos y términos compartidos. [ComfyUI-子图.json](zh-CN/Menus/ComfyUI-子图.json)
- Cada componente expuesto usa primero la traducción del campo correspondiente del nodo interno. Si falta, el complemento busca el nombre visible completo en `es-ES/Menus/`. La búsqueda admite variantes de mayúsculas, minúsculas, espacios, guiones bajos y guiones. Varios subgrafos pueden reutilizar la misma entrada.
- Si una entrada y una salida requieren traducciones distintas, use los prefijos `input.` y `output.` en el diccionario compartido. Por ejemplo, `output.depth_colored` permite mostrar la salida del mismo nombre como «Mapa de profundidad en color». El flujo de trabajo conserva los títulos, los nombres de los puertos y los valores de los parámetros originales.

---

## Arquitectura

### Estructura general

```
┌──────────────────────────────────────────────────────┐
│                Programa principal ComfyUI             │
│                                                        │
│  Back-end Python (__init__.py)   Front JS (js/)        │
│  ├─ Rutas API HTTP              ├─ main.js (motor)     │
│  ├─ Compilación de traducción   ├─ MenuTranslate.js    │
│  └─ Persistencia de ajustes     └─ utils.js (ayudas)   │
│         │                             │                │
│         ▼                             ▼                │
│   Datos de traducción es-ES/     MutationObserver      │
│   ├─ Nodes/*.json              traducción DOM en vivo  │
│   ├─ Categories/*.json                                 │
│   └─ Menus/*.json                                      │
└──────────────────────────────────────────────────────┘
```

### Técnicas clave

| Técnica | Descripción |
|------|------|
| **Menú contextual nativo** | Traduce las etiquetas después de que ComfyUI construya el menú. Los elementos, las funciones asociadas y los valores desplegables conservan sus datos originales |
| **Arquitectura de doble botón** | Admite tanto el antiguo `.comfy-menu` como el nuevo `.comfyui-menu` |
| **Observación con MutationObserver** | Detecta cambios en la interfaz y revisa juntos los cambios de un mismo lote de menús |
| **translatedValueSet** | Usa un Set para comprobar en O(1) si un texto ya está traducido, evitando procesamientos repetidos |
| **Protección de nodos hoja** | Asigna `innerText` solo a nodos sin hijos, protegiendo el enlace de eventos de Vue |
| **Caché de traducciones** | Compila y comprime las traducciones en segundo plano y reutiliza el resultado si los diccionarios y los elementos desactivados son los mismos |
| **Caché de coincidencias de subgrafos** | Reutiliza la coincidencia de cada subgrafo y vuelve a comprobarla si cambian el nombre del grafo o los identificadores de los puertos expuestos |
| **Transferencia con Gzip** | Envía datos comprimidos si el navegador admite Gzip para reducir el volumen transferido |

> Para todos los detalles técnicos, consulte [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md)

---

## Notas

### Compatibilidad

- **Conflictos entre complementos de traducción** — este complemento entra en conflicto con otros complementos de traducción (p. ej. AIGODLIKE-ComfyUI-Translation); desinstálelos antes de usarlo
- **Complemento con conflicto conocido** — `ComfyUI Browser` puede tener problemas de compatibilidad
- **Navegadores admitidos** — se recomiendan Chrome, Edge y 360 Browser; los demás no se han probado a fondo

### Si las traducciones aún no se actualizan

- **Tras recargar la página sigue apareciendo la traducción anterior.** Algunas herramientas de sincronización sobrescriben los diccionarios y conservan el tamaño, la fecha de modificación y los metadatos del directorio. El complemento puede seguir usando la caché anterior. Reinicie ComfyUI para volver a leer los diccionarios.
- **El texto de una ventana emergente sigue en inglés después de cambiar.** Algunas ventanas emergentes actualizan el texto de estado tras abrirse. El texto nuevo puede permanecer en inglés temporalmente.
- **Un puerto expuesto conserva su traducción tras cambiar una conexión en el subgrafo.** La conexión al nuevo nodo entra en vigor de inmediato. Guarde y vuelva a abrir el flujo de trabajo para actualizar la traducción del puerto.

### Requisitos

| Componente | Requisito |
|------|------|
| ComfyUI | Última versión (compatible con UI antigua y nueva) |
| Python | 3.8+ |
| Navegador | Chrome / Edge (recomendado) |

---

## Registro de cambios

### 2026-12-23

- Se corrigió que la barra superior estirara el interruptor de traducción al ampliar la página o reducir la ventana; ahora mantiene su tamaño y permanece centrado.
- La configuración se guarda ahora en `C:\Users\<nombre de usuario>\.comfyui\ComfyUI-Global-Translation\config.json`. Las actualizaciones del plugin ya no la sobrescriben y tampoco se leen ni migran las configuraciones antiguas de la carpeta del plugin.
- El guardado usa ahora reemplazo atómico y un bloqueo de escritura, evitando archivos parciales tras fallos y conflictos de reemplazo simultáneo en Windows.

### 2026-11-18

- Se añadieron traducciones de los componentes expuestos de subgrafos en plantillas oficiales y en flujos de trabajo propios, incluidos los subgrafos anidados y los controles recién expuestos. El diccionario en chino simplificado incluye el título de «Texto a imagen (MiniMax H3 Image)» y los términos de mejora del prompt.
- Los nodos habituales, los menús y los blueprints de la biblioteca de nodos siguen traduciéndose aunque falte el índice de plantillas o esté dañado. Los controles añadidos en el mismo lote comparten una actualización del lienzo.
- Se corrigieron el menú contextual del lienzo clásico, las traducciones que faltaban en menús dinámicos y los valores duplicados de los controles deslizantes. Se conservan los prompts, los nombres elegidos por el usuario y los valores de las opciones desplegables.
- Se corrigió un problema por el que el gestor podía borrar los elementos desactivados. El interruptor de traducción admite el teclado y se puede reintentar el guardado si falla.
- Se corrigió un fallo por el que un diccionario incorrecto podía dejar sin traducción todo el paquete de idioma. También se fijó el orden para resolver claves repetidas y se completaron la detección de paquetes y las comprobaciones de entradas faltantes de la herramienta de revisión.
- Las traducciones se compilan en segundo plano y se guardan en caché. Los cambios de un mismo lote de menús se revisan juntos y se reducen las búsquedas repetidas de traducciones de subgrafos.
- Se corrigió el uso de traducciones antiguas al guardar un diccionario por reemplazo en Windows. También se corrigieron el fallo de todo el paquete cuando el directorio de diccionarios no se puede leer temporalmente y las traducciones ausentes en las ayudas de controles de menú recién añadidos.

### 2026-11-17

- Los blueprints oficiales ya pueden mostrar títulos, puertos, etiquetas de widgets y marcadores de posición traducidos. Se reutilizan las traducciones de los nodos internos y el diccionario de menús. Se corrigieron casos de traducción al insertar desde la biblioteca de nodos, al volver a abrir un blueprint renombrado y en los títulos y campos de texto de la nueva vista de nodos.

### 2026-11-16

- Se ajustaron las traducciones de nodos, categorías, menús y ajustes a la traducción oficial de ComfyUI en chino simplificado y se añadieron las etiquetas de puerto que faltaban en algunos nodos integrados.
- Se unificaron las etiquetas `Latent` y `采样` en chino simplificado, así como las etiquetas de muestreo de los nodos integrados en otros 13 idiomas, conservando la numeración de los puertos.
- Se corrigieron las traducciones que faltaban al actualizarse los textos de la interfaz y se añadieron textos en chino simplificado para los ajustes de herramientas de VNCCS UniCanvas y los avisos de SAM. Se da prioridad a las traducciones específicas de cada nodo y se protegen los valores de las opciones de los menús desplegables. ([#13](https://github.com/a63976659/ComfyUI-Global-Translation/issues/13))
- Se corrigió un error que podía interrumpir la carga de flujos de trabajo cuando las etiquetas de los nodos contenían valores no textuales. Los controles asociados se traducen al cambiar el nombre de las entradas dinámicas. ([#14](https://github.com/a63976659/ComfyUI-Global-Translation/issues/14), [#15](https://github.com/a63976659/ComfyUI-Global-Translation/issues/15))

### 2026-11-11

- Se completaron las traducciones al chino simplificado de los nodos locales y de socios, y se corrigió la visualización de los puertos dinámicos, los controles y los prompts en Generate Text V2, Qwen Image 2.1 y MiniMax H3.

### 2026-09-24

- Corregido un problema de seguridad: una petición manipulada podía hacer que el plugin leyera archivos fuera de su carpeta; ahora solo lee los archivos de traducción dentro de su propia carpeta

### 2026-09-21

**Añadidos árabe (ar-SA), persa (fa-IR) y hebreo (he-IL)**

- Traducciones completadas para tres idiomas RTL (de derecha a izquierda) que cubren nodos, categorías, menús y panel de ajustes; establezca el idioma oficial de ComfyUI en `ar-SA` / `fa-IR` / `he-IL` para activarlos automáticamente

**Ubicación del interruptor de traducción mejorada en el nuevo ComfyUI**

- El interruptor ahora se inserta con prioridad en la barra de comandos (en la misma fila que el botón de ajustes de ComfyUI-Manager); si el ancla no está lista al iniciar, el watchdog lo reubica automáticamente cuando esté disponible. Se añadieron anti-parpadeo previo al montaje y recálculo automático de la posición del control deslizante de la cápsula tras el montaje

### 2026-09-20

**Añadido japonés (ja-JP)**

- Traducción al japonés completada que cubre nodos, categorías, menús y panel de ajustes; establezca el idioma oficial de ComfyUI en `ja-JP`

**Añadido español (es-ES)**

- Traducción al español completada que cubre nodos, categorías, menús y panel de ajustes; establezca el idioma oficial de ComfyUI en `es-ES`

**Añadido coreano (ko-KR)**

- Traducción al coreano completada que cubre nodos, categorías, menús y panel de ajustes; establezca el idioma oficial de ComfyUI en `ko-KR`

**Añadido turco (tr-TR)**

- Traducción al turco completada que cubre nodos, categorías, menús y panel de ajustes; establezca el idioma oficial de ComfyUI en `tr-TR`

**Añadido italiano (it-IT)**

- Traducción al italiano completada que cubre nodos, categorías, menús y panel de ajustes; establezca el idioma oficial de ComfyUI en `it-IT`

**Añadido portugués de Brasil (pt-BR)**

- Traducción al portugués (Brasil) completada que cubre nodos, categorías, menús y panel de ajustes; establezca el idioma oficial de ComfyUI en `pt-BR`

**Añadido alemán (de-DE)**

- Se añadió un paquete de traducción al alemán para nodos, categorías, menús y el panel de ajustes.

### 2026-09-19

**El idioma sigue el ajuste oficial**

- Eliminada la opción "idioma de traducción" dentro del complemento; el idioma ahora sigue automáticamente el ajuste de idioma oficial de ComfyUI (`Comfy.Locale`)
- Tras cambiar el idioma oficial, la página se recarga automáticamente; la traducción y los textos del complemento se aplican a la vez, sin reiniciar manualmente

**Interfaz de configuración multilingüe y diseño unificado**

- Las etiquetas del interruptor y la interfaz de ajustes cubren 15 idiomas (incluidos el chino tradicional y los idiomas RTL árabe, persa y hebreo); los idiomas desconocidos recurren al inglés
- El orden de las secciones del panel de ajustes es coherente en todos los idiomas: estilo del interruptor → opciones desplegables → gestor de traducción; los encabezados de sección se traducen
- El panel "Gestor de traducción de complementos" ya no se retraduce mediante el diccionario y siempre coincide con el idioma actual de la interfaz
- La etiqueta del estado activado del interruptor elimina el sufijo `(código de idioma)`, conservando solo el texto

### 2026-09-12

- Corregida la pérdida de traducción cuando varios archivos contienen el mismo nodo; ahora se combinan de forma complementaria
- Añadida la traducción de paneles personalizados de nodos: botones, etiquetas, desplegables, textos de ayuda y ventanas emergentes ahora se traducen
- Corregidos los nombres de puerto que permanecían en inglés tras "convertir un widget en entrada"
- Añadido un guardián de traducción: los nodos creados después también reciben traducción
- Gracias a 石头 (Q:34720803) por la optimización

### 2026-09-07

- Corregido: en la lista "Flujos de trabajo" de la barra lateral, sus propios nombres de flujo se traducían por error; ahora se conservan tal cual

### 2026-08-20

- Añadido el estilo de interruptor "píldora segmentada", con un control deslizante azul que se desliza entre activado y desactivado para ver el estado de un vistazo

### 2026-07-27

**Corrección: la traducción de widgets de nodos de API V3 fallaba**

- Corregida la falta de traducción de widgets en complementos escritos con API V3 (io.Schema), p. ej. ComfyUI-qwenmultiangle
- **Causa**: los nodos V3 a menudo declaran un `display_name` inglés para un widget (name `horizontal_angle`, label `Horizontal Angle`); la antigua detección consideraba "label ≠ name" como traducción nativa y lo omitía
- **Solución**: `isAlreadyTranslated` añade una comparación normalizada — un label que no es más que una versión embellecida del name (diferencias de mayúsculas/espacios/guiones bajos/guiones) no se considera traducido

**Corrección: traducciones idénticas contaminaban el conjunto de textos traducidos**

- Corregido que ciertos widgets (p. ej. `cfg`) no se tradujeran en ningún nodo
- **Causa**: algunos archivos contenían "traducciones idénticas" (p. ej. `"cfg": "cfg"`); una vez su valor entraba en `translatedValueSet`, el nombre inglés se interpretaba erróneamente como "ya traducido" y bloqueaba globalmente la traducción de ese nombre
- **Solución**: al construir el conjunto, omitir las entradas cuyo valor es igual a su clave

**Correcciones en archivos de traducción**

- Corregidas erratas en las claves de ComfyUI-LTXVideo (`perturb_atttn`→`perturb_attn`, `cross_atttn`→`cross_attn`, `quantize_fnn`→`quantize_ffn`)
- Añadidas claves de nombres reales de widgets que faltaban en ComfyUI-qwenmultiangle (`target_language`, `prompt`)

### 2026-04-08

**Corrección: funciones del menú contextual rotas**

- Corregido un grave error por el que, con la traducción activada, las acciones "desconectar" y "renombrar puerto" del menú contextual del puerto de salida dejaban de responder
- **Causa**: LiteGraph distribuye las devoluciones de llamada mediante coincidencia del `value.content` en inglés; tras traducir, la coincidencia fallaba
- **Solución**: se implementó la envoltura de devoluciones de llamada (Callback Wrapping) — el inglés se restaura temporalmente en el instante de ejecutar la devolución, y luego se repone la traducción, conciliando la visualización traducida y el funcionamiento correcto
- Envuelve tanto `value.callback` (individual) como `options.callback` (compartido)
- Añadida la protección `_originalContent` contra sobrescrituras por traducción múltiple, para que el menú del lienzo no pierda su valor original tras pasar dos veces por el flujo

**Corrección: la traducción del DOM rompía el enlace de eventos**

- Corregido que la asignación de `innerText` en `replaceText` destruyera elementos hijos y escuchadores de Vue/PrimeVue
- **Solución**: se añadió la comprobación de nodo hoja `target.children.length === 0`, asignando `innerText` solo a nodos sin hijos

### 2025-12-20

**Cambio de nombre**

- El complemento cambió de nombre de `ComfyUI-Translation-node` a `ComfyUI-Chinese-Translation`
- El nombre visible cambió de "Translation Node" a "中文翻译" para reflejar mejor el posicionamiento del complemento

**Mejoras**

- Remodelado a una arquitectura de archivos multilingüe (versión 2.0)
- Añadido un panel de ajustes para configurar idioma y estilo de botón en los ajustes de ComfyUI
- Añadida la opción de estilo de UI nativo discreto
- Corregida la pérdida de ajustes del icono tras reiniciar (gracias al miembro de la comunidad 幻影 por el informe)

---

## Comunidad y soporte

**Página del autor**

[![Bilibili](https://img.shields.io/badge/bilibili-猪的飞行梦-00A1D6?logo=bilibili&logoColor=white)](https://space.bilibili.com/2114638644)

- **Bilibili**: [猪的飞行梦](https://space.bilibili.com/2114638644)
- **Xiaohongshu**: 猪的飞行梦

**Grupo de la comunidad**

- **Grupo QQ de ComfyUI**: `202018000`

**Comentarios y contribución**

- **Informar de errores**: [GitHub Issues](https://github.com/a63976659/ComfyUI-Global-Translation/issues)
- **Contribuir con traducciones**: se aceptan PR que añadan archivos de traducción

**Apoyar al autor**

Si el complemento le resulta útil, considere dar una ⭐ Star y apoyar al autor:

- **Apadrinar**:
<img width="400" height="500" alt="微信图片_20260920163034" src="https://github.com/user-attachments/assets/47f64c6e-cc45-4395-9b9e-29f464d12df2" />
<img width="400" height="500" alt="微信图片_20260920163043" src="https://github.com/user-attachments/assets/7bfb521a-6f24-4104-89c0-016dcf74834b" />

---

## Licencia

Este proyecto se publica como código abierto bajo la [Licencia MIT](LICENSE).

Copyright (c) 2025 猪的飞行梦

Cualquier persona es libre de copiar, modificar y distribuir este proyecto, siempre que conserve el aviso original de derechos de autor. Consulte el archivo [LICENSE](LICENSE) para más detalles.

---

## Aviso legal

Esta traducción y el contenido compartido están sujetos a lo siguiente:

**Carácter no comercial**

Esta traducción es una labor personal y no remunerada; no se recibió compensación ni beneficio comercial alguno. Se destina únicamente al aprendizaje, el intercambio y la difusión del conocimiento.

**Sin garantía de exactitud**

La traducción se esfuerza por ser fiel al original, pero no garantiza exactitud, integridad, oportunidad ni aptitud para un fin. Todo riesgo y consecuencia derivados del uso o de la confianza en esta traducción corren a cargo del usuario.

**Pertenencia de la fuente original**

Los derechos de autor de los materiales originales en los que se basa esta traducción (incluidos, entre otros, textos, imágenes y vídeos) pertenecen a sus respectivos autores o titulares originales. Esta traducción no reclama ningún derecho sobre el contenido original.

**Se recomienda consultar el original**

Para decisiones importantes, efectos legales, implementación técnica o juicio profesional, consulte y base su criterio en la versión original oficial, y no en esta traducción.

**Reserva de derechos**

Si un titular considera que esta traducción vulnera sus derechos legítimos, contácteme a la mayor brevedad y la eliminaré o gestionaré de inmediato.
