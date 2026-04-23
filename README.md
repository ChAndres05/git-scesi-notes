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


## CLASE 2

### States y commits

Se mencionó un poco de lo que hicimos la clase pasada y luego ya entramos al tema principal: **los estados de Git** y los **commits**.

### Los estados de Git

Git maneja 3 estados principales:

- **Directorio de trabajo**
- **Stage area**
- **Repositorio local**

#### Directorio de trabajo

Es nuestra carpeta local, o sea donde estamos trabajando en la laptop.  
Ahí creamos, editamos, renombramos o eliminamos archivos, mientras Git observa lo que pasa.
Dentro de esta fase vimos dos estados importantes:

- **Untracked**: Git ve un archivo nuevo, pero todavía no lo está siguiendo.
- **Modified**: Git ya conocía ese archivo, pero detectó que su contenido cambió, se eliminó o se renombró.

Cualquier archivo que no esté en el `.gitignore` puede pasar automáticamente a uno de esos estados, dependiendo de lo que hagamos.

#### Stage area

Es el área de espera o preparación.  
Aquí Git ya vio nuestros cambios, pero todavía no los guardó en el historial.
En esta parte básicamente le decimos a Git: esto sí lo quiero tomar en cuenta para mi próximo punto de guardado.

#### Repositorio local

Es la fase confirmada.  
Aquí ya se crea el punto de guardado con los cambios que estaban preparados y esos cambios pasan a formar parte del historial del repositorio.
También nos mostró el diagrama de las fases de Git, pero de momento solo vimos la parte local.

### Ejemplo que hizo en terminal

Para explicar mejor el tema fue mostrando varios comandos.
Primero usó:

```bash
git status
```

Con eso mostró el estado actual del repositorio y qué archivos estaban siendo observados por Git.
Luego creó un archivo .gitignore con:

touch .gitignore

Y volvió a usar:

git status

Después entró a editar el README.md con:

nano README.md

Agregó datos, guardó cambios y volvió a revisar el estado con git status.
También mostró:
```bash
git log
```
para ver el historial de commits.
Luego eliminó el README.md y volvió a hacer git status para explicar qué pasa cuando Git ya conocía un archivo y este es eliminado.
Por una pregunta de un compañero volvió a explicar bien la diferencia entre untracked y modified.
Sobre git init
Nos aclaró que git init se aplica a la carpeta donde lo ejecutamos.
Por eso dijo que no debemos hacerlo en el Escritorio completo, porque si creáramos el repo ahí, Git podría empezar a observar todo lo que hay en el escritorio.
Por eso nos pidió crear una carpeta aparte, destinada solo para nuestros apuntes y trabajo.

### ¿Qué hace .gitignore?

Luego explicó el uso de .gitignore.
La idea es decirle a Git qué archivos o carpetas no queremos que vea ni tome en cuenta.
Por ejemplo, creó un archivo .env con:
```bash 
touch .env
nano .env
```
y explicó que ese tipo de archivo normalmente puede guardar llaves, credenciales o datos sensibles que no deberíamos subir al repositorio.
Si queremos ignorar un archivo o una carpeta, lo escribimos dentro del .gitignore.
Ejemplos:
```bash
.env
node_modules/
```
Nos dijo que una vez agregado al .gitignore, Git ya contempla esa regla y deja de tomar en cuenta ese archivo o carpeta.

### Cómo retroceder cambios

Tocó también un caso muy real: cuando uno programa sin pensar mucho, avanza rápido y luego quiere volver atrás porque algo salió mal.
Ahí explicó el comando:
```bash 
git restore <archivo>
```
Este comando hace que el archivo vuelva a su estado anterior.
Ejemplo:
```bash
git restore README.md
```
Nos recalcó que esto borra físicamente los cambios que hicimos en ese archivo, así que hay que tener cuidado.
También vimos que sirve para recuperar archivos eliminados, siempre que Git ya los estuviera siguiendo.
Pasar archivos al stage area
Luego entramos a la parte de preparar cambios para un commit.
Para añadir un archivo específico al stage area:
```bash
git add <archivo>
```
Ejemplo:
```bash
git add README.md
```
Si queremos agregar todo lo observado por Git:
```bash
git add .
```
Ahí también dijo que antes de lanzarnos directo a git add ., primero hay que entender bien todo lo básico.
Sacar archivos del stage area
Si no estamos seguros de haber agregado algo al stage area, podemos retroceder con:
```bash
git restore --staged <archivo>
```
Ejemplo:
```bash
git restore --staged README.md
```
Esto fue importante porque dijo que examen podría venir una pregunta sobre qué hace exactamente --staged.
La idea es que el archivo salga del stage area y vuelva al estado anterior, pero sin borrar su contenido 
del directorio de trabajo.

### Hacer commits

Después nos enseñó a hacer commits.
La forma corta es:
```bash
git commit -m "mensaje"
```
Explicó que con eso se crea el punto de guardado y los cambios pasan del stage area al repositorio local.
Luego mostró otra vez:
```bash
git log
y también:
git log --oneline
```
para ver el historial completo o resumido.

- **Deshacer el último commit**
Explicó cómo deshacer el último commit con:
```bash
git reset --soft HEAD~1
```
La idea es que el commit desaparece del historial, pero los cambios no se pierden.
Después dijo que si usamos git log, ese commit ya no aparece, porque regresamos al estado anterior del historial.
También avisó que este comando hay que usarlo con cuidado y que más adelante explicará por qué puede ser peligroso si se usa mal o sin entender bien sus parámetros.
Resumen rápido de las 3 fases
En resumen, el flujo local de Git sería así:

Directorio de trabajo: creo, modifico o elimino archivos.

Stage area: preparo lo que sí quiero guardar.
Repositorio local: confirmo los cambios con un commit y pasan al historial.

### Buenas prácticas
Entramos al tema de buenas prácticas.
La idea fue que no debemos hacer commits de cualquier forma, ni poner mensajes vagos como cambios o cosas así.

### Commits atómicos

La primera buena práctica fue hacer commits atómicos.
Eso significa que cada commit debe representar un solo cambio lógico, pequeño y completo.
O sea, si hice una sola mejora concreta, hago un commit por eso.
No debería mezclar muchas cosas distintas en un solo commit.

Nos puso un ejemplo con una función de suma y otra de multiplicar.
Un mal commit sería algo como:
```bash
git commit -m "added sum and multiply functions"
```
Porque ahí se están metiendo dos cambios en un solo commit.
Lo correcto hubiera sido hacer dos commits, uno para cada cambio.
También comentó que se puede reescribir el mensaje de un commit, pero que eso cambia el ID del commit.
Cómo escribir buenos commits
Nos dijo que los commits deben ser:

descriptivos
directos
en inglés
con verbo imperativo

Ejemplos de verbos imperativos:

- **Add**
- **Change**
- **Fix**
- **Remove**

### Reglas para los mensajes de commit

Las reglas que nos pidió seguir fueron estas:

- **Hacer commits atómicos**
- **Nada de commits gigantes con muchas cosas mezcladas.**
- **Usar verbos imperativos**

Ejemplo: Add, Fix, Change, Remove.

No usar punto final ni puntos suspensivos
Se puede usar coma si hace falta, pero no cerrar con punto.
No exceder 50 caracteres en la descripción
La idea es ser corto y claro.

- **Usar prefijos**
Para que el historial sea más ordenado y semántico.

La forma recomendada fue:
```bash
git commit -m "<tipo>: <descripción>"

Ejemplo:

git commit -m "feat: Add new search feature"
```

### Prefijos
#### Prefijos que mostró

Los prefijos que vimos fueron:

- **feat: nueva funcionalidad**
- **fix: corrección de bug**
- **perf: mejora de rendimiento**
- **build: cambios de instalación o build**
- **ci: cambios de integración continua**
- **docs: cambios en documentación**
- **refactor: refactorización**
- **style: formato o estilo**
- **test: pruebas**

En nuestro caso, como estamos trabajando apuntes en el README.md, el prefijo que más usaremos será:
docs:
Commit largo con más detalle
También explicó qué pasa si el commit necesita más contexto.
En ese caso se puede usar:
git commit
sin -m, y ahí se abre el editor por defecto, que normalmente será vim.
La primera línea será el título del commit y luego abajo se puede escribir una descripción más detallada del cambio.

#### Lo que quiere en nuestros commits

Nos dijo que quiere que nuestros commits de clase sigan esas reglas:

- **commits atómicos**
- **verbo imperativo**
- **sin punto ni puntos suspensivos**
- **menos de 50 caracteres en la descripción**
- **con prefijo**

También mencionó que debemos saber los commits que hicimos en clase y que el avance de esta clase 2 podría tomarnos uno o dos commits, dependiendo de cómo lo organicemos.

### Recomendación si faltamos
Si por algún motivo no podemos entrar a una clase, dijo que al final de los apuntes de esa clase pongamos el motivo de la falta y algo que justifique por qué no asistimos.