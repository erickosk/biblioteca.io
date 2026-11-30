# Sistema de Biblioteca (consola, Java)

![CI](../../actions/workflows/ci.yml/badge.svg)

Aplicación de consola para registrar libros, buscarlos y controlar préstamos y devoluciones. Los datos se guardan en `data/biblioteca.txt`.

## Estructura
```
biblioteca/
├── src/        Main, Libro, Biblioteca, Almacenamiento
├── data/       biblioteca.txt (se crea al ejecutar)
├── docs/       diagrama de flujo, manual de usuario, guía de GitHub
└── .github/    CI (compila y prueba en cada push / PR)
```

## Compilar y ejecutar
Requiere JDK 11 o superior.
```bash
javac -encoding UTF-8 -d out src/*.java
java -Dfile.encoding=UTF-8 -cp out Main
```
Ejecuta siempre desde la raíz del proyecto (así `data/` queda en el lugar correcto).

## Ejecutar en GitHub (sin instalar nada)
- **GitHub Actions**: cada push o Pull Request compila el proyecto y corre una prueba automática (pestaña *Actions*).
- **Codespaces**: *Code → Codespaces → Create codespace*, abre la terminal y usa los comandos de arriba.

## Documentación
- [Diagrama de flujo](docs/diagrama_flujo.md)
- [Manual de usuario](docs/manual_usuario.md)
- [Guía de GitHub y presentación](docs/guia_github.md)
