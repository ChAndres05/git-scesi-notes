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

## CLASE 3

### GitHub y SSH

Iniciamos la clase en la terminal de Git y esta vez vimos cómo conectar nuestro repositorio local con **GitHub**.

### ¿Qué es GitHub?

GitHub es una plataforma en la nube para alojar proyectos y trabajar con Git.  
Yo lo entendí como que **Git** crea los puntos de guardado y **GitHub** es el lugar donde esos cambios se suben, se almacenan y se comparten con otras personas.

En otras palabras:

- **Git** = sistema de control de versiones
- **GitHub** = plataforma donde se suben y socializan esos cambios

### Crear cuenta en GitHub

Primero se empezó creando la cuenta de GitHub.

Nos indicó que pongamos nuestro nombre y que la cuenta sea personal.  
Fue haciendo todo el proceso paso a paso, desde el registro hasta los captchas.

Después creó un repositorio en GitHub y nos dijo que nosotros también debíamos crear el nuestro para subir el repositorio local donde ya tenemos nuestro `README.md`.

### Crear un repositorio en GitHub

Nos mostró cómo crear el repositorio paso a paso.

La idea fue:

1. Ir a la sección de repositorios en GitHub
2. Hacer click en **New**
3. Poner el nombre del repositorio
4. Si queremos, agregar una descripción
5. Crear el repositorio

Nos dijo que en este caso no marcó opciones extra al momento de crearlo.

### SSH vs HTTPS

Luego vimos la diferencia entre **SSH** y **HTTPS**.

#### HTTPS

Cuando usamos HTTPS para clonar o subir cambios, GitHub nos pedirá autenticarnos varias veces, incluso con token.  
Eso se vuelve cansino y molesto.

#### SSH

Con SSH configuramos una llave en nuestra PC o laptop y la enlazamos con GitHub.  
Así ya no nos pide autenticarnos cada rato.

Por eso nos recalcó que lo recomendable es **usar siempre SSH key**.

### Configuración de SSH

Nos dijo que todo esto lo hagamos en:

- terminal normal si estamos en Linux
- **Git Bash** si estamos en Windows

El comando importante para generar la llave fue:

```bash
ssh-keygen -t ed25519 -C "tu-correo@email.com"
```
Nos dijo que ese comando puede venir como pregunta de examen, porque sirve para generar la llave SSH.

Después se usa:
```bash
cat ~/.ssh/id_ed25519.pub
```
Con eso vemos la llave pública y la copiamos.
Luego en GitHub hay que ir a:

Settings
SSH and GPG keys
New SSH key

Ahí pegamos la llave, le ponemos un nombre y la agregamos.
Después se prueba la conexión con:
```bash
ssh -T git@github.com
```
Con eso verificamos si la conexión con GitHub usando SSH ya quedó funcionando.
Conectar el repositorio local con GitHub
Una vez creado el repo en GitHub, vimos cómo conectar el repositorio local con el remoto.

Primero se agrega el remoto:
```bash
git remote add origin git@github.com:TuUser/TuRepo.git
```
Nos explicó que:
remote es el enlace al repositorio externo
origin es el apodo que Git le da por defecto a esa URL
Luego se cambia o asegura el nombre de la rama principal con:
git branch -M main
Y después se sube el repositorio con:
```bash 
git push -u origin main
```
Para esto ya debíamos tener:
el repo local inicializado con git init
al menos un commit inicial hecho
Ver commits antes de subir
También revisó los commits con:
```bash
git log --oneline
```
Eso nos sirve para ver el historial resumido de commits antes de subir los cambios.
Subir y bajar cambios
Luego vimos los comandos para subir y bajar cambios.
Para subir cambios:
```bash
git push origin <rama>
```
Por ejemplo:
git push origin main
Para bajar cambios del servidor:
git pull origin <rama>

Por ejemplo:
git pull origin main
Clonar un repositorio

Después vimos cómo clonar un repositorio.
Con SSH:
```bash
git clone "git@github.com:TuUser/TuRepo.git"
```
Con HTTPS:
```bash
git clone "https://github.com/TuUser/TuRepo.git"
```
Nos dijo que si por accidente clonamos con HTTPS, podemos cambiar el remoto a SSH con:
```bash
git remote set-url origin "git@github.com:TuUser/TuRepo.git"
```
Y si queremos ver a qué repositorio remoto está conectado nuestro proyecto:
```bash
git remote -v
```
Ejemplo práctico que hicimos
Primero quisimos clonar el repositorio que habíamos subido.
Después hizo cambios en el README.md y seguimos el flujo normal:
git status
git add README.md
git commit -m "mensaje"
git push

Ahí fue revisando quién estaba haciendo buenos commits.
Commit bueno que se vio en clase
En clase escogió un commit que le pareció bueno, que era algo como:
git commit -m "docs: add new fruit in README.md"
Dijo que estaba bien encaminado, pero luego se vio otro commit mejor y se corrigió usando amend.

#### Corregir el último commit

Para corregir el último mensaje del commit vimos:
```bash
git commit --amend -m "docs: add pear to fruit list in README.md"
```
Con eso se cambia el último mensaje del commit sin hacer uno nuevo aparte.

Luego vimos que al subir con git push usando HTTPS había problemas de autenticación, contraseñas y tokens, y por eso reforzó la idea de que es mejor trabajar con llaves SSH.

#### ¿Por qué es mejor SSH?

Nos quedó claro que con SSH evitamos:

poner contraseña cada rato
depender de autenticación repetida
problemas molestos al subir cambios

Por eso repitió que es mejor crear llaves y dejar esa configuración lista desde el principio.

#### Ver cambios en GitHub

Una vez que se subieron los cambios, vimos en GitHub que ya aparecía la modificación en el README.md, en este caso el cambio sobre la pera.

También vimos que en GitHub se puede revisar:

el código
los commits
los archivos agregados
el historial del repositorio

Y nos dijo que eso debíamos hacerlo nosotros mismos porque este trabajo es individual.

### Recomendaciones y notas extra

También habló de algunos beneficios de GitHub para estudiantes y de herramientas que podemos obtener por ser estudiantes.

Mencionó además un bug o detalle con dominios .dev para portafolios, y fue comentando cosas útiles relacionadas con eso.

### Repositorio especial con nuestro nombre

Como último, nos enseñó un truco interesante: crear un repositorio con nuestro mismo nombre de usuario de GitHub.

Dijo que GitHub lo detecta como un repositorio especial y eso nos puede servir como una especie de portafolio o presentación personal, como si fuera un CV más visible.

Nos recomendó hacerlo porque vale puntos extra.
Nos dijo que ahí pongamos cosas como:

nombre
descripción
contactos
tecnologías que usamos

Y que se vea:

en inglés
llamativo
detallado

Y soltó el chiste de que si una empresa nos contrata, ya serían 10 puntos jajajaj.

### Material de clases

También indicó que se creará un Drive para cargar todo el material de las clases.

## CLASE 4

### Remote, SSH múltiple y checkout

En esta clase vimos más a detalle cómo Git se conecta con repositorios remotos, cómo manejar más de una cuenta de GitHub con SSH y cómo movernos entre commits usando `git checkout`.

La idea principal fue entender que Git no solo guarda cambios localmente, sino que también necesita saber a qué repositorio remoto mandar o traer información.

### Git remote

`git remote` sirve para manejar las conexiones entre nuestro repositorio local y un repositorio remoto, como GitHub.
Yo lo entendí como un puente entre mi carpeta local y el repositorio en la nube.  
Ese puente tiene una URL, pero para no escribirla completa cada vez usamos un apodo, que normalmente es `origin`.

### Comandos de remote

```bash
git remote -v
```

Muestra las URLs remotas a las que está conectado nuestro repositorio.  
Sirve para verificar a dónde se están subiendo o desde dónde se están bajando los cambios.

```bash
git remote add origin "url"
```

Agrega una conexión remota al repositorio local.  
`origin` es el apodo que se usa normalmente para referirse a esa URL.

```bash
git remote set-url origin "nueva-url"
```

Cambia la URL del repositorio remoto.  
Sirve cuando queremos cambiar de HTTPS a SSH o cuando queremos que el repositorio apunte a otro remoto.

### SSH múltiple

Después vimos cómo usar varias llaves SSH.
Esto es útil cuando tenemos más de una cuenta de GitHub en la misma computadora.  
La idea es que cada cuenta tenga su propia llave SSH para que no se mezclen.
El auxi lo explicó como si cada cuenta fuera una puerta y cada llave SSH fuera la llave de esa puerta.  
Si usamos la misma llave para todo, después Git puede confundirse con qué cuenta debe trabajar.

### Comandos para SSH múltiple

```bash
ssh-keygen -t ed25519 -C "correo@gmail.com" -f ~/.ssh/id_miname
```

Crea una nueva llave SSH con un nombre específico.  
La parte importante es `-f`, porque permite guardar la llave con otro nombre y así no sobrescribir una llave anterior.

```bash
cat ~/.ssh/id_miname.pub
```

Muestra la llave pública.  
Esa llave es la que se copia y se agrega en GitHub, dentro de las configuraciones de SSH.

```bash
ssh -T git@github-miname
```

Prueba si la conexión SSH funciona con el host configurado.  
Si todo está bien, GitHub responde indicando que la autenticación fue correcta.

### Archivo config de SSH

Para usar varias llaves SSH se crea un archivo llamado `config` dentro de la carpeta `.ssh`.
Ese archivo le dice a la computadora qué llave debe usar según el host que escribamos.

Las partes importantes son:

- `Host`: es el alias o apodo de la conexión.
- `HostName`: es el servidor real al que nos conectamos.
- `User`: en GitHub siempre se usa `git`.
- `IdentityFile`: indica la ruta de la llave privada que se usará.

Lo importante es que cada cuenta tenga un `Host` diferente para que Git sepa qué llave usar.

### Clonar con el host correcto

Cuando usamos SSH múltiple, debemos clonar usando el host que configuramos.

```bash
git clone git@github-miname:usuario/repositorio.git
```

Este comando clona un repositorio usando el host configurado en el archivo `config`.
Si usamos el host incorrecto, Git puede intentar trabajar con otra llave y otra cuenta.

### Configuraciones locales

También vimos las configuraciones locales de Git.
Antes habíamos usado configuraciones globales con `--global`, que afectan a toda la computadora.  
Pero cuando usamos varias cuentas, puede que queramos que un repositorio use otro nombre y otro correo.

Para eso usamos configuración local, que solo afecta al repositorio actual.

```bash
git config user.name "Mi nombre"
```

Configura el nombre de usuario solo para el repositorio actual.

```bash
git config user.email "correo@gmail.com"
```

Configura el correo solo para el repositorio actual.

```bash
git config --list
```

Muestra las configuraciones actuales de Git.
La diferencia importante es:

- con `--global` afecta a toda la computadora
- sin `--global` afecta solo al repositorio actual

Esto importa porque los commits quedan registrados con ese nombre y correo.

### Git checkout

Luego vimos `git checkout`.

Este comando sirve para movernos entre ramas o commits.  
También permite revisar cómo estaba el proyecto en un punto anterior del historial.
Yo lo entendí como viajar en el tiempo dentro del repositorio, pero más para mirar que para tocar cosas.

```bash
git log --oneline
```

Muestra los commits de forma resumida.  
Sirve para ver el historial y copiar el hash de algún commit.

```bash
git checkout <hash>
```

Nos lleva a un commit antiguo.  
Sirve para revisar cómo estaba el proyecto en ese momento.

```bash
git checkout main
```

Nos devuelve a la rama principal.

```bash
git checkout <nombre-rama>
```

Cambia a otra rama existente.

### Detached HEAD

Cuando hacemos checkout a un commit antiguo, Git entra en un estado llamado `Detached HEAD`.
Esto significa que ya no estamos parados en una rama, sino directamente en un commit.

Se puede revisar el código y ver archivos antiguos, pero no conviene trabajar mucho ahí porque los cambios pueden quedar sueltos si no se guardan en una rama.

```bash
git checkout -b rama_nueva
```

Crea una nueva rama desde el punto donde estamos.  
Sirve para conservar cambios hechos desde un commit antiguo.

```bash
git log --graph
```

Muestra el historial con forma de ramas o bifurcaciones.  
Sirve para ver mejor cómo se separan los commits entre ramas.

### Cuidado antes de hacer checkout

Antes de movernos entre commits o ramas, es mejor revisar el estado del repositorio.

```bash
git status
```

Muestra si tenemos cambios pendientes.
Si hay cambios sin guardar, Git puede no dejarnos hacer checkout para evitar que perdamos trabajo.

### Buenas prácticas con checkout

Lo que me quedó de esta parte es:

- no trabajar mucho tiempo en `Detached HEAD`
- usar checkout a commits antiguos más que todo para revisar
- antes de viajar al pasado, dejar limpio el directorio de trabajo
- si vamos a hacer cambios importantes, mejor crear una rama
- revisar siempre el estado con `git status`

### Resumen de la clase

En esta clase entendí que `git remote` nos permite conectar nuestro repositorio local con uno remoto.
También vimos que, si usamos varias cuentas de GitHub, necesitamos varias llaves SSH y un archivo `config` para que Git sepa cuál usar.
Además, aprendimos que las configuraciones locales sirven para cambiar el nombre y correo solo en un repositorio.
Por último, vimos que `git checkout` sirve para movernos entre commits o ramas, pero hay que usarlo con cuidado, especialmente cuando entramos en `Detached HEAD`.

## CLASE 5

### Ramas

Al inicio de la clase nos dejó claro algunos cambios, como que el examen será el **2 de mayo**, y también comentó algunos ajustes en la forma de evaluación.

Luego entramos al tema principal de hoy: **las ramas**.

Nos dijo que una rama es básicamente una **bifurcación** de la rama principal.  
Yo lo entendí como una copia del código en ese momento, pero en otro camino, para poder trabajar aparte sin arruinar lo principal.

También nos mostró de forma visual cómo se ven las ramas en Git y cómo se van separando y luego juntando otra vez. :contentReference[oaicite:0]{index=0}

### ¿Para qué sirven las ramas?

Las ramas nos permiten trabajar de forma más ordenada.  
Por ejemplo, si vamos a hacer una nueva funcionalidad, no la hacemos directo en `main`, sino en otra rama. Así podemos probar, avanzar y recién cuando esté bien, unirla.

También explicó que **HEAD** es el puntero que indica en qué rama o en qué punto estamos posicionados actualmente. :contentReference[oaicite:1]{index=1}

### Ver ramas

Primero mostró este comando para ver qué ramas existen:

```bash
git branch
```
Con ese comando podemos listar las ramas disponibles y además ver en cuál estamos parados actualmente.

### Ver el historial de ramas y commits

También usó este comando para ver el historial de forma más visual:
```bash
git log --graph --oneline --all
```
Con eso se puede ver mejor cómo se van separando las ramas y cómo se conectan con los commits.

### Crear ramas

Luego nos enseñó a crear una rama con:
```bash
git branch feature/new-example
```
La idea es que esta nueva rama nace desde la rama donde estamos posicionados en ese momento.
Después volvió a usar:
```bash
git branch
```
para comprobar que la rama ya existía.

### Cambiarse entre ramas

Para movernos entre ramas vimos checkout y switch.

Con checkout:
```bash
git checkout nombre-rama
```
Y para crear una rama y movernos directamente a ella:
```bash
git checkout -b feature/new-new-branch
```
Ese comando ya hace las dos cosas de una vez: la crea y además nos cambia a esa rama.

Luego también mencionó:
```bash
git switch feature/new-example
Git checkout vs git switch
```
Nos explicó la diferencia entre ambos.

git checkout es más antiguo y multipropósito, porque sirve para cambiar ramas, moverse entre commits y otras cosas.
git switch es más moderno y está más enfocado solo en ramas, por eso evita algunos errores y es más claro al usarlo.

### Borrar una rama

También nos enseñó a borrar ramas con:
```bash
git branch -D nombre-rama
```
Nos dijo que esto se hace normalmente cuando ya terminamos la tarea, ya hicimos el merge y esa rama de trabajo ya no se necesita.

### GitFlow básico

Después entramos a GitFlow básico.

Nos explicó que GitFlow es una forma ordenada de trabajar con ramas para que el proyecto no sea un caos.
La idea es que cada rama tenga un propósito y que no todos trabajen directamente sobre la principal.

Nos mostró que sin GitFlow todo se ve desordenado, pero con GitFlow ya se entiende mejor qué hace cada rama y de dónde nace cada una.

### Ramas principales
#### Main

main es la rama principal.
Nos explicó que normalmente representa lo que ya está listo o en producción.

#### Develop

develop es donde más se trabaja durante el proyecto.
Ahí van cayendo los cambios que todavía están en proceso o en pruebas antes de llegar a main.

### Ramas de apoyo
#### Feature

Las ramas feature se usan cuando vamos a crear una característica nueva.

Ejemplos:
```bash
feature/sum-function
feature/add-search-bar
feature/new-form-user
```
Estas ramas nacen desde develop, se trabaja ahí la funcionalidad, luego se fusionan otra vez en develop y después se eliminan.

#### Release

Las ramas release sirven para preparar una versión que ya está cerca de salir.
Ahí se hacen ajustes finales o pruebas.

Ejemplo:
```bash
release/v1.0.0
```
También mencionaron una rama de apoyo tipo release para QA, por ejemplo:
```bash
git checkout -b releaseqa-sum-function
```
#### Hotfix

Las ramas hotfix son para arreglos urgentes, sobre todo si el problema está en producción.

Ejemplos:
```bash
hotfix/login-authentication-error
hotfix/fix-database-connection-leak
hotfix/security-patch-v1.0.2
```
Nos explicó que estas nacen desde main, no desde develop, porque son parches urgentes y no conviene arrastrar cambios inestables.

### Flujo básico que nos explicó

La idea general fue esta:

Crear main
Crear develop
Crear una rama para la tarea o funcionalidad
Trabajar ahí
Hacer merge a develop
Luego pasar a main
Eliminar la rama que ya terminó su trabajo

Eso sería el flujo más ordenado siguiendo GitFlow básico.

### Reglas para nombrar ramas

Nos dijo que no usemos espacios en los nombres de ramas.
Mejor usar:

-
_
o / cuando siga una estructura como feature/nombre-rama

Por ejemplo:
```bash
feature/new-example
feature/new-form-user
hotfix/api-timeout-emergency
```
### Nota que soltó en clase

En medio de la clase también lanzó una de esas notas random y dijo que React es una libreria y no asi un framework 

### Commits y ramas

También nos comentó que con el commit inicial subimos la rama principal y luego ya vamos creando otras ramas según el flujo de trabajo.

Nos dejó como ejemplo de buen commit algo así:
```bash
git commit -m "feat: add function sumar in script.js"
```
La idea era que el commit sea claro, con prefijo y diciendo exactamente qué se hizo.

Ejemplo rápido que se vio

En los ejemplos fueron saliendo cosas como:
```bash
git init
echo "Landing page" >> README.md
rm scripts.js
```
Más que nada para ir viendo cómo se comportan las ramas con cambios reales.

### Aclaración final

Nos dijo que para esta clase los commits valían hasta las 23:59, solo por esta vez.

Y en general la idea que me quedó es que las ramas sirven para trabajar ordenado, no mezclar todo en main, y seguir un flujo más limpio usando main, develop y ramas de apoyo como feature, release y hotfix.

## CLASE 6

### Merge, fetch, pull y push

Antes de entrar al tema de hoy, el auxi aclaró algunos puntos del trabajo grupal.  
Comentó que al final serían **10 commits por persona** aplicando buenas prácticas, ya no solo 5 como se había hablado antes, porque esta tarea ya la había dejado con más anticipación.

También volvió a remarcar que en el `README` grupal deben ir cosas como:

- nombre completo
- correo
- celular
- y la cara o foto de cada integrante

El tema principal de esta clase fue cómo trabajar en equipo **sin pull requests**, o sea, haciendo el flujo más manual.

### ¿Qué es git merge?

`git merge` significa fusión.  
Nos permite unir ramas para que los cambios de una pasen a otra.

La idea es que si trabajaste en tu rama y todo funcionó bien, no vas copiando commit por commit a `develop`, sino que directamente fusionas la rama completa.

Ejemplo:

```bash
git merge nombre-rama
```
### ¿Qué hace el flag --no-ff?

También explicó que se suele usar:
```bash
git merge --no-ff nombre-rama
```
--no-ff significa no fast forward.

Lo que hace es que Git no aplana la historia de ramas, sino que mantiene visible que existió una rama y además te fuerza a hacer un commit de merge.
Eso sirve para auditoría, para que después se vea claramente cuándo hubo una fusión y de qué rama vino.

Si no se usa eso, Git puede dejar todo como si siempre hubiera estado plano en una sola línea y se pierde un poco la visual del trabajo con ramas.

### ¿Qué es git fetch?

git fetch fue explicado como el comando que primero debemos usar para revisar si hubo cambios en el repositorio remoto.
Yo lo entendí como que Git va, mira y te avisa si hubo cambios nuevos o no.
No necesariamente te mete esos cambios de una al proyecto, pero sí te informa que existen.
```bash
git fetch
```
El auxi recalcó bastante que este comando hay que usarlo siempre antes de empezar a trabajar o antes de subir cambios.

### ¿Qué es git pull?

git pull sí trae los cambios del repositorio remoto a tu rama local.

Ejemplo:
```bash
git pull origin develop
```
Nos dijo que es mejor poner siempre origin y el nombre de la rama para evitar problemas.
O sea, mejor especificar de dónde estás trayendo los cambios.

### ¿Qué es git push?

git push sube tus cambios al repositorio remoto.

Ejemplo:
```bash
git push origin develop
```
También dijo que si no es tu repositorio y es la primera vez que subes tu rama, debes hacerlo con -u para que se cree la rama remota y quede enlazada.
```bash
git push -u origin nombre-rama
```
Después de la primera vez, ya normalmente se puede seguir usando git push sin ese -u.

### Flujo básico de trabajo sin pull requests

La clase estuvo enfocada en trabajar a manito, sin pull requests todavía.

#### El flujo base que nos enseñó fue más o menos este:

git checkout develop
git fetch
git pull origin develop
git checkout nombre-rama
git merge develop

Solo si hubo cambios nuevos en develop y quieres actualizar tu rama
Trabajas en tu rama
```bash
git push origin nombre-rama
# o git push -u origin nombre-rama si es la primera vez
git checkout develop
git fetch
git pull origin develop
git merge --no-ff nombre-rama
# si hay conflictos, resolver manualmente
git add .
git commit
git branch -D nombre-rama
git push origin develop
```

#### La idea general fue:

moverte a develop
hacer fetch
hacer pull
volver a tu rama
trabajar
subir cambios
volver a develop
traer nuevamente lo último
hacer el merge
borrar la rama
subir develop
Lo que más repitió

#### Lo que más repitió en toda la clase fue esto:
```bash
git fetch
git pull origin develop
```
Nos dijo que eso casi había que aprenderlo como Padre Nuestro.

Porque si no traes los cambios recientes antes de trabajar o antes de fusionar, luego aparecen conflictos más feos o mezclas cosas sin darte cuenta.

### Caso 1: merge limpio

El primer caso fue el ideal, cuando no hay conflictos.
Si tu rama no choca con cambios recientes en develop, haces el merge y todo sale tranquilo.
```bash
git checkout develop
git fetch
git pull origin develop
git merge --no-ff nombre-rama
```
Luego Git crea el commit de merge y listo.

Después de eso, como buena práctica, la rama ya usada se borra:
```bash
git branch -D nombre-rama
```
### Caso 2: merge con conflictos

Luego mostró qué pasa cuando dos ramas tocaron el mismo archivo o la misma parte del archivo y Git ya no sabe con cuál cambio quedarse.
Ahí aparecen los conflictos.
Nos mostró que Git mete símbolos raros dentro del archivo, algo así:

<<<<<<< HEAD
código actual
=======
código que viene de la otra rama
>>>>>>> nombre-rama

La idea es que:

arriba de ======= está un lado del cambio
abajo de ======= está el otro lado
y nosotros debemos decidir con cuál quedarnos

Podemos:

quedarnos con uno
quedarnos con el otro
o quedarnos con ambos si tiene sentido

Pero hay que borrar esos símbolos y dejar el archivo bien escrito.

Después de resolver el conflicto:
```bash
git add .
git commit
```
Y recién ahí se termina bien el merge.

#### Cómo entendí los conflictos

Yo entendi si otra persona ya cambió algo en un archivo y yo también cambié esa misma parte desde mi rama, cuando se intenta unir, Git no puede adivinar cuál debería quedar.
Entonces nos deja a nosotros la responsabilidad de revisar y decidir.
Es decir Git detecta el problema, pero el que realmente tiene que entender el código y escoger bien es uno mismo.

### Caso 3: lo más recomendable

La parte más útil de la clase fue cuando explicó que, si tu rama ya se quedó vieja y develop avanzó bastante, lo más recomendable no es esperar hasta el final para chocar con todo en develop.

Lo mejor es traer develop a tu propia rama primero:
```bash
git checkout develop
git fetch
git pull origin develop
git checkout mi-rama
git merge develop
```
Si hay conflictos, los arreglas en tu rama, no en develop.

Eso reduce el riesgo de romper la rama principal del equipo y hace que cuando luego fusiones tu rama en develop, haya menos problemas.
Después de resolver en tu rama:
```bash
git add .
git commit
```
Y sigues trabajando normal.
Luego, cuando ya terminas:
```bash
git checkout develop
git fetch
git pull origin develop
git merge --no-ff mi-rama
git push origin develop
```
#### ¿Por qué este tercer caso es mejor?

Porque si tu rama fue creada hace rato y develop ya cambió mucho, entonces al final puedes terminar resolviendo conflictos hasta por cosas que ni tocaste directamente.
En cambio, si vas actualizando tu rama con develop de vez en cuando, mantienes tu trabajo más al día y el merge final se vuelve más tranquilo.
No evita todos los conflictos, pero sí reduce bastante el desorden.

### Comunicación en equipo

Otra cosa que recalcó fue la comunicación.

Dijo que cuando alguien haga merge a develop y suba cambios, debería avisar al grupo algo como:
```bash
chicos, ya subí cambios a develop, bájenselos
```
Porque si nadie avisa nada y todos trabajan como lobos solitarios, los conflictos se acumulan más.

Buenas prácticas que quedaron claras en esta clase:

siempre hacer git fetch y git pull origin develop antes de trabajar
siempre hacer git fetch y git pull origin develop antes de fusionar en develop
si tu rama quedó vieja, primero fusiona develop en tu rama
usar git merge --no-ff para no perder el historial de ramas
resolver conflictos con calma y revisando manualmente
borrar ramas terminadas
avisar al equipo cuando subas cambios importantes a develop

### Sobre el trabajo grupal

También dijo que el trabajo grupal sigue hasta el sábado 2 de mayo a las 21:00.

Remarcó que no espera la octava maravilla del mundo, sino algo simple pero bien trabajado, con muchos commits, buen uso de GitFlow y un README decente.
Además, dijo que el grupo debe tener logo, y que si se hacen uno bonito para el README grupal hasta podía dar puntos extra.

### Idea final que me quedó

La idea más importante de esta clase fue que trabajar en equipo con Git no es solo hacer commits y ya, sino saber:
```bash
cuándo traer cambios
cuándo fusionar
cómo resolver conflictos
cómo no romper develop
y cómo comunicarse con el equipo
```
En resumen, antes de subir o fusionar, primero hay que mirar y traer lo nuevo, y si mi rama ya está desactualizada, mejor arreglarla primero en mi propia rama antes de tocar develop.

## CLASE 7

### Pull Requests

En esta clase vimos los **Pull Requests**, también llamados **PRs**.

Yo lo entendí como la forma más profesional y más segura de trabajar con GitHub en equipo.  
En vez de que cualquiera haga merge directo a `develop` o `main`, primero se crea una solicitud para que los demás revisen qué cambios se quieren unir al código base.

O sea, el PR sirve para:

- mostrar qué cambios se hicieron
- revisar el código antes del merge
- comentar observaciones
- pedir cambios si algo está mal
- aprobar recién cuando todo esté correcto

### ¿Por qué usamos PRs si ya podemos trabajar sin ellos?

Porque trabajar directo sobre el repositorio puede ser riesgoso.

El auxi explicó que si cualquiera puede mergear sin avisar ni pedir revisión, se vuelve peligroso, porque:

- alguien puede subir algo mal hecho
- puede romper código que ya funcionaba
- puede meter cambios que nadie revisó
- incluso, en teoría, podría meter código malicioso

Entonces los PRs obligan al equipo a ver y debatir los cambios antes de unirlos.  
Eso mejora mucho el trabajo grupal y da más control sobre el repositorio.

### Flujo con Pull Requests

La idea general del flujo fue esta:

```bash
git checkout develop
git fetch
git pull origin develop
git checkout rama
# agregas -b si todavía no existe y la vas a crear

# si develop tuvo cambios y quieres actualizar tu rama
git merge develop

# trabajas en tu rama
git push origin rama
# si es la primera vez, puedes usar:
git push -u origin rama
```
Después de eso, ya no haces el merge directo desde terminal a develop, sino que vas a GitHub y creas el Pull Request.

### Antes de hacer la PR

El auxi también mostró que antes de lanzar la PR hay que asegurarse de que tu rama esté actualizada.

Por eso el flujo también puede incluir esto:
```bash
git checkout develop
git fetch
git pull origin develop
git checkout rama
git merge develop
```
Si ahí aparecen conflictos, toca resolverlos en tu rama:
```bash
git add .
git commit
git push origin rama
```
Y recién después sigues con la Pull Request en GitHub.

### Cómo entendí una PR

Primero trabajas en tu rama, subes tus cambios y luego en GitHub haces una solicitud para decir:

" esto es lo que quiero unir al proyecto, revísenlo primero "

O sea, ya no se trata solo de subir código, sino de pedir revisión y aprobación.

### Protección del repositorio

Luego vimos que solo usar PRs no basta si el repositorio sigue abierto para que cualquiera haga merge directo.

Por eso también mostró que se pueden poner reglas de protección en ramas como:

main
develop

La idea de proteger ramas es limitar la colaboración directa y obligar a que todo pase por revisión.

### Aprobaciones

Algo importante que mostró fue que una PR puede requerir aprobación antes de fusionarse.

En un grupo de 4, idealmente podrían pedirse hasta 3 aprobaciones antes de aceptar el merge.

También dijo que si alguien pide cambios, no se debería aprobar hasta que esos cambios realmente se hagan.
Y otro detalle importante:
si el autor vuelve a subir cambios nuevos al mismo PR, las aprobaciones anteriores pueden invalidarse y se tiene que revisar otra vez.

### Lo que se vio en el ejemplo

En la práctica se hizo algo como una sección de autores y se fueron proponiendo commits para el cambio.

Ahí se vio todo el flujo:

crear rama
hacer cambios
commitear
subir la rama
abrir PR
revisar cambios
comentar
pedir correcciones
volver a commitear
volver a aprobar
hacer merge

También se hicieron comentarios sobre nombres visibles de autores y pequeños ajustes antes de aprobar.

### Qué cosas se revisan en una PR

La idea no es solo ver si compila o no, sino revisar también cosas como:

si el cambio sí corresponde a la tarea
si el nombre del commit está bien
si el código está claro
si falta corregir algo
si lo que se quiere mergear realmente conviene
Cómo crear un PR

Nos dijo que una vez que hagamos:
```bash
git push origin rama
```
tenemos que ir a GitHub y desde ahí seguir el proceso para abrir la Pull Request.

Básicamente GitHub detecta que subiste una rama nueva y te da la opción de compararla contra develop o main para crear la solicitud.

### Si no soy colaborador invitado

También comentó que sí es posible colaborar aunque no seas colaborador invitado del repositorio, y que eso se vio en clase con un ejemplo.
La idea general es que GitHub igual tiene formas de colaborar de manera controlada, sin necesidad de darle acceso total a cualquiera.

### Aclaraciones importantes de la clase

Antes de entrar de lleno a PRs, también se aclararon algunas cosas del curso:

el examen seguía programado para el sábado
el trabajo individual debía estar listo antes del cierre indicado
el trabajo grupal también tenía hora límite
después de la hora límite ya no contarían commits nuevos
el README individual debía estar completo y bien presentado
Sobre el README individual

El auxi volvió a recordar que el README individual debe tener lo mínimo necesario, por ejemplo:

nombre
una pequeña presentación
contacto
tecnologías que usamos o dominamos

Y si usamos imágenes, mejor ponerlas en una carpeta como images.

### Sobre los commits

También recalcó otra vez que no solo importa subir cosas, sino que se note frecuencia de trabajo.
La idea sigue siendo:

commits pequeños
commits frecuentes
mensajes claros
buenas prácticas

O sea, no hacer todo al final de golpe.

## CLASE 8

### Qué hacer si aprobaron otro PR antes que el mío

En esta clase el auxi recalcó bastante qué hacer cuando **se aprobó un PR distinto al mío** y ese PR tocó algo que yo también había tocado.

La idea es que en esos casos no me lance a mezclar todo sin pensar, porque ahí pueden aparecer conflictos o cambios raros en mis archivos.

Para eso vimos mucho el uso de **git stash**.

### Git stash

Yo lo entendí como una forma de guardar temporalmente mis cambios sin hacer commit, para poder moverme, actualizarme y luego recuperar lo que estaba haciendo.

Los comandos que vimos fueron estos:

```bash
git stash
git stash -m "algo"
git stash list
git stash pop
¿Qué hace cada uno?
git stash
```
Guarda temporalmente mis cambios actuales.
```bash
git stash -m "algo"
```
Hace lo mismo, pero con un nombre o mensaje para identificar mejor ese stash.
```bash
git stash list
```
Me muestra la lista de stashes guardados.
```bash
git stash pop
```
Recupera el stash y lo aplica otra vez sobre mis archivos.

### Cómo entendí el caso práctico

Si otra persona ya logró mergear su PR y tocó algo que yo también modifiqué, entonces una forma ordenada de trabajar sería:

guardar mis cambios con git stash
traer los cambios nuevos del repositorio
revisar cómo quedó todo
volver a aplicar mis cambios con git stash pop
resolver conflictos si aparecen

O sea, stash sirve bastante para no perder lo que estaba haciendo mientras actualizo mi rama o mi repositorio local.

### Buena práctica después de mergear

Otra cosa que recalcó fue que, por buena práctica, después de que una rama ya cumplió su trabajo y el PR ya fue mergeado, esa rama se debe borrar.

La idea es no dejar ramas viejas acumulándose sin sentido.

Eso mantiene el repositorio más limpio y ordenado.

### Git diff

Casi toda la clase giró también alrededor de git diff.

Yo lo entendí como el comando para comparar cambios y ver diferencias entre archivos, entre el estado actual, lo que está en stage o incluso entre ramas.

### Los comandos que vimos fueron estos:

git diff
git diff .
git diff archivo
git diff --staged .
git diff --staged archivo
git diff rama1 rama2

### ¿Qué hace cada uno?
git diff
Muestra los cambios que hice pero que todavía no están en stage.

git diff .
Muestra diferencias del directorio actual.

git diff archivo
Muestra solo los cambios de un archivo específico.

git diff --staged .
Muestra los cambios que ya están en stage.

git diff --staged archivo
Muestra los cambios staged de un archivo específico.

git diff rama1 rama2
Compara dos ramas y muestra sus diferencias.

Para qué sirve git diff
La idea principal es que git diff ayuda a revisar bien qué cambió antes de hacer commit, antes de mergear o antes de subir algo.

O sea, no es solo meter git add . y git commit a lo loco, sino ver realmente qué estoy cambiando.

También sirve bastante cuando algo salió mal y quiero entender qué fue lo que cambió exactamente.

### Idea final

Lo más importante de esta clase fue esto:

si otro PR tocó lo mismo que yo, debo actualizarme con cuidado
git stash me ayuda a guardar temporalmente mi trabajo
git diff me ayuda a revisar cambios y comparar
después de mergear un PR, por buena práctica se debe borrar la rama

Fue una clase más de flujo de trabajo real y de revisar cambios con más cuidado, no solo de hacer commits por hacer.