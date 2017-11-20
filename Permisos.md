** PERMISOS EN ARCHIVOS Y DIRECTORIOS (linux) **
Octal = (Binario) permisos (r "lectura"; w "escritura"; x "ejecución")
- 0 = (000) --- = sin acceso  
- 1 = (001) --x = ejecución
- 2 = (010) -w- = escritura
- 3 = (011) -wx = escritura y ejecución
- 4 = (100) r-- = lectura
- 5 = (101) r-x = lectura y ejecución
- 6 = (110) rw- = lectura y escritura
- 7 = (111) rwx = lectura, escritura y ejecución

→ 3 partes para los permisos de archivos y directorios en Linux (USUARIO-GRUPO-OTROS) [ls -l]
```
**-rwx.rwx.r-x**
** U  .G  .O
```

- [CHATTR](https://www.solvetic.com/tutoriales/article/1458-entender-los-permisos-linux-chmod/)
- [setuid, setgid, sticky bit](http://rm-rf.es/permisos-especiales-setuid-setgid-sticky-bit/)


