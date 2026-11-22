
# Table of Contents

1.  [Instalación](#org5e0d314)
2.  [Ejemplos de prompts que usan el skill](#orgbe4b878)

Skill desarrollado para OpenCode (aunque puede ser usado con otros agentes) que puede usarse para obtener información relacionada con el Máster en Tecnologías Web, Computación en la Nube y Aplicaciones Móviles de la Universitat de València.
Puede proporcionar información sobre:

-   La preinscripción
-   Requisitos de acceso
-   Horarios
-   Lugar de impartición
-   Asignaturas (resumen, contenidos, dedicación requerida, etc)
-   Profesorado
-   Prácticas extracurriculares
-   TFM


<a id="org5e0d314"></a>

# Instalación

Estas instrucciones son para Linux y OpenCode, si usas otra combinación tendrás que consultar la documentación.

Ve al directorio:

```bash
    cd $HOME/.config/opencode
```

Si no está creado el directorio `skills` lo creas:

```bash
    mkdir skills
```

Ve al directorio y clona este repositorio:

```bash
    git clone https://github.com/jgutie2r/skills/skill-info-master-twcam.git
```

Cuando vuelvas a iniciar OpenCode ya podrás usar este skill.


<a id="orgbe4b878"></a>

# Ejemplos de prompts que usan el skill

```
    Quiero saber cuales son los requisitos generales de acceso al máster TWCAM.
```


```
    Vivo en Colombia, ¿cuál es el coste de la matrícula en el máster TWCAM?
```

```
    Dime en qué idioma se imparte el máster TWCAM
```

```
    Dime qué fases de preinscripción, los requisitos y las fechas claves para el máster TWCAM.
```

```
    Dime qué contenidos se imparten en la asignatura Computación en la Nube del máster TWCAM.
```

```
    Dame el resumen de la asignatura Distribución de contenido multimedia del máster TWCAM.
```

```
    Dime cuál es el procedimiento para realizar la solicitud de defensa y evaluación del TFM en el máster TWCAM.
```
