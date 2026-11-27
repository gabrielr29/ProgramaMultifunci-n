<div align="center">

# Programa Multifunción (Java)

**Una aplicación de escritorio en Java con interfaz gráfica y conversores de unidades.**
*A Java desktop application with a graphical interface and unit converters.*

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Eclipse](https://img.shields.io/badge/Eclipse-2C2255?style=for-the-badge&logo=eclipseide&logoColor=white)
![Hive](https://img.shields.io/badge/Hive-E31337?style=for-the-badge&logo=hive-blockchain&logoColor=white)

[Mi blog en PeakD](https://peakd.com/@gabrielr29)

</div>

---

## Sobre este proyecto

Es un proyecto recuperado que hice cuando tomaba un curso de Java hace unos años. Adapté el código que venía de **NetBeans** para que funcione en **Eclipse** con **Maven**.

> **Estado:** está desactualizado respecto a mis entradas en el blog. Con la migración se perdieron varias funciones y optimizaciones, y posiblemente las recupere a modo de práctica.

> *A project recovered from an old Java course. I migrated it from NetBeans to Eclipse/Maven. It is behind my blog posts and some features were lost in the migration. I may rebuild them as practice.*

## Funciones

- **Conversor de unidades de longitud** con interfaz gráfica.
- **Conversor de unidades** con interfaz Swing (`ConversorForm`) y su lógica separada en `ControlConversor`.
- **Varias vistas** (`Vista1`, `Vista2`, `Vista3`) que corresponden a la evolución que cuento en el blog.

## Estructura

```text
ProgMultiFuncion/
├── pom.xml                                   # Configuración de Maven
└── src/main/java/
    ├── Image/icono.png                       # Ícono de la aplicación
    └── com/mycompany/progmultifuncion/
        ├── ProgMultiFuncion.java             # Clase principal
        ├── ConversorForm.java                # Formulario del conversor
        ├── ControlConversor.java             # Lógica y control del conversor
        └── Vista1/2/3.form                   # Formularios de la interfaz
```

## Cómo ejecutarlo

Requisitos: [JDK](https://adoptium.net/) y [Maven](https://maven.apache.org/) (o Eclipse con soporte Maven).

```bash
git clone https://github.com/gabrielr29/ProgramaMultifunci-n.git
cd ProgramaMultifunci-n
mvn compile
```

Para ejecutarlo desde **Eclipse**: `File → Import → Existing Maven Projects`, selecciona la carpeta y ejecuta `ProgMultiFuncion.java` como *Java Application*.

## Publicaciones del proyecto

Aquí cuento cómo nació y evolucionó el programa:

| Entrega | Publicación |
|---|---|
| 1.0 | [Conversor de unidades de longitud con interfaz gráfica 1.0](https://peakd.com/@gabrielr29/conversor-de-unidades-de-longitud-con-interfaz-grafica-10-esp-eng-or-java) |
| 2.0 | [Conversor de unidades con interfaz gráfica 2.0](https://peakd.com/@gabrielr29/conversor-de-unidades-con-interfaz-grafica-20-esp-eng-or-java) |
| 3.0 | [Conversor de unidades con interfaz gráfica 3.0](https://peakd.com/@gabrielr29/conversor-de-unidades-con-interfaz-grafica-30-esp-eng-esp-eng-or-java) |
| Nueva función | [¡Segunda función añadida! (Programa multifunción)](https://peakd.com/@gabrielr29/segunda-funcion-anadida-programa-multifuncion-esp-eng-or-java) |
| Contexto | [Novedades del curso de Python y repasos en Java](https://peakd.com/@gabrielr29/novedades-del-curso-de-python-y-repasos-en-java-esp-eng) |

## Más contenido

- Blog en PeakD: [@gabrielr29](https://peakd.com/@gabrielr29)
- Más ejercicios de Java: [Java-Exercises](https://github.com/gabrielr29/Java-Exercises)
- Ejercicios de C y C++: [C-and-C-plus-plus-Exercises](https://github.com/gabrielr29/C-and-C-plus-plus-Exercises)
- LinkedIn: [gabriel-r-a4b071336](https://www.linkedin.com/in/gabriel-r-a4b071336)

---

<div align="center">

*Si el proyecto te sirvió, deja una estrella al repositorio.*

</div>
