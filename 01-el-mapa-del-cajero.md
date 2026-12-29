---
titulo: "El mapa: qué es un cajero y quién lo opera"
curso: "Cajeros automáticos"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El mapa: qué es un cajero y quién lo opera

*Lunes, 07:00, en un centro comercial: la persiana sube y un cajero nuevo empieza a atender. Antes de abrir sus piezas, este capítulo presenta a todos los que tienen que trabajar para que entregue un billete.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html.

Lunes 5 de julio de 2027, 07:00. En la planta baja del **Centro Comercial Los Apamates**, junto a la feria de comida, sube la persiana y se enciende la pantalla del cajero **`BEJ00147`** de **Banco Ejemplo**. Reemplaza a un aparato de 2014 que solo entregaba billetes y estaba en el mismo sitio. A tres cuadras, Clotilde Mejías abre la Panadería Trigo Dorado.

**Eleonora Urbina**, gerenta del canal de cajeros, no mira la pantalla: mira una lista. «Si a las 07:05 alguien mete su tarjeta, ¿quién contesta? Si se atasca, ¿quién se entera? Si se acaban los billetes, ¿quién los trae?». Su trabajo es esa lista. El cajero es la punta visible; detrás hay sistemas, empresas y personas.

## La analogía del cajero humano que nunca duerme y consulta todo por teléfono

> **Imagínalo así.** Imagina a un **cajero de ventanilla** que nunca duerme, nunca se va a almorzar y tiene una regla estricta: **no decide nada**. Cuando le muestras tu tarjeta, levanta el teléfono, llama a la central, repite lo que le pides y espera. Si la central dice «sí, entrega 200», cuenta los billetes, te los da y anota todo en un cuaderno. Si la central dice «no», te lo dice. Y si el teléfono está cortado, cierra la ventanilla.

Ese empleado es un **cajero automático** (**ATM**, *Automated Teller Machine*, máquina cajera automática). La comparación explica tres cosas que se repiten en todo el curso:

- **Depende de una conversación.** El cajero no sabe cuánto dinero tienes: lo pregunta.
- **Tiene una caja de efectivo.** Alguien tiene que llenarla, contarla y protegerla.
- **Deja constancia.** Lo que anota en su cuaderno es la prueba cuando alguien dice «no me salió el dinero».

La comparación también se rompe en un punto: el empleado de ventanilla mira a la cara a quien atiende. El cajero solo tiene la tarjeta, la clave secreta y, a veces, una cámara. De ahí salen buena parte de los ataques de los capítulos [10](https://aaramirez.github.io/cajeros-automaticos/10-ataques-fisicos.html) y [11](https://aaramirez.github.io/cajeros-automaticos/11-ataques-logicos.html).

No es un invento reciente. El primer dispensador de billetes que se suele citar lo estrenó el banco Barclays en Enfield, al norte de Londres, el 27 de junio de 1967. Entonces se usaban vales de papel y no tarjetas de plástico con chip; la idea de «ventanilla sin persona» es la misma.

## El cajero en el banco, en una sección (el panorama está en Cómo funciona un banco, cap. 14)

El panorama completo, desde las piezas hasta las redes entre bancos, está en [Cómo funciona un banco, cap. 14](https://aaramirez.github.io/banca/14-cajeros-automaticos.html). Aquí va lo justo para situar el curso.

Para Banco Ejemplo el cajero es uno de sus **canales** (las vías por donde el cliente hace cosas: oficina, app, teléfono, cajero). Tiene **220 cajeros propios** y por ellos pasan **1,6 millones de operaciones al mes**. Hacen un promedio de unas 240 al día por cajero, aunque unos hacen muchas más y otros casi ninguna.

El banco calcula que cada operación en cajero le cuesta **0,60**, mucho menos que en una oficina (4,00) y más que en la app (0,05), según las cifras del curso de banca. Si se multiplica, el parque mueve unos 960 000 dólares de costo al mes. Ese número es el que Eleonora defiende cada vez que alguien propone quitar cajeros «porque ya todos pagan con el teléfono»: mientras haya efectivo en la calle, hace falta dónde sacarlo y dónde depositarlo.

## Tipos: dispensador, multifunción, reciclador, en sucursal, en pared o remoto

La palabra «cajero» junta aparatos muy distintos. Se clasifican por **dos preguntas** independientes: qué pueden hacer con billetes y dónde están.

Por lo que hacen con billetes:

| Tipo | Qué hace con billetes | Qué le falta |
|---|---|---|
| **Dispensador** (*cash dispenser*) | solo entrega | no recibe dinero |
| **Multifunción** (*multifunction ATM*) | entrega y recibe depósitos, pagos y otras gestiones | lo depositado no vuelve a salir: se guarda aparte hasta que pasa la transportadora |
| **Reciclador** (*cash recycler*) | recibe, valida y **vuelve a entregar** los billetes recibidos | es más caro y más complejo de mantener |

Por dónde están:

| Ubicación | Dónde | Lo que cambia |
|---|---|---|
| **En sucursal** (*branch ATM*) | dentro o en la puerta de una oficina | hay personal cerca y la caja del banco al lado |
| **En pared** (*through-the-wall*) | empotrado en la fachada; se usa desde la calle | resiste lluvia, golpes y manos ajenas, de noche |
| **De vestíbulo** (*lobby ATM*) | de pie, dentro de un local ajeno | el horario del local es el suyo |
| **Remoto** (*off-premise*) | fuera de una oficina: centro comercial, gasolinera, pueblo | sin nadie del banco a la vista; todo se sabe a distancia |

Las dos preguntas se cruzan: un reciclador puede ser de pared o de vestíbulo, y un dispensador remoto es muy común. Antes de ver los ejemplos, decide tú en el laboratorio.

> **Laboratorio interactivo: ¿Qué cajero va aquí?**
>
> Elige un lugar, apuesta qué tipo de cajero conviene y pulsa «Comprobar». Mueve cada cuántos días pasa la transportadora y mira cuánto efectivo habría que cargar y cuánto cuesta tenerlo quieto. Los números de cada lugar son inventados.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html#01-lab-2

*Diagrama: **Dos preguntas, muchas combinaciones.** Arriba, lo que el cajero hace con los billetes, de menos a más. Abajo, dónde se instala. Un mismo lugar puede admitir más de una combinación; se elige según quién lo usa y cuánto cuesta atenderlo.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html#01-diagrama-1))

Los fabricantes que venden cajeros en el mundo incluyen a NCR Atleos, Diebold Nixdorf, Hyosung, GRG e Hitachi, solo como ejemplos públicos. El del curso lo fabrica **Metalcaja**, una empresa inventada.

## Quién es el dueño: el banco, la red compartida o el operador independiente

El dueño del cajero decide dónde ponerlo, lo mantiene, pone el efectivo y puede cobrar por usarlo. Hay tres modelos, y en un mismo país pueden convivir.

*Diagrama: **Tres dueños posibles.** En cada columna, quién compra el aparato, quién pone el efectivo y de dónde sale el ingreso. En la práctica hay mezclas: un banco puede contratar a un tercero para operar sus cajeros sin dejar de ser el dueño.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html#01-diagrama-2))

- **El banco.** Es el caso del curso: el `BEJ00147` y los otros 219 son de Banco Ejemplo.
- **La red compartida** (*shared ATM network*). Varios bancos usan una misma red de cajeros o se ponen de acuerdo para atenderse entre sí. En el país del curso, **Red Enlace** conecta los cajeros y las tarjetas de débito de los bancos: cuando usas un cajero de otro banco, tu banco le paga algo al dueño y el dueño puede cobrarte un recargo. En Banco Ejemplo, el recargo a tarjetas de otros bancos del país es de **2,50**.
- **El operador independiente** (**IAD**, *Independent ATM Deployer*, instalador independiente de cajeros). Una empresa que no es un banco instala y opera cajeros, muchas veces bajo su propia marca (*white-label ATM*, cajero «de marca blanca»), y vive de los recargos y de lo que los emisores le pagan.

En este curso el dueño siempre es el banco; en el capítulo [7](https://aaramirez.github.io/cajeros-automaticos/07-la-red-de-cajeros.html) lo que cambia es que quien usa el `147` es cliente de otro banco.

## Lo que rodea al cajero: el *host* de cajeros, la red, el monitoreo, la transportadora y el técnico

Eleonora dibuja el mapa en la pizarra. En el centro, el cajero. Alrededor, lo que sin ellos no funciona:

*Diagrama: **Quién rodea al `BEJ00147`.** Arriba, los sistemas que contestan sus preguntas. A los lados, los que lo vigilan y lo atienden. Abajo, las personas que llegan al lugar. Las líneas continuas son conexiones de datos; las punteadas, visitas en persona.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html#01-diagrama-3))

- **El *host* de cajeros** (*ATM host*): el sistema central que «maneja» el parque. Le carga al cajero sus pantallas y parámetros, recibe lo que el cliente pide y le dice qué hacer. En Banco Ejemplo es un módulo del producto del *switch*, comprado en 2015. El [capítulo 5](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html) lo abre.
- **El *switch* transaccional** (*payment switch*): recibe la solicitud del *host* y la manda a donde corresponda. Cómo enruta está en [Switch transaccional y pagos inmediatos, cap. 2](https://aaramirez.github.io/switch-transaccional/02-enrutamiento.html).
- **El emisor y su procesador**: quien decide si se entrega el dinero. En las tarjetas de Banco Ejemplo, **Procesadora Ejemplo** revisa el **PIN** (*Personal Identification Number*, número de identificación personal: la clave secreta de la tarjeta) y los límites, pasa por el control de fraude y llega al **core** (el sistema central donde están las cuentas).
- **Las comunicaciones**: el `147` usa fibra del centro comercial con una **VPN** (*Virtual Private Network*, red privada virtual, un túnel cifrado) hacia el banco y, de respaldo, datos móviles de **Móvil Ejemplo**.
- **El monitoreo** (*monitoring*): un centro que trabaja a toda hora y mira el estado de cada cajero. Allí está **Yolimar Bracho** en el turno de noche (capítulo [8](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html)).
- **La transportadora de valores** (**CIT**, *cash-in-transit*): **Custodia Blindada** trae casetes llenos los **lunes y jueves a las 08:00** y cuenta lo que se lleva.
- **El técnico**: **Metalcaja** mantiene sus cajeros; promete un técnico en sitio en **4 horas** entre las 07:00 y las 22:00. En este curso es **Gerónimo Chacín**.

Una consulta de saldo es el viaje más corto y muestra la cadena entera: no salen billetes, pero pasan todos.

*Diagrama: **Una consulta de saldo, salto a salto.** El tiempo baja. El cajero pregunta, el *host* traduce y el *switch* encamina; la respuesta vuelve por el mismo camino. Ninguno de los intermedios guarda el saldo: solo el *core* lo sabe.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html#01-diagrama-4))

Para que un retiro funcione tienen que estar en pie, además, varias cosas físicas. Juega a quitarlas de a una.

> **Laboratorio interactivo: Mapa del cajero**
>
> Toca cada actor para ver qué le aporta al cajero. Luego pulsa «Quitar» y mira qué deja de funcionar. Prueba a quitar el enlace principal solo y después los dos.
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html#01-lab-1

## Qué operaciones ofrece: retiro, consulta, depósito, pago, cambio de PIN y retiro sin tarjeta

El menú de un cajero es corto, pero cada renglón pide piezas distintas. Los billetes son lo caro; todo lo demás es información.

| Operación | Qué necesita el cajero | Qué necesita el banco |
|---|---|---|
| **Retiro** (*cash withdrawal*) | lector, teclado del PIN, dispensador con billetes | saldo, límites y control de fraude |
| **Consulta** (*balance inquiry*) | pantalla e impresora (opcional) | saber el saldo |
| **Depósito** (*cash deposit*) | módulo que recibe y valida billetes | acreditar la cuenta |
| **Pago** (*bill payment*) | pantalla para elegir el servicio | un acuerdo con quien cobra |
| **Cambio de PIN** (*PIN change*) | teclado cifrado | que el emisor cambie la clave de forma segura |
| **Retiro sin tarjeta** (*cardless withdrawal*) | pantalla, teclado o lector de **QR** (*Quick Response*, código de cuadros que lee una cámara) | un código de un solo uso enviado por la app |

El [capítulo 2](https://aaramirez.github.io/cajeros-automaticos/02-el-hardware.html) explica cómo el PIN se cifra en el propio teclado. El depósito es tema del [capítulo 3](https://aaramirez.github.io/cajeros-automaticos/03-depositos-y-reciclaje.html) y el retiro sin tarjeta, del [capítulo 6](https://aaramirez.github.io/cajeros-automaticos/06-el-retiro-paso-a-paso.html).

En el `147` las operaciones propias de Banco Ejemplo aparecen completas. Un cliente de otro banco ve sobre todo retiro y consulta, con el aviso del recargo antes de aceptar.

## El cajero del curso y su primera semana en el centro comercial

| Dato del cajero | Valor |
|---|---|
| Identificador de terminal | `BEJ00147` |
| Lugar | Centro Comercial Los Apamates, planta baja, junto a la feria de comida |
| Modelo | **MX-500** de Metalcaja: reciclador multifunción de vestíbulo |
| Horario | 07:00 a 23:00, el del vestíbulo; fuera de él, persiana abajo |
| Billetes | de 10, 20 y 50, en casetes separados |
| Retiro | múltiplos de 10, máximo **300** por operación |
| Límite diario de la débito estándar | **500** |

Lo que viene en los próximos capítulos ocurre casi todo en dos semanas de julio de 2027: la instalación, las pruebas, la apertura y lo que puede salir mal.

*Diagrama: **La primera semana (y un poco más) del `147`.** Cada punto abre uno de los capítulos del curso. Los primeros tres ocurren antes de atender al primer cliente.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html#01-diagrama-5))

Para las 07:00 del lunes, el aparato ya fue instalado el jueves 1, probado el viernes 2 y configurado desde el centro el domingo 4. Los casetes están cargados y Yolimar lo ve en verde en su pantalla. Si no, Eleonora recibe la llamada antes que nadie.

### Práctica (en la terminal): Prepara tu carpeta y quítale piezas a un cajero

Vas a crear la carpeta `cajeros-automaticos` con un entorno virtual de Python, que usan las prácticas de todo el curso, y un programa que responde qué deja de funcionar cuando falta un actor. Necesitas [Python 3](https://www.python.org/downloads/); el programa usa solo la biblioteca estándar.

```
# Windows (PowerShell)
mkdir $HOME\cajeros-automaticos
cd $HOME\cajeros-automaticos
python -m venv .venv
.venv\Scripts\Activate.ps1

# macOS y Linux
mkdir -p ~/cajeros-automaticos
cd ~/cajeros-automaticos
python3 -m venv .venv
source .venv/bin/activate
```

Si PowerShell no deja activar el entorno, ejecuta `Set-ExecutionPolicy -Scope Process RemoteSigned` (vale solo para esa ventana) y repite la activación.

Guarda en la carpeta este programa como `cap01_mapa.py`.

```
# Un cajero decide poco: pregunta. Quita actores y mira qué deja de funcionar.
import sys

ACTORES = ["host", "fibra", "datos_moviles", "red_enlace", "monitoreo",
           "transportadora", "tecnico"]

def estado(faltan):
    hay = lambda a: a not in faltan
    enlace = hay("fibra") or hay("datos_moviles")
    base = hay("host") and enlace
    return [
        ("retiro con tarjeta de Banco Ejemplo", base),
        ("retiro con tarjeta de otro banco", base and hay("red_enlace")),
        ("depósito", base),
        ("alguien se entera de una falla", hay("monitoreo") and enlace),
        ("vuelven a llegar billetes", hay("transportadora")),
        ("se puede abrir la bóveda (dos personas)",
         hay("tecnico") and hay("transportadora")),
    ]

faltan = set(sys.argv[1:])
desconocidos = faltan - set(ACTORES)
if desconocidos:
    sys.exit(f"No conozco {desconocidos}. Actores: {', '.join(ACTORES)}")
print("Faltan:", ", ".join(sorted(faltan)) or "nadie")
for operacion, ok in estado(faltan):
    print(f"  {'sí' if ok else 'NO':<3} {operacion}")
```

Con el entorno activado, ejecútalo así:

```
python cap01_mapa.py
python cap01_mapa.py fibra
python cap01_mapa.py fibra datos_moviles
python cap01_mapa.py red_enlace
python cap01_mapa.py transportadora
```

1. Compara las salidas de `fibra` y de `fibra datos_moviles`.
2. Predice qué fila cambiará antes de probar `transportadora`.

**Qué observar:** con un solo enlace caído todo sigue en pie gracias al respaldo; sin `red_enlace` solo fallan las tarjetas de otros bancos; y sin transportadora no se puede abrir la bóveda, porque hacen falta dos personas. El programa es una simplificación: en la vida real, sin billetes nuevos, el cajero seguiría entregando un tiempo hasta vaciarse.

### Práctica (en el navegador): ¿Cuántos cajeros hay por cada 100 000 adultos?

El Banco Mundial publica ese indicador gratis y sin registro. Abre en el navegador la consulta [para el mundo, América Latina y el Caribe y España](https://api.worldbank.org/v2/country/WLD;LCN;ESP/indicator/FB.ATM.TOTL.P5?format=json&mrv=1). Responde en formato **JSON** (*JavaScript Object Notation*, texto con pares de nombre y valor).

1. Busca en la respuesta los campos `country`, `date` y `value` de cada bloque.
2. Cambia `LCN` por el código de tres letras de tu país y vuelve a cargar.
3. Cambia `mrv=1` (el último valor) por `date=2010:2024` y mira la evolución.

**Qué observar:** al escribir este capítulo (diciembre de 2026) la respuesta mostraba, para 2024, unos 42 cajeros por cada 100 000 adultos en el mundo, 47 en América Latina y el Caribe y 84 en España. Tus cifras pueden cambiar con las revisiones. Si tu país no aparece o su valor es `null`, no hay dato publicado.

> **En la práctica.** Cuando alguien reporta «el cajero no funciona», pregunta en qué eslabón: ¿la pantalla está apagada (energía o aparato)?, ¿muestra «fuera de servicio» (enlace o *host*)?, ¿deja consultar pero no retirar (billetes o dispensador)?, ¿rechaza solo a clientes de otro banco (la red)? Con el identificador del cajero, la hora exacta y el mensaje de la pantalla, el equipo correcto se encuentra en minutos.

**Lo que te llevas:** El cajero es la punta de un sistema: decide poco, consulta todo y depende de una cadena de personas y sistemas para tener efectivo y estar en línea.

### Pruébate

- **¿Quién decide si el cajero entrega el dinero?**
  Respuesta: El emisor de la tarjeta (con su procesador, control de fraude y *core*); el cajero solo pide y obedece.
- **¿En qué se diferencia un reciclador de un multifunción que recibe depósitos?**
  Respuesta: El reciclador vuelve a entregar los billetes que recibió; el multifunción los guarda aparte hasta que pasa la transportadora.
- **¿Qué es un operador independiente de cajeros?**
  Respuesta: Una empresa que no es un banco, instala y opera cajeros y vive de recargos y de lo que le pagan los emisores.
- **¿Qué ocurre si cae el enlace principal del `147`?**
  Respuesta: Cambia al respaldo por datos móviles; sin ninguno de los dos no puede preguntar y deja de atender.
- **¿Por qué hacen falta dos personas para abrir la bóveda?**
  Respuesta: Es el control dual: nadie solo tiene acceso al efectivo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una VPN IPsec y qué cifra exactamente?
   Pista: busca «IPsec túnel».
2. ¿Qué es un APN privado y en qué se diferencia de usar Internet por el celular?
   Pista: busca «private APN».
3. ¿Qué países regulan los cajeros de marca blanca y qué les exigen?
   Pista: busca «white-label ATM».
4. ¿Cuándo llegaron las tarjetas con banda magnética y cuándo el chip a los cajeros?
   Pista: busca «historia de la banda magnética» y «EMV».

### Para saber más

- [Cómo funciona un banco, cap. 14: redes de cajeros automáticos](https://aaramirez.github.io/banca/14-cajeros-automaticos.html) · lectura
- [Cajero automático (Wikipedia)](https://es.wikipedia.org/wiki/Cajero_autom%C3%A1tico) · introducción
- [Barclays: el cajero cumple 50 años (inglés)](https://home.barclays/news/2017/06/from-the-archives-the-atm-is-50) · historia
- [White-label ATM (Wikipedia, inglés)](https://en.wikipedia.org/wiki/White-label_ATM) · introducción
- [Banco Mundial: cajeros por cada 100 000 adultos, en JSON](https://api.worldbank.org/v2/country/WLD/indicator/FB.ATM.TOTL.P5?format=json&mrv=5) · datos
