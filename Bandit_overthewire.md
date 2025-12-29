# **Bandit Wargame - Bitácora de Aprendizaje**

Este repositorio contiene mis notas personales mientras avanzo en el wargame [Bandit](https://overthewire.org/wargames/bandit/).

**Nota sobre Spoilers:**
Siguiendo las normas de la comunidad de OverTheWire, aquí no publicaré las contraseñas ni las soluciones. El objetivo es documentar qué he aprendido y cómo funcionan los comandos, no dar la solución hecha.

---

## Nivel 0: Empezando con SSH
El primer paso es conectarse al servidor. Nada del otro mundo, pero hay que fijarse en que no usan el puerto estándar (22).
* **Aprendizaje:** Tuve que forzar el puerto específico usando el flag `-p` en el comando SSH.

---

## Nivel 0 → 1: Comandos básicos
Una vez dentro, tocaba orientarse y leer el primer archivo.
* **Herramientas:**
    * `ls`: Para ver qué hay en la carpeta.
    * `cat`: Para leer el contenido del archivo `readme`.

---

## Nivel 1 → 2: El archivo "guion"
Aquí la cosa se puso interesante. El archivo se llamaba simplemente `-`. Al intentar leerlo con `cat -`, la terminal se quedaba bloqueada esperando que yo escribiera algo. Resulta que el guion suele significar "entrada estándar" para muchos programas.
* **El truco:** Tuve que especificar la ruta relativa (`./-`) para que el sistema entendiera que me refería al archivo físico y no a la entrada de texto.

---

## Nivel 2 → 3: Espacios en el nombre
Me encontré con un archivo que tenía espacios en el nombre. Si lo escribes tal cual en la terminal, Linux piensa que son varios archivos distintos y da error.
* **Solución:** 
    Encerrar el nombre completo entre comillas.

---

## Nivel 3 → 4: Archivos ocultos
Al entrar en el directorio `inhere`, parecía que estaba vacío al hacer un `ls` normal.
* **Aprendizaje:** En Linux, si un archivo empieza por un punto (`.`), está oculto. Tuve que buscar en la ayuda de `ls` y encontrar el flag `-a` (all) para que me mostrara absolutamente todo lo que había ahí.

---

## Nivel 4 → 5: Identificar tipos de archivo
Este directorio era un caos. Había un montón de archivos (`-file00`, `-file01`...) y si intentabas leerlos, salían caracteres raros. Solo uno era texto legible, pero no sabía cuál.
* **Estrategia:** En lugar de ir probando uno por uno, usé el comando `file`. Esta herramienta es muy útil porque analiza la cabecera del archivo y te dice si es texto (ASCII), datos o ejecutables. Así fui directo al que necesitaba.

---

## Nivel 5 → 6: Buscando una aguja en un pajar
El archivo estaba perdido entre un montón de subdirectorios y tenía propiedades muy específicas (tamaño, permisos, etc.). Buscar a mano era imposible.
* **La clave:** El comando `find`. Aprendí a filtrar la búsqueda usando las pistas que me daban:
    * `-size`: Para buscar por el tamaño exacto en bytes (usando el sufijo `c`).
    * `-type f`: Para buscar solo archivos.
    Al combinar todo, el comando me dio la ruta exacta del archivo.

---

## Nivel 6 → 7: El "infierno" del Permission Denied

El archivo que busco está en algún lugar del servidor, pero no sé dónde. Tengo las pistas: usuario `bandit7`, grupo `bandit6` y tamaño `33c`.

* **El problema:** Al lanzar el comando `find /` desde la raíz, el sistema intenta entrar en todas las carpetas, incluidas las del sistema donde no tengo permisos.
* **Resultado:** La terminal se inunda de cientos de líneas diciendo `Permission denied`, sepultando el resultado que me interesa.
* **La solución técnica:** Aprendí a "silenciar" los errores entendiendo cómo Linux maneja los datos. El comando clave fue agregar `2>/dev/null` al final.

### Desglosando el comando mágico: `2>/dev/null`
Para entender por qué funciona, hay que dividirlo en tres partes:

1.  **`2` (El Canal):** Linux usa números para identificar flujos de datos.
    * **1** es la salida normal (lo que quiero ver).
    * **2** es la salida de **errores** (lo que quiero quitar).
2.  **`>` (La Redirección):** Este símbolo significa "coge lo que sale de la izquierda y envíalo al sitio de la derecha".
3.  **`/dev/null` (El Destino):** Es un archivo especial en Linux que actúa como un **agujero negro**. Todo lo que envías ahí, desaparece y se borra inmediatamente.

---

## Nivel 7 → 8: Grep al rescate
El objetivo es simple: la contraseña está en el archivo `data.txt`, justo al lado de la palabra "millionth".

* **El escenario:** El archivo `data.txt` es enorme (miles de líneas). Buscar a ojo haciendo un simple `cat` sería imposible.
* **La herramienta:** De la lista de comandos sugeridos, **`grep`** es la clave. Su función es filtrar texto buscando patrones específicos.

* **Mi solución:**
    Decidí combinar comandos usando la tubería (`|`) que ya conozco:
    1.  `cat data.txt`: Para volcar todo el contenido del archivo.
    2.  `|`: Para pasar ese contenido al siguiente comando.
    3.  `grep "millionth"`: Para que actúe como un colador y solo deje pasar la línea que contiene esa palabra exacta.

* **Resultado:** De las miles de líneas, la terminal solo imprimió una, revelando la contraseña limpiamente.

---
## Nivel 8 → 9: Filtrando líneas únicas
El objetivo es encontrar la única línea de texto que aparece **una sola vez** en el archivo `data.txt`, ya que el resto se repiten.

* **El desafío:** El comando `uniq` solo detecta duplicados si las líneas idénticas están adyacentes (una debajo de otra). Si el archivo está desordenado, no funciona correctamente.

* **La solución:**
    Es necesario encadenar dos comandos en un orden específico:
    1.  **`sort`:** Primero ordeno el archivo para agrupar las líneas iguales.
    2.  **`uniq`:** Luego paso el resultado a `uniq` usando el flag `-u`.
         Con `-u`, elimina cualquier línea que se repita y muestra solo las que son únicas.

___
## Nivel 9 → 10: Extrayendo texto de un binario
El objetivo es encontrar la contraseña en `data.txt`, un archivo que contiene datos binarios mezclados con texto legible. La pista dice que la contraseña está precedida por varios caracteres `=`.

* **El problema:** `data.txt` es un archivo binario.
    * Si uso `cat` o `grep` normal, falla porque interpreta los datos como basura.
    * Si fuerzo a `grep` a leerlo (con `grep -a`), el resultado es ilegible porque los binarios no tienen saltos de línea ordenados, mostrando una mezcla de símbolos extraños y texto.

* **La solución elegante (`strings`):**
    El comando **`strings`** está diseñado para esto. Escanea el archivo binario y extrae *solo* las cadenas de caracteres legibles por humanos, ignorando el resto y ordenándolas línea por línea.

* **Procedimiento:**
    1.  `strings data.txt`: Extraigo todo el texto legible.
    2.  `grep`: Filtro el resultado limpio para encontrar la línea con los signos de igual.

___

## Nivel 10 → 11: Decodificando Base64
El objetivo es recuperar la contraseña del archivo `data.txt`. Al hacer un `cat`, el contenido parece una cadena aleatoria de letras y números (sin sentido aparente), pero el enunciado dice que es "base64 encoded data".

* **El concepto:**
    Aprendí que **Base64** no es una forma de encriptación (no hay clave secreta), sino un método de **codificación**. Sirve para representar datos binarios usando solo caracteres ASCII imprimibles (letras, números, `+`, `/` y `=`).

* **La herramienta:**
    Linux tiene un comando nativo llamado `base64` que sirve tanto para codificar como para decodificar.
    * Por defecto, el comando codifica.
    * Para recuperar el texto original, es necesario usar el flag **`-d`** (decode).

---
## Nivel 11 → 12: Rotación de caracteres (ROT13)
El objetivo es recuperar la contraseña del archivo `data.txt`. Al leerlo, el texto es legible (son letras normales), pero no tienen sentido. La pista indica que las letras han sido rotadas 13 posiciones.

* **El concepto (ROT13):**
    Se trata de un cifrado de sustitución simple (una variante del cifrado César). Como el alfabeto inglés tiene 26 letras, rotar 13 posiciones es exactamente la mitad. La curiosidad de este cifrado es que es recíproco: si aplicas ROT13 al texto cifrado, obtienes el original de nuevo.

* **La herramienta (`tr`):**
    Aunque hay herramientas online, en la terminal usamos el comando **`tr`** (translate). Esta herramienta es perfecta para sustituir caracteres individuales de un set por otros.

* **La lógica del comando:**
    El desafío real fue construir los rangos para el comando `tr`. No basta con decirle "rota 13", hay que definir explícitamente el "Alfabeto de Entrada" y el "Alfabeto de Salida".

    1.  **Entrada:** `a-z` (de la 'a' a la 'z').
    2.  **Salida:** Como la letra 'a' se convierte en 'n' (la número 13), el alfabeto de salida debe empezar en 'n', llegar hasta el final ('z') y volver a empezar ('a') hasta llegar a la anterior ('m').

---

## Nivel 12 → 13: La Matrioska de la compresión
El objetivo es recuperar la contraseña de `data.txt`. Este archivo es un volcado hexadecimal (hexdump) de un archivo que ha sido comprimido repetidamente muchas veces.

* **Paso 1: Revertir el Hexdump**
    Primero hay que limpiar el archivo. Usé `xxd` con el flag `-r` (revert) para convertir el texto hexadecimal en un binario real.

* **Paso 2: El bucle de descompresión**
    El archivo resultante estaba comprimido dentro de otro archivo comprimido, y así sucesivamente (como una muñeca rusa). Tuve que repetir el siguiente proceso unas 8 o 9 veces:

    1.  **Identificar:** Usar `file nombre_archivo` para ver qué tipo de compresión era (gzip, bzip2 o tar).
    2.  **Renombrar:** Añadir la extensión correcta (`.gz`, `.bz2`, `.tar`) porque las herramientas de Linux son exigentes y si no tienen la extensión, a veces no funcionan.
    3.  **Descomprimir:** Usar la herramienta adecuada:
        * `gzip -d archivo.gz`
        * `bzip2 -d archivo.bz2`
        * `tar -xf archivo.tar`

* **Lección aprendida:**
    Aunque lo hice manualmente paso a paso, este nivel está diseñado para demostrar la necesidad de la **automatización**. En un escenario real con 100 capas de compresión, hacerlo a mano sería imposible y sería necesario escribir un script en Bash.
