# 🐍 Mis Apuntes y Avances en Python (Mimo)

¡Bienvenido/a a mi cuaderno de apuntes sobre **Python**! 🚀  
Aquí registro los conceptos fundamentales, ejercicios resueltos y notas clave de mi aprendizaje práctico con la aplicación Mimo.

---

## 📌 Tabla de Contenidos
- [1. Introducción y Fundamentos](#1-introducción-y-fundamentos)
- [2. Variables y Cadenas de Texto (`strings`)](#2-variables-y-cadenas-de-texto-strings)
- [3. Tipos de Datos y Operaciones](#3-tipos-de-datos-y-operaciones)
- [4. Comparaciones y Condicionales](#4-comparaciones-y-condicionales)
- [5. Preguntas y Respuestas Clave](#5-preguntas-y-respuestas-clave)

---

## 1. Introducción y Fundamentos 💡

- Python es un lenguaje de programación de alto nivel, ideal tanto para principiantes como para expertos por su sintaxis clara y legible.
- **Salida por consola:** Usamos la función `print()` para mostrar mensajes en pantalla.

Ejemplo:
print("¡Hola, mundo!")

---

## 2. Variables y Cadenas de Texto (`strings`) 📝

- **Variables:** Se utilizan para almacenar valores o datos que usaremos más adelante. Se asignan usando el operador `=`.
- **Convención de nombres:** En Python se utiliza **`snake_case`** (letras minúsculas separadas por guiones bajos `_` en lugar de espacios).
- **Nombres descriptivos:** Es una buena práctica usar nombres de variables que expliquen claramente lo que contienen (por ejemplo, `nombre_usuario` en lugar de `x`).
- **Cadenas de texto (`strings`):** Son secuencias de caracteres que representan texto. Deben ir encerradas obligatoriamente entre comillas dobles `""` o sencillas `''`.

Ejemplo de código:
# Declaración de variables con cadenas de texto
status = "Watching Netflix"
status_actual = "Relaxing at the beach"

# Mostrar el contenido de la variable
print(status)

---

## 3. Tipos de Datos y Operaciones 🔢

- **`str` (String):** Cadenas de texto -> `"Hola"`
- **`int` (Entero):** Números enteros sin decimales -> `10`, `-5`
- **`float` (Decimal):** Números con punto decimal -> `3.14`, `10.5`
- **`bool` (Booleano):** Valores lógicos `True` o `False`.

Ejemplo de operaciones con variables numéricas:
public_posts = 12
private_posts = 3
total_posts = public_posts + private_posts

print(total_posts)  # Imprime: 15

---

## 4. Comparaciones y Condicionales ⚖️

Comparamos datos para tomar decisiones en el flujo del programa mediante operadores relacionales:

- `==` Igual a
- `!=` Diferente de
- `>` Mayor que
- `<` Menor que
- `>=` Mayor o igual que
- `<=` Menor o igual que

Ejemplo de comparación:
puntos = 100
record = 80

es_nuevo_record = puntos > record
print(es_nuevo_record)  # Imprime: True

---

## 5. Preguntas y Respuestas Clave ❓

> **Q1: ¿Cómo se llama la convención de nombres estándar en Python para variables?**  
> **R:** `snake_case` (usando guiones bajos `_` para separar palabras).

> **Q2: ¿Qué operador se utiliza para asignar un valor a una variable?**  
> **R:** El operador igual `=`.

> **Q3: ¿Cómo se encierran las cadenas de texto (`strings`)?**  
> **R:** Entre comillas dobles `""` o simples `''`.

> **Q4: ¿Qué sucede si comparas dos números con el operador `>`?**  
> **R:** Devuelve un valor booleano (`True` si el primero es mayor, o `False` en caso contrario).

---

🎯 *Notas mantenidas y actualizadas desde Termux.*
