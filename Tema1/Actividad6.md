# Actividad #6: Resolución de Ejercicios con Expresiones Regulares (Regex)

En este documento se desarrollan las soluciones a los casos prácticos planteados sobre **Expresiones Regulares**, tomando como base las guías sugeridas en el enunciado, resolviendo los retos interactivos en **RegexOne** (`http://regexone.com`) y explicando cada patrón resultante.

---

## Fundamentos consultados (Lecturas sugeridas)

Antes de abordar los ejercicios, repasamos los recursos recomendados en la práctica:

- **RexEgg (`http://www.rexegg.com/regex-quickstart.html`):** Referencia rápida sobre metacaracteres, conjuntos predefinidos (`\d`, `\w`, `[0-9]`, `[a-zA-Z]`), repeticiones (`+`, `*`, `?`, `{n}`), grupos capturadores `(...)` y grupos no capturadores `(?:...)`.
- **RegExr (`http://www.regexr.com/`):** Entorno web interactivo para experimentar, comprobar coincidencias y depurar patrones regex en tiempo real.
- **Expresiones Regulares en Unix (`http://iie.fing.edu.uy/~vagonbar/unixbas/expreg.htm`):** Apuntes sobre la sintaxis y aplicación práctica de expresiones regulares en sistemas tipo Unix.

---

## Paso 1: Práctica interactiva en RegexOne

Entramos en **RegexOne** (`http://regexone.com`) y superamos los ejercicios propuestos para afianzar la creación de patrones y la comprobación frente a los ejemplos de prueba de la plataforma.

<img width="1232" height="755" alt="imagen" src="https://github.com/user-attachments/assets/57fc0300-94ee-4b45-b164-19499bd7ff56" />

---

## Paso 2: Rutas bajo `/www/` con nombre de directorio formado por tres dígitos

Patrón regex:
```regex
"^/www/(.+/)?[0-9]{3}"

    ^/www/ exige que el texto empiece exactamente por /www/.

    (.+/)? admite uno o más subniveles intermedios seguidos de barra (/) de forma opcional.

    [0-9]{3} requiere exactamente tres cifras numéricas seguidas en el nombre del directorio.

Paso 3: Archivos con extensión .gif, .jpeg, .jpg o .png

Patrón regex:
Fragmento de código

".+\.(gif|jpe?g|png)$"

    .+ obliga a que exista al menos un carácter como nombre base del archivo.

    \. representa un punto literal escapado antes de la extensión.

    (gif|jpe?g|png)$ comprueba que el final de la cadena coincida con alguna de esas extensiones (jpe?g acepta tanto jpg como jpeg).

Paso 4: Regla de redirección de .gif hacia .jpg en otro host

Directiva de servidor:
Apache

RedirectMatch "(.+)\.gif$" "[http://other.example.com/$1.jpg](http://other.example.com/$1.jpg)"

    (.+) guarda en $1 el camino y nombre del archivo previos a .gif.

    \.gif$ detecta las solicitudes terminadas en .gif.

    Redirige hacia http://other.example.com/ insertando $1 y sustituyendo la extensión por .jpg.

Paso 5: Identificadores o nombres de archivo con valores enteros y decimales

Patrón regex:
Fragmento de código

(\d+\.)?\d+

    (\d+\.)? contempla un segmento entero seguido de un punto decimal opcional.

    \d+ requiere una o más cifras (ya sea como número entero o como fracción decimal).

Paso 6: Teléfonos con formato estadounidense (123-123-1234)

Patrón regex:
Fragmento de código

\b\d{3}-?\d{3}-?\d{4}\b

    \b establece los límites de palabra para evitar coincidencias dentro de cadenas mayores.

    \d{3}, \d{3} y \d{4} definen los grupos de 3, 3 y 4 dígitos con guiones opcionales (-?).

Paso 7: Cadenas alfabéticas (palabras)

Patrón regex:
Fragmento de código

[a-zA-Z]+

    Detecta secuencias continuas de una o más letras, tanto mayúsculas como minúsculas.

Paso 8: Valores hexadecimales de color de 24 o 32 bits

Patrón regex:
Fragmento de código

(#|0x)?(?:[0-9A-F]{2}){3,4}

    (#|0x)? permite anteponer opcionalmente # o 0x.

    (?:[0-9A-F]{2}){3,4} agrupa bytes hexadecimales de dos dígitos (0-9 y A-F) repetidos entre 3 y 4 veces (equivalente a 24 o 32 bits).

Paso 9: Palabras exactas de cuatro caracteres

Patrón regex:
Fragmento de código

\b\w{4}\b

    \b marca el principio y el final de la palabra.

    \w{4} exige exactamente cuatro caracteres de palabra.

Paso 10: Valores enteros (sin signo y con signo)
10.1. Entero sin signo
Fragmento de código

\b\d+\b

    \b delimita los extremos de la palabra para que no quede incrustado en secuencias alfanuméricas más largas.

    \d+ requiere una o más cifras del 0 al 9, excluyendo signos y decimales.

10.2. Entero con signo
Fragmento de código

[-+]?\d+

    [-+]? admite un signo - o + opcional al comienzo.

    \d+ exige al menos un dígito entero a continuación.

Paso 11: Números reales y notación exponencial
11.1. Números reales
Fragmento de código

[-+]?([0-9]*\.[0-9]+|[0-9]+)

    [-+]? permite un signo + o - opcional al inicio.

    [0-9]*\.[0-9]+ reconoce números decimales (con parte entera o empezando directamente por el punto, como 3.14 o .5), requiriendo al menos una cifra tras el punto.

    |[0-9]+ ofrece la alternativa para validar también números enteros sin punto decimal.

11.2. Números reales con exponente
Fragmento de código

[-+]?[0-9]*\.?[0-9]+([eE][-+]?[0-9]+)?

    [-+]?[0-9]*\.?[0-9]+ extrae la base numérica (entera y/o decimal con signo opcional).

    ([eE][-+]?[0-9]+)? incorpora un bloque opcional de exponente formado por e o E, un signo opcional ([-+]?) y uno o más dígitos ([0-9]+).

Paso 12: Direcciones de correo electrónico y rangos del 0 al 255
12.1. Correo electrónico
Fragmento de código

\b[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}\b

    \b acota el comienzo y el cierre de la dirección de email.

    [a-zA-Z0-9._%+-]+ comprueba la parte local (uno o más caracteres alfanuméricos o símbolos admitidos).

    @ exige la presencia del carácter arroba.

    [a-zA-Z0-9.-]+ valida el dominio y los subdominios que correspondan.

    \.[a-zA-Z]{2,} exige un punto seguido de una terminación de dominio de al menos dos letras (por ejemplo, .es, .com o .org).

12.2. Rango numérico de 0 a 255
Fragmento de código

^([01][0-9][0-9]|2[0-4][0-9]|25[0-5])$

    [01][0-9][0-9] abarca el rango desde 000 hasta 199.

    2[0-4][0-9] abarca desde 200 hasta 249.

    25[0-5] abarca desde 250 hasta 255.
