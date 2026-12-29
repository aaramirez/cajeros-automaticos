---
titulo: "La aplicación del cajero: estados, pantallas y quién decide"
curso: "Cajeros automáticos"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La aplicación del cajero: estados, pantallas y quién decide

*Domingo, 22:00. El centro comercial ya cerró y el cajero 147 está quieto. Desde el banco le llegan, una tras otra, las pantallas, las tablas y los parámetros que dirán qué puede hacer a partir del lunes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html.

Domingo 4 de julio de 2027, 22:00. Al cajero **BEJ00147**, instalado el jueves en el Centro Comercial Los Apamates, el **host de cajeros** (*ATM host*, el sistema central que maneja el parque) de Banco Ejemplo le empieza a mandar su «cabeza»: las **tablas de estados**, las **pantallas** y los **parámetros**. A las 22:03 termina. Nadie fue al centro comercial: todo viajó por la red.

Esa misma semana **Zulay Briceño**, jefa de seguridad de la información, y **Eleonora Urbina**, gerenta del canal de cajeros, se sientan con otra lista: **72 cajeros** del parque siguen con un sistema operativo que ya no tiene soporte: su soporte extendido terminó. El cajero nuevo y los viejos plantean la misma pregunta de este capítulo: **¿quién decide lo que hace la máquina y quién la mantiene al día?**

El recorrido por el *hardware* está en el [capítulo 2](https://aaramirez.github.io/cajeros-automaticos/02-el-hardware.html) y el idioma con que la aplicación habla con los aparatos, en el [capítulo 4](https://aaramirez.github.io/cajeros-automaticos/04-xfs.html). Aquí subimos un piso: a la aplicación.

## Dos filosofías: el cajero que obedece al centro y el cajero que decide en local

> **Imagínalo así.** Piensa en dos empleados de ventanilla. El primero trabaja con un teléfono pegado a la oreja: la central le dicta qué preguntar, qué contestar y cuánto entregar. Si mañana cambia una norma, basta con cambiar lo que dicta la central. El segundo tiene el manual de la empresa en la cabeza: atiende, calcula y decide varias cosas solo, y consulta a la central solo lo que no puede saber. Es más ágil y puede ofrecer más, pero para cambiar su manual hay que reentrenarlo a él.

Los cajeros se diseñan de esas dos maneras:

- **Cajero manejado desde el centro** (*host-driven*, o «terminal tonto»): la aplicación no sabe qué es un retiro. Muestra la pantalla que le dicen, recoge lo que el cliente teclea, lo manda al centro y **obedece** la respuesta. La lógica de la conversación vive en el host.
- **Cajero inteligente** (*intelligent client* o *smart client*, cliente con lógica propia): la aplicación local arma la conversación (menús, validaciones, montos sugeridos, ofertas) y pide al banco servicios concretos, por ejemplo «autoriza este retiro de 200».

*Diagrama: **Las dos filosofías.** A la izquierda, el cajero que obedece: casi todo lo que decide está en el host. A la derecha, el que trae su propia lógica y solo pide servicios. En los dos casos, **el dinero sale solo si el banco del cliente lo autoriza**.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html#05-diagrama-1))

| Pregunta | Manejado desde el centro | Cliente inteligente |
|---|---|---|
| ¿Dónde está la lógica de los menús? | En el host, como tablas y pantallas | En la aplicación instalada en el cajero |
| ¿Cómo se cambia un menú? | Se vuelve a cargar la tabla o la pantalla | Se distribuye una versión nueva de *software* |
| ¿Qué pasa si no hay conexión? | No puede operar | Puede mostrar pantallas, pero sin el banco no entrega dinero |
| ¿Qué tan fácil es una función nueva y rica? | Limitado por lo que permite el protocolo | Más libre: video, pagos, trámites |
| ¿Cuánto hay que proteger en el cajero? | Menos: el cajero sabe poco | Más: el cajero sabe más |

El cajero 147 es del primer tipo: su aplicación **multimarca** habla el protocolo **NDC** (*NCR Direct Connect*, conexión directa de NCR) con el host. Muchísimos cajeros del mundo funcionan así, y por eso este capítulo le dedica más espacio. El otro modelo gana terreno donde se quiere que el cajero haga trámites y pantallas más ricas, y los dos conviven en un mismo parque.

## NDC y DDC: estados, pantallas y tablas que el *host* carga en el cajero

**NDC** y **DDC** (*Diebold Direct Connect*, su equivalente de Diebold) son los dos protocolos clásicos de cajeros manejados desde el centro. Nacieron con fabricantes concretos, pero otros los hablan por compatibilidad. Comparten la idea; los formatos de mensaje son distintos.

El host maneja el cajero con varias **tablas**:

- **Tabla de estados** (*state table*): cada renglón es un paso de la conversación. Tiene un número, un **tipo** (una letra) y unos pocos campos que dicen qué pantalla mostrar y a qué estado saltar según lo que haga el cliente.
- **Pantallas** (*screens*): cada pantalla tiene un número y un contenido (texto, posición, idioma, imagen).
- **FIT** (*Financial Institution Table*, tabla de instituciones): por el comienzo del número de la tarjeta, dice cómo tratarla, por ejemplo cómo se pide y se cifra su **PIN** (*Personal Identification Number*, número de identificación personal, la clave).
- **Parámetros de configuración**: tiempos de espera, opciones de los aparatos y el **identificador de configuración** (*configuration ID*), una marca para saber qué versión tiene cargada cada cajero.

El domingo a las 22:00 ocurre una secuencia como esta. El cajero confirma cada paso antes de recibir el siguiente.

*Diagrama: **La descarga del domingo.** El host deja el cajero fuera de servicio, carga las pantallas, los estados, la FIT y los parámetros, y lo vuelve a poner en servicio. Después de cada orden, el cajero contesta que la recibió. Los nombres de los mensajes están simplificados.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html#05-diagrama-2))

Los tipos de estado tienen letras. Los que usa un retiro, como los presenta [Cómo funciona un banco, cap. 14](https://aaramirez.github.io/banca/14-cajeros-automaticos.html), son:

| Letra | Nombre | Qué hace |
|---|---|---|
| **A** | lectura de tarjeta (*card read*) | lee la tarjeta y guarda los datos |
| **B** | ingreso de PIN (*PIN entry*) | el PIN entra por el teclado cifrado |
| **E** | selección (**FDK**, *Function Display Keys*, teclas de función junto a la pantalla) | retiro, consulta, sí o no |
| **F** | ingreso de monto (*amount entry*) | el cliente escribe cuánto |
| **I** | solicitud de transacción (*transaction request*) | manda el mensaje al host y espera |
| **J** | cierre (*close*) | devuelve la tarjeta, imprime y termina |

Hay más tipos: por ejemplo, un estado **D** prepara de antemano el código de la operación (útil en un botón de «retiro rápido») y un estado **K** decide el camino según la tarjeta usando la FIT.

Así se ve un retiro en el 147 (numeración simplificada del curso):

*Diagrama: **Los estados de un retiro en el 147.** Cada caja es un estado, con su número y su letra. Las flechas dicen a dónde se salta según lo que haga el cliente. La máquina no «sabe» de retiros: solo sigue las flechas que le cargaron.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html#05-diagrama-3))

Cada renglón de la tabla tiene, en esencia, este aspecto:

*Diagrama: **Anatomía de un renglón.** Un número, una letra de tipo y una serie de campos numéricos cuyo significado depende del tipo: una pantalla, un estado al que ir o una opción. El ejemplo es el estado del menú del 147, simplificado.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html#05-diagrama-4))

Lo interesante es lo que **no** hay en el cajero: ninguna regla que diga «si el monto supera 300, rechaza». Los montos, el límite diario y el saldo los conocen el banco y su host. Si Banco Ejemplo quiere poner un botón nuevo de «retiro rápido de 40», no hace falta tocar el cajero: se cambia la tabla en el host y se descarga. **Heriberto Sojo**, que lleva el *switch* (el programa que recibe las operaciones y decide a dónde va cada una), resume: en el producto que compraron en 2015, el host de cajeros es un módulo del mismo *switch*.

Juega con la tabla. Primero recórrela como está y después cambia a dónde lleva cada botón.

> **Laboratorio interactivo: La tabla de estados del 147**
>
> Un cajero NDC simulado (simplificado). Recorre un retiro tal como está la tabla. Luego cambia un destino o una pantalla, pulsa «Descargar al cajero» y repite. Reto: haz que el botón «Retiro rápido 40» no pregunte por el recibo. ¿Qué cambiarías?
>
> Columna «Cambios»: elige a dónde salta cada tecla o qué pantalla se muestra. Nada llega al cajero hasta que pulses «Descargar al cajero».
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html#05-lab-1

Además de las órdenes de descarga, el host recibe del cajero dos clases de mensajes: los **mensajes de estado solicitados** (*solicited status*, la respuesta a una orden del host: «listo», «falló») y los **no solicitados** (*unsolicited status*, el aviso que el cajero manda por su cuenta: «casete casi vacío», «puerta abierta»). El [capítulo 8](https://aaramirez.github.io/cajeros-automaticos/08-monitoreo.html) vive de estos segundos.

### Práctica (en la terminal): Lee una máquina de estados de una tabla

Vas a escribir un cajero en miniatura que no sabe nada de retiros: solo sigue la tabla. En la carpeta `cajeros-automaticos` del [cap. 1](https://aaramirez.github.io/cajeros-automaticos/01-el-mapa-del-cajero.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\cajeros-automaticos
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/cajeros-automaticos
source .venv/bin/activate
```

Guarda este programa como `ca05_estados.py`:

```
# Un cajero que solo obedece una tabla de estados (simplificado).
TABLA = {
    "000": ("A", "Inserte su tarjeta", {"tarjeta": "001"}),
    "001": ("B", "Ingrese su PIN", {"pin": "002"}),
    "002": ("E", "Elija operación: [r]etiro [c]onsulta", {"r": "003", "c": "004"}),
    "003": ("F", "Monto:", {"monto": "004"}),
    "004": ("I", "Procesando...", {"ok": "005", "no": "005"}),
    "005": ("J", "Retire su tarjeta", {}),
}

def recorrer(entradas, tabla=TABLA):
    estado = "000"
    cola = list(entradas)
    for _ in range(12):                      # corta si la tabla hace un bucle
        tipo, pantalla, saltos = tabla[estado]
        print(f"  estado {estado} {tipo}  {pantalla}")
        if not saltos:
            return
        clave = next(iter(saltos)) if len(saltos) == 1 else (cola.pop(0) if cola else None)
        if tipo == "I":
            clave = "ok"
        if clave not in saltos:
            print(f"  (no hay salida para {clave!r}: el cajero vuelve al inicio)")
            return
        estado = saltos[clave]
    print("  ¡la tabla tiene un bucle!")

print("Retiro con la tabla original")
recorrer(["r"])
nueva = dict(TABLA)
nueva["002"] = ("E", "Elija: [r]etiro [c]onsulta [q] rápido 40", {"r": "003", "c": "004", "q": "004"})
print("\nCon un botón de retiro rápido")
recorrer(["q"], nueva)
```

Ejecútalo:

```
python ca05_estados.py
```

1. Cambia el destino de `r` en el estado `002` para que vaya directo a `004` y mira qué pantalla desaparece.
2. Haz que el estado `001`, al recibir el PIN, vuelva a `000` (cambia su salto a `{"pin": "000"}`) y mira qué pasa.

**Qué observar:** el programa nunca menciona la palabra «retiro» en su lógica: todo está en la tabla. Cambiar la tabla cambia lo que vive el cliente sin cambiar el programa, y una tabla mal armada puede dejar un bucle.

## La aplicación multimarca y la del fabricante

Un banco con varias marcas de cajeros quiere **una sola aplicación**. Banco Ejemplo tiene 220: **88 de Metalcaja** (incluido el 147) y **132 de Cofre Digital**. Si cada marca tuviera su programa, cada cambio se haría dos veces y la clienta vería pantallas distintas según la máquina.

La **aplicación multimarca** (*multivendor application*) es la que corre en cajeros de varios fabricantes porque no habla con los aparatos directamente: habla con **XFS** (*eXtensions for Financial Services*, extensiones para servicios financieros, la capa estándar del [capítulo 4](https://aaramirez.github.io/cajeros-automaticos/04-xfs.html)), y cada fabricante pone sus proveedores de servicio debajo. La **aplicación del fabricante** (o nativa) es la que el fabricante entrega con sus máquinas y suele aprovechar al máximo sus funciones.

|  | Aplicación del fabricante | Aplicación multimarca |
|---|---|---|
| Cajeros que cubre | los de esa marca | los de varias marcas |
| Funciones especiales del aparato | disponibles de inmediato | dependen de lo que exponga XFS |
| Pantallas para el cliente | las suyas | iguales en todo el parque |
| Dependencia | de un solo fabricante | del proveedor del *software* multimarca |

En la práctica hay una tercera pieza: el **software de protocolo**. La aplicación del 147 habla **NDC** hacia el host y **XFS 3.x** hacia los aparatos. El MX-500 también trae **XFS4IoT**, la generación que ofrece los aparatos como servicios por **WebSocket** (un canal permanente sobre la web), pero el banco todavía no la usa.

> **En la práctica.** Antes de comprar un cajero nuevo, pregunta si la aplicación multimarca **ya está certificada** con ese modelo y qué funciones quedan sin exponer. «Compatible con XFS» no significa que todo funcione: hay que probar cada dispositivo, como hicieron el equipo de cajeros y Gerónimo Chacín el viernes 2.

## Personalización: idiomas, pantallas, publicidad y accesibilidad para personas ciegas

Como las pantallas viajan desde el centro, personalizar es sobre todo **cargar tablas distintas**. Se puede:

- **Cambiar el idioma:** una familia de pantallas por idioma, y el estado correspondiente salta a la familia elegida (por ejemplo, desde una tecla en la bienvenida o desde la preferencia guardada de la clienta).
- **Publicidad:** pantallas de reposo, avisos en el comprobante o una oferta mientras el host contesta. La regla sana: **nunca antes de que el cliente sepa que su operación terminó** y sin estorbar el retiro de la tarjeta o el efectivo.
- **Montos sugeridos:** los botones de retiro rápido según la hora, el lugar o la cuenta.
- **Límites que se anuncian:** si el cajero cobra un recargo a tarjetas de otros bancos (en Banco Ejemplo, **2,50**), debe avisarlo y dejar cancelar antes de cobrar.

La **accesibilidad** merece su propia atención. El 147 tiene una **toma de audífonos** para personas ciegas o con baja visión: al conectar un audífono, la aplicación entra en un modo que **lee en voz alta** las pantallas, guía las teclas y protege la privacidad al no sonar en el altavoz del pasillo. Las teclas numéricas traen una marca táctil en el 5 para ubicarse, y la pantalla puede ofrecer alto contraste y letra grande. En Estados Unidos, por ejemplo, la norma de accesibilidad de 2010 exige salida de voz en los cajeros.

La trampa habitual: el modo de voz se prueba el primer día y nunca más. Cada cambio de pantallas debe probar **también** la versión hablada, porque una pantalla nueva sin guion de voz deja a una persona sola frente a una máquina muda.

## El sistema operativo y su ciclo de vida: actualizaciones, parches y el fin de soporte

Debajo de la aplicación hay una computadora con sistema operativo, muchas veces **Windows**. Esa computadora necesita **parches** (*patches*, correcciones de seguridad) igual que la de la oficina, con una diferencia: vive en un pasillo, rodeada de efectivo.

Todo sistema tiene un **ciclo de vida** (*lifecycle*): una fecha hasta la que el fabricante publica correcciones. Después de esa fecha, las vulnerabilidades nuevas quedan abiertas. Estas son las fechas publicadas por Microsoft Learn para las dos versiones del parque:

| Versión | Fin del soporte estándar | Fin del soporte extendido | En el parque (julio de 2027) |
|---|---|---|---|
| Windows 10 IoT Enterprise **LTSC 2021** | 12-1-2027 | **13-1-2032** | 148 cajeros |
| Windows 10 Enterprise **LTSB 2016** | 12-10-2021 | **13-10-2026** | 72 cajeros |

**LTSC** (*Long-Term Servicing Channel*, canal de servicio a largo plazo) y **LTSB** (*Long-Term Servicing Branch*, el nombre anterior) son versiones pensadas para equipos que no deben cambiar cada año: cajeros, equipos médicos, cajas registradoras. La edición **IoT** (*Internet of Things*, internet de las cosas) es la de aparatos dedicados y en este caso tiene soporte más largo que la edición Enterprise del mismo año. (El Windows 10 común dejó de tener soporte el 14-10-2025.)

*Diagrama: **Dos relojes distintos.** La barra de LTSB 2016 terminó el 13-10-2026 y después solo quedan las actualizaciones de seguridad extendidas de pago. La de LTSC 2021 IoT llega hasta 2032. La línea vertical marca julio de 2027.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html#05-diagrama-5))

Microsoft vende además **ESU** (*Extended Security Updates*, actualizaciones de seguridad extendidas): hasta tres años más de correcciones de seguridad para LTSB 2016, pagadas, sin mejoras ni soporte técnico. Banco Ejemplo, en este curso, **no las contrató**. Por eso el 4 de julio los 72 cajeros llevan casi nueve meses sin soporte: seguir recibiendo parches exige pagar ESU, y sin ese contrato no les llegan. El plan es **migrarlos antes del 31-12-2027**.

Eleonora pregunta lo que importa: «¿Se cae algo si no lo hago?». Zulay responde: «No se cae. Ese es el problema: sigue funcionando y nadie lo nota, hasta que alguien aprovecha una falla que en esos cajeros nadie corrigió». Mientras tanto, a esos cajeros se les suman capas: **lista blanca de programas** (solo corre lo autorizado), puertos **USB** (*Universal Serial Bus*, bus serie universal, donde se conectan memorias y otros aparatos) bloqueados, disco cifrado, red segmentada y puertas vigiladas. Reducen el riesgo, pero no reemplazan el parche. La defensa contra los ataques lógicos es el tema del [capítulo 11](https://aaramirez.github.io/cajeros-automaticos/11-ataques-logicos.html).

Mueve las fechas y el ritmo, y mira cuántos cajeros quedan expuestos cada mes.

> **Laboratorio interactivo: Fin de soporte**
>
> Los 72 cajeros con LTSB 2016. Mueve el mes en que vence su soporte, el mes en que empiezas a migrar y cuántos cajeros migras al mes; puedes contratar ESU. Antes de mover el ritmo, anota una apuesta: ¿cuántos por mes, como mínimo, para terminar antes del 31-12-2027 si empiezas en agosto?
>
> Se usa en la página: https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html#05-lab-2

### Práctica (en el navegador): Busca las fechas de fin de soporte en la fuente oficial

No confíes en una tabla copiada (ni en la de este capítulo): búscalas.

1. Abre la página de [ciclo de vida de Windows 10 2016 LTSB](https://learn.microsoft.com/en-us/lifecycle/products/windows-10-2016-ltsb) en Microsoft Learn y anota la fecha de soporte extendido y las filas de ESU.
2. Abre la de [Windows 10 IoT Enterprise LTSC 2021](https://learn.microsoft.com/en-us/lifecycle/products/windows-10-iot-enterprise-ltsc-2021) y haz lo mismo.
3. Calcula cuántos meses faltan, desde hoy, para cada una.

**Qué observar:** la tabla puede mostrar 14 (conversión desde la hora del Pacífico); el último día es el 13, como en la lista de versiones. Lo mismo pasa con el fin estándar de LTSB 2016: puede verse como 13-10-2021 y el último día es el 12. Además, el mismo nombre comercial («Windows 10») tiene fechas muy distintas según la edición; y la versión del capítulo puede haber quedado vieja: por eso se revisa la fuente antes de decidir.

## La distribución de *software* a cientos de cajeros sin visitarlos

Cambiar una pantalla es cargar una tabla. Actualizar el programa, los proveedores XFS o el sistema es otra cosa: hay que **distribuir archivos grandes** a 220 equipos, instalarlos y confirmar que arrancan. Visitar 220 cajeros para eso sería caro y lento, así que se usa un **sistema de distribución de software** (*software distribution*), a veces parte de la herramienta de gestión del parque.

Las reglas de un despliegue sano, con las cifras de ejemplo de Banco Ejemplo:

1. **Laboratorio primero:** un cajero de pruebas de cada marca.
2. **Piloto:** dos cajeros reales en lugares con técnico cerca.
3. **Olas** (*waves*): 10, después grupos de 30 a 40, de noche y fuera de horas punta.
4. **Paquete firmado:** el cajero verifica la **firma digital** (un sello que prueba de quién viene y que no cambió) antes de instalar.
5. **Ventana y reinicio:** se instala cuando no atiende a nadie y queda en servicio antes de la mañana.
6. **Vuelta atrás** (*rollback*): si no arranca o no reporta, vuelve a la versión anterior sola.
7. **Inventario:** saber, cajero por cajero, qué versión tiene. Sin inventario no hay despliegue ni respuesta a incidentes.

*Diagrama: **Un despliegue en olas.** Cada ola solo avanza si la anterior reportó bien; si falla, se detiene todo y el cajero afectado vuelve a la versión anterior.* ([ver el diagrama](https://aaramirez.github.io/cajeros-automaticos/05-la-aplicacion-del-cajero.html#05-diagrama-6))

El enlace importa. Un paquete de 1 500 MB sobre fibra a 50 Mbit/s tarda unos 4 minutos; sobre los datos móviles de respaldo de Móvil Ejemplo a 4 Mbit/s (cifra supuesta), 50 minutos. Por eso las olas se planifican con el enlace principal y no se lanzan sobre el respaldo.

> **Un caso real.** Las guías públicas de gestión de parches, como la del **NIST** (*National Institute of Standards and Technology*, instituto de normas de Estados Unidos), insisten en lo mismo: inventario, prioridad por riesgo, despliegue por fases y comprobación. Para un parque de cajeros la lección es práctica: un despliegue sin piloto ni vuelta atrás puede dejar fuera de servicio a todos a la vez, justo lo que el parche quería evitar.

**Lo que te llevas:** En el cajero clásico la inteligencia está en el centro: el *host* dice qué pantalla mostrar y la máquina obedece.

### Pruébate

- **¿Dónde está la lógica en un cajero manejado desde el centro?**
  Respuesta: En el host, que carga las tablas de estados, pantallas y parámetros; el cajero muestra, recoge y obedece.
- **¿Qué letra tiene el estado que envía la solicitud al host?**
  Respuesta: I, la solicitud de transacción.
- **¿Qué permite que una sola aplicación corra en cajeros de dos marcas?**
  Respuesta: Que hable con los aparatos a través de XFS y cada fabricante aporte sus proveedores de servicio.
- **¿Qué significa que un sistema esté sin soporte?**
  Respuesta: Que ya no recibe correcciones de seguridad (salvo ESU de pago): las fallas nuevas quedan abiertas aunque el equipo funcione.
- **¿Por qué se despliega en olas?**
  Respuesta: Para que un error afecte a pocos cajeros y se pueda detener y revertir antes de llegar a todos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **certificado digital** y quién garantiza de quién es la clave con la que se comprueba la firma de un paquete?
   Pista: busca «code signing certificate».
2. ¿Qué es una **imagen** de disco (*golden image*) y por qué se usa para reinstalar muchos equipos iguales?
   Pista: busca «golden image deployment».
3. ¿Qué protege el **cifrado de disco completo** (*full disk encryption*) y qué deja sin proteger en un equipo encendido?
   Pista: busca «full disk encryption threat model».
4. ¿Por qué un puerto USB al alcance de la mano es un riesgo en un equipo sin vigilancia?
   Pista: busca «USB autorun risk kiosk».
5. ¿Qué es una **red segmentada** y cómo impide que un equipo comprometido alcance a los demás?
   Pista: busca «network segmentation VLAN firewall».

### Para saber más

- [Ciclo de vida de Windows 10 2016 LTSB (Microsoft Learn, en inglés)](https://learn.microsoft.com/en-us/lifecycle/products/windows-10-2016-ltsb) · referencia
- [Ciclo de vida de Windows 10 IoT Enterprise LTSC 2021 (Microsoft Learn, en inglés)](https://learn.microsoft.com/en-us/lifecycle/products/windows-10-iot-enterprise-ltsc-2021) · referencia
- [NIST SP 800-40: planificación de la gestión de parches (en inglés)](https://csrc.nist.gov/pubs/sp/800/40/r4/final) · guía
- [Normas de accesibilidad ADA 2010, sección 707: cajeros automáticos (en inglés)](https://www.ada.gov/law-and-regs/design-standards/2010-stds/) · norma
- [XFS4IoT en GitHub (en inglés)](https://github.com/XFS4IoT/) · especificación
