# Python Intermedio para Análisis de Datos — Sesión 2
**DIAN 2026 · Funciones, Condicionales y Ciclos**

---

## ¿Qué hay en este repositorio?

Este proyecto contiene los ejercicios de la Sesión 2 del curso.
Practicamos funciones con tipos simples, encadenamiento de funciones,
condicionales simples y anidados, ciclos `for` y `while`, listas y
diccionarios aplicados a datos tributarios de práctica.

```
repositorio_plantilla_sesion_02/
├── main.py              ← Punto de entrada. Ejecuta el menú interactivo.
├── requirements.txt     ← Dependencias del proyecto.
├── src/
│   ├── __init__.py
│   └── utils.py         ← Todas las funciones del proyecto.
└── data/
    ├── input/           ← Archivos de entrada (CSV, Excel). Vacío por ahora.
    └── output/          ← Resultados generados por el proyecto.
```

---

## Configuración inicial (hazlo una sola vez)

> **Hazlo la primera vez que trabajas con este repositorio.**
> En sesiones siguientes solo necesitas activar el entorno (paso 3).

### 1. Clonar el repositorio

Si accedes desde GitHub Classroom, el repositorio ya estará disponible
en tu espacio de trabajo (Codespace o equipo local).

### 2. Crear el entorno virtual

Un entorno virtual aísla las dependencias de este proyecto de las del
sistema. Es buena práctica usarlo en cada proyecto Python.

```bash
python -m venv .venv
```

### 3. Activar el entorno virtual

**Codespaces, Mac o Linux:**
```bash
source .venv/bin/activate
```

**Windows (PowerShell):**
```powershell
.venv\Scripts\Activate.ps1
```

Sabrás que el entorno está activo porque verás `(.venv)` al inicio
de la línea de comandos:
```
(.venv) usuario@equipo:~/repositorio$
```

### 4. Instalar las dependencias

```bash
pip install -r requirements.txt
```

### 5. Verificar la instalación

```bash
pip list | grep -E "pandas|openpyxl"
```

Deberías ver una salida similar a:
```
openpyxl  3.2.0
pandas    2.3.0
```

---

## Ejecutar el proyecto

Con el entorno virtual activo:

```bash
python main.py
```

Aparecerá un menú con 9 opciones. Cada opción demuestra una sección
de los ejercicios de la sesión.

---

## Flujo de trabajo con Git

```bash
# Ver el estado del repositorio
git status

# Agregar todos los cambios
git add .

# Hacer un commit con mensaje descriptivo
git commit -m "Sesión 2: funciones y condicionales implementados"

# Subir los cambios al repositorio remoto
git push
```

**Convención de mensajes de commit del curso:**
- `Sesión 2: descripción breve en imperativo`
- `Fix: descripción del error corregido`

Ejemplos válidos:
- `Sesión 2: calcular_iva y generar_ficha implementados`
- `Sesión 2: ciclos for y while completados`
- `Fix: validar_nit retornaba True para cadenas vacías`

---

## Estilo de código

El proyecto sigue los lineamientos descritos en `lineamientos_estilo_codigo.txt`
(disponible en el repositorio del curso). Los puntos clave:

- **snake_case** para variables y funciones: `valor_declarado`, `calcular_iva`
- **MAYÚSCULAS** para constantes: `DECLARACIONES`, `TASA_IVA`
- Variables intermedias con nombre descriptivo (no cadenas de llamadas anidadas)
- Ciclos `for` explícitos (sin comprensiones de lista)
- Acumuladores manuales (`total = total + valor`) para que el mecanismo sea visible
- Comentarios que explican el **por qué**, no el qué

---

## Recursos del curso

- **Lineamientos de estilo:** `lineamientos_estilo_codigo.txt`
- **Guía de la sesión:** `sesion_02.md`
- **Repositorio Sesión 1:** `python_proces_datos_1`
