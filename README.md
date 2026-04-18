# server-stats
Devops Projetcs Roadmap - Beginner

Segun las instrucciones dadas para este proyecto, se requiere saber :

| Bash básico | Linux básico | Hábitos de desarrollador |
|-------------|--------------|--------------------------|
| shebang | procesos | leer requisitos |
| variables | uso de CPU | dividir en subtareas |
| funciones | uso de RAM | probar por partes |
| comandos | uso de disco | documentar |
| pipes `\|` | archivos del sistema como `/proc/stat` | versionar en Git |
| sustitución `$(...)` | comandos de monitoreo |  |


| Navegación y archivos | Lectura y procesamiento de texto | Procesos y estado del sistema | Git básico |
|-----------------------|----------------------------------|-------------------------------|------------|
| `pwd` | `cat` | `ps` | `git init` |
| `ls` | `grep` | `free` | `git add` |
| `cd` | `awk` | `df` | `git commit` |
| `mkdir` | `sed` | `top` |  |
| `touch` | `head` | `uptime` |  |
| `chmod` | `tail` | `who` |  |

pwd : Muestra el directorio actual. ¿En que ruta estoy? 

ls : Lista archivos y directorios.  tiene muchas opciones ayuda con el comando "ls --help"
    ls -l     # formato largo
    ls -a     # incluye archivos ocultos
    ls -la    # ambas
    ls -lh    # tamaños legibles: K, M, G
    ls -lt    # ordenado por fecha
    ls -R     # recursivo
    
cd : cambia de ruta. 
.. = directorio padre
. = directorio actual
~ = home del usuario
- = directorio anterior 


mkdir : Crea directorios.. -p forzar crear.
touch: : Crea un archivo vacío si no existe, Si existe, actualiza su timestamp.
chmod : Cambia permisos de archivos y directorios.
cat : 
grep : 
awk
sed
head
tail
ps
free
df
top
uptime
who
git init
git add
git commit
