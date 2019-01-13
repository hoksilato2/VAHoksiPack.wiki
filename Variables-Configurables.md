Aunque en el archivo VAP podéis configurarlo todo a vuestro gusto, es recomendable no tocar mucho si conocéis bien todos los comandos, dado que muchos están vinculados entre si y pueden dejar de funcionar cosas.

De todas formas, he creado una categoría llamada "Variables" dónde he habilitado algunos parámetros fáciles de configurar para que se adapten al gusto de cada uno.

ESTA CONFIGURACIÓN SÓLO SE PODRÁ HACER SI TIENES COMPRADA LA LICENCIA DE VOICEATTACK.

# Variables disponibles

## VAR-Commander-Name
Aquí podréis configurar el nombre del Comandante al que queréis que Shirka se dirija. Automáticamente recogerá el nombre que tenga vuestro perfil en el juego pero, si queréis personalizarlo tenéis que HABILITAR el siguiente comando y editar el texto en azul (NO EL ROJO):

```json
NOMBRE DE COMANDANTE
En el siguiente comando puedes configurar manualmente cómo quieres que te llame el sistema:
DISABLED - Set Text [cmdrname] to "HABILITA este script y pon aquí tu nombre" (Trim)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```


## VAR-Volumen Pred
Esta variable sirve para que todos los comandos relacionados con el volumen se pongan de acuerdo con el volumen predeterminado que se usará en cada cambio de playlist y al parar o empezar a escuchar música. Como antes, SOLO editar el el número marcado en azul:

```json
Configura el volumen por defecto de la música
Cambia SOLO el número.
Set Text [VOL_PRED] to '30' (Trim)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

## VAR-Proveedor_Musica
En este comando podréis escoger que proveedor de música preferís. Están disponibles YouTube y Spotify. Por defecto viene habilitado YouTube. Sólo tenéis que habilitar el deseado y DESHABILITAR el no deseado. Para hacerlo, clicar con el botón derecho encima de la acción que queráis y seleccionad la opción "Enable/Disable Action" (Según deseáis)

```diff
Activa el Proveedor de Música que prefieras
- DISABLED - Set Text [MUSIC_PROVIDER] to 'SPOTIFY' (Trim)
+ Set Text [MUSIC_PROVIDER] to 'YOUTUBE' (Trim)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```


## BindED
Este comando en principio no hace falta modificar nada a menos que tengáis un archivo de _binds_ configurado expresamente para los comandos de voz. En caso de querer configurarlo deberéis poner la ruta del archivo bind dentro de la casilla **'Plugin to Context'** del comando siguiente:

```
Execute external plugin, 'bindED Plugin v1.0' and wait for return
```

## confirmaciones aleatorias
Aquí podéis configurar lo que queréis que Shirka diga como respuesta predeterminada a la mayoría de las peticiones que le hagáis. Recordad usar el formato de VoiceAttack para diferenciar frases aleatorias.

Predeterminadamente la configuración es esta:

```
Set Text [Script] to '[A la orden;A sus órdenes;Claro;Si;Inmediatamente;Afirmativo;Comordéne;Comodesée;Por supuesto;De acuerdo;Entendido][; {TXT:cmdrname}]'
Execute external plugin, 'EDDI 3.3.2'
```

Entre '[ ]' están todas las frases separados por ';' que Shirka escogerá decir de manera aleatoria. Si queréis añadir otra, tenéis que separarla con un ';'. Si queréis que solo diga una cosa siempre podéis escribir la frase que queráis sin ningún tipo de formato.

**Ejemplos:**
```
[Inmediatamente;Claro] [;comandante]
```

**Resultado posibles:**
1. Inmediatamente
2. Claro
3. Inmediatamente comandante
4. Claro comandante

Fíjate en la ';' sola delante de 'Comandante'. Esa lo que hace es que una de las opciones sea que no diga nada después de lo anterior. Podría estar después de comandante en lugar de antes y haría el mismo efecto.

