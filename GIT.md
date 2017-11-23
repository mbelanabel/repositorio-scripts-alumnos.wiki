**GIT, DE FORMA LOCAL**
- [guia para github ,escritorio](https://blog.desdelinux.net/guia-rapida-para-utilizar-github/)
- [Fundamentos Git](https://git-scm.com/book/es/v1/Empezando-Fundamentos-de-Git)
- [Tutorial Git](https://fortinux.gitbooks.io/humble_tips/capitulo_1_usando_aplicaciones_en_linux/tutorial_instalar_y_configurar_git_en_gnulinux.html)

```

**instalación en Linux (para Windows consultar tutoriales arriba) 
sudo apt-get install git

** configuración incial
git config --global user.name "nombre_usuario"
git config --global user.email "email_id"

** CONEXIÓN ssh segura (crear clave)
ssh-keygen -t rsa -C "usuario@email.com"
cat ~/.ssh/id_rsa.pub
!! una vez creada la clave pública 
   -- copiar en cuenta de Git /(la clave SSH) : https://github.com/settings/ssh

** VERIFICAR
https://github.com/settings/ssh

** clonar el repositorio de GIT HUB en local
git clone git@github.com:mbelanabel/repositorio-scripts-alumnos.git

** con los pasos no debería dar problema alguna;
** no obstante arriba están los enlaces a tutoriales y documentación
** para posterior configuración y manejo de git en local
** y descargar con mayor comodidad los scripts. 
** importante: siempre "es bueno" disponer de otra copia, nunca se sabe cuando la vas a necesitar,
** y no está de mal tener alguna más, a gusto de cada uno.  
**
**
```