# Trabajo Individual

**Nombre:** Andrés Orlando Chávez Rosales 
**Repositorio:** git_clases_scesi  
**Celular:** 67487957
**Email:** andresochavezr@gmail.com

---

# CLASES_DE_GIT

## GIT

### ¿Qué es Git?

Git es un sistema de control de versiones distribuido.
En mis palabras, sirve para guardar cambios de archivos y tener versiones anteriores por si algo sale mal.
Yo lo entendí como en los videojuegos cuando hay checkpoints o puntos de guardado: si pierdes, no regresas al inicio, sino al punto más cercano donde guardaste.  
Con Git pasa algo parecido, porque puedes volver a una versión anterior de tu trabajo.
Además, no es solo para una persona, sino también para colaboración, porque varias personas pueden entrar, trabajar y ver qué hizo cada una. Por eso se dice que es un sistema de control de versiones distribuido.

### ¿Cómo nació Git?

Git fue creado por **Linus Torvalds**, el creador de Linux, nuestro dios jajajaj.
Nos contó más o menos que por algunos problemas que hubo con otras herramientas para manejar versiones, al final él mismo terminó creando Git.  
La idea que entendí es que prácticamente se encerró como 2 o 3 semanas y lo hizo.

### Instalación de Git

Se instaló Git en **Linux y Windows**.
Para comprobar si estaba bien instalado, en ambos casos se usó:
```bash
git --version 

```
También explicó cómo era la instalación en Windows y qué opciones se iban seleccionando o qué había que tener en cuenta.

### Configuraciones

Después configuró las credenciales de Git.
```bash
git config --global user.name "Nombre Completo"
git config --global user.email "correo para Git y GitHub"
git config --global core.autocrlf true
git config --list 
```

Lo que entendí de eso:
user.name sirve para poner tu nombre
user.email sirve para poner tu correo
core.autocrlf true ayuda con los saltos de línea
git config --list muestra las configuraciones que ya están puestas

Primero lo mostró en Linux y luego también en Windows.

### SISTEMA DE PUNTUACIÓN
Fase 2 - Git
Examen presencial: 50 puntos
Trabajo grupal: 30 puntos
Trabajo individual: 10 puntos
Asistencia: 9 puntos
Form del 19 de abril: 1 punto
Puntos extra: máximo 10 puntos

Total: 100 puntos

También dijo que en el examen puede entrar cualquier cosa mencionada en clase, hasta detalles pequeños o cosas que parecen no tan importantes.

### Trabajo grupal

Luego mencionó el trabajo grupal.

Se hará en grupos de 4
Hay que hacer un mini proyecto
Puede ser en el lenguaje que queramos
La entrega es hasta el 2 de mayo a las 21:00
Es grupal sí o sí

#### Se evaluará:

la participación de todos
el uso de Git Flow
buenas prácticas en ramas y commits
el README

#### El README del proyecto grupal debe tener:

nombre del equipo
integrantes
nombre del proyecto
descripción del proyecto
explicación de cómo correr o ejecutar el mini proyecto

### Trabajo individual

Cada uno debe crear su propio repositorio desde el día 1.

Debe tener un README.md, donde pondremos nuestros apuntes con nuestras palabras o un poco de ayuda, pero no hacerlo full IA porque dijo que no lo hagamos así.
También se revisarán los commits, así que deben ser avances diarios y con buenas prácticas, no hacer todo a última hora.
Si usamos imágenes, se las puede poner en una carpeta llamada:
images
o img

Y todo debe estar usando formato Markdown.
Asistencia, puntos extra y aprobación
Después habló de cómo será la toma de lista.
Dijo que va a mandar un formulario durante la clase y que solo estará abierto unos minutos, como entre 5 y 10 min.
También dijo que los puntos extra pueden llegar hasta 10 puntos máximo por persona.
Luego tocó el punto de aprobación y confirmó que sigue siendo con 65 puntos, sin cambios.
Y eso fue todo.

#### Comentario random del auxi
dijo que su laptop estaba en el cretácico jajaja.

### Lo que mostró en terminal:
Nos enseñó en la terminal de Git crear nuestra carpeta donde trabajaremos el README.md.
Ese archivo lo podemos trabajar con lo que gustemos, por ejemplo:

nano
vim
Visual Studio Code
u otro editor
Markdown básico

Nos indicó que:
# sirve para título
## sirve para subtítulo
### sirve para subsubtítulo

Y que hay que dar enter para que no todo quede pegado como el mismo subtítulo.
Entonces ahí tienen que estar nuestros subtítulos, por ejemplo:
Clase 1
Clase 2
y así
Mostrar código

También dijo que para mostrar código se usan tres comillas invertidas o tres tildes.
Ejemplo:
```bash
git --version 
```

luego guardar.
### Imágenes
Para imágenes nos dijo que investiguemos cómo ponerlas.

### Comandos que mostró o mencionó
Nos mostró:
```bash 
ls -a
```
Luego lanzó spoiler de lo que se avanzará después:
``` bash 
git status
``` 
E hizo un commit rápido, aunque dijo que era más como ejemplo y medio con malas prácticas:
``` bash
git commit -m "Primer commit"
```
Archivos que debería tener el repo
También quedó que un repositorio debería tener por lo menos:
README.md
.gitignore
El README.md para explicar el repositorio y en este caso poner nuestros apuntes.
El .gitignore para evitar subir archivos que no queremos al repo.

### Aclaraciones finales
Nos dijo que por ahora lo importante era:
crear nuestra carpeta para este proyecto
hacer nuestro README.md
poner primero el trabajo individual
luego nuestros datos
después trabajar los subtítulos o temas de las diapositivas con nuestros apuntes

Luego respondió dudas de cómo serían los commits.
Nos dijo que si hacemos nuestro commit antes, acompañando el avance real, sí vale.
Pero si lo hacemos después solo por cumplir, ya no cuenta igual.
También nos dijo que creemos nuestra carpeta para este proyecto, luego hagamos el README.md y después el commit.

### Fecha de entrega
Primero dijo 2 de abril, pero luego se cambió al 2 de mayo porque nosotros observamos que la fecha anterior ya había pasado.