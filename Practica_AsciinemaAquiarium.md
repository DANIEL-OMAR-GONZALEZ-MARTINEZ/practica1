# Práctica: Habilidades básicas de consola con Asciinema  

**Alumno:** Daniel Omar González Martínez  
**Carrera:** Ingeniería Informatica  
**Materia:** Patrones de diseño de software  
**Fecha:** 04 de septiembre de 2025  

---

##  Objetivo
Demostrar habilidades básicas en el uso de la terminal de Linux dentro de una instancia EC2, registrando la sesión con **Asciinema** y cerrando la práctica con programas decorativos y **Asciiquarium**.

---

##  Procedimiento

### 1. Iniciar grabación
```bash
asciinema rec
# Daniel Omar González Martínez
```

### 2. Actualización del sistema
```bash
sudo apt update
sudo apt upgrade -y
```

### 3. Ejecución de comandos básicos de Linux
```bash
whoami
pwd
ls -l
top
uname -a
```

### 4. Programas decorativos
```bash
sudo apt install sl cowsay fortune -y
fortune | cowsay
sl
```

### 5. Descargas e instalaciones

# Instalar dependencias necesarias
sudo apt install libcurses-perl -y
sudo apt-get install libterm-animation-perl -y
sudo apt install cpanminus libcurses-perl -y

# Descargar Asciiquarium
wget https://raw.githubusercontent.com/cmatsuoka/asciiquarium/master/asciiquarium

# Dar permisos de ejecución y moverlo a binarios del sistema
chmod +x asciiquarium
sudo mv asciiquarium /usr/local/bin/

# Instalar módulo Perl requerido
sudo cpanm Term::Animation

# Verificar versión de Perl (opcional)
perl -v

# Ejecutar Asciiquarium
asciiquarium

### 6. Finalizar grabación
- Presiona **Ctrl+D**.

### 7. Enlace de la grabación
[![asciicast](https://asciinema.org/a/HxwCDRA98VknTrR1Tp7Z49cD5.svg)](https://asciinema.org/a/HxwCDRA98VknTrR1Tp7Z49cD5)

---
