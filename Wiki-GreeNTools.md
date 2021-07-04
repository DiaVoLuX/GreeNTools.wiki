# Bienvenido a GreeNTools Wiki

## ¿Qué es GreeNTools?
**GreeNTools** es un pequeño Script diseñado para facilitar la gestión de Chia, Flax, Chain... Sin necesidad de GUI o comandos CLI. **¡Optimiza los recursos de tu granja!**

***

<br>

## Instalación (Solo Windows)
No requiere instalación de ningún tipo, se ejecuta directamente. ¡Es portable!

**Nota:** `Solo compatible con Windows`

<br>

## Sobre el Archivo Config.ini
El archivo `Config.ini` se utiliza para especificar los parámetros por defecto a utilizar en GreenTools, así como la configuración sobre las versiones instaladas de Chia, Flax...

Dentro del archivo encontraras las siguientes opciones:

#### [COIN]
` Default = [Crypto_Defecto] ` Valores admitidos: _Chia, Flax, ChainGreen..._

#### [VERSION]
` Chia = [Version_Chia_Instalada] `

` Flax = [Version_Flax_Instalada] `

` ChainGreen = [Version_ChainGreen_Instalada] `

` ChiaRose= [Version_ChiaRose_Instalada] `

` Goji = [Version_Goji_Instalada] `

` Seno = [Version_Seno_Instalada] `


#### [PATH]
` Spare = [Ubicacion_Carpeta_Spare] ` Ejemplo: _C:/Spare-win32-x64_

<br>

## Menú Selección Crypto
Todos los menús de opciones son muy intuitivos y fáciles de utilizar.

![Menú Coin - GreeNTools](https://i.ibb.co/3h0RkhW/menu-coin.jpg)

 **OPCIONES:**
 `1. CHIA`
 `2. FLAX`
 `3. CHAINGREEN`
 `4. SPARE`
 `5. CHIAROSE`
 `6. GOJI`
 `7. SENO`
 `X. Salir`

**Nota**: Si no se especifica la opción, se utilizara la opción por defecto especificada en el archivo `Config.ini`

<br>

## Menú Principal

![Menú Principal - GreeNTools](https://i.ibb.co/W0TGK6W/menu-principal.jpg)

 **OPCIONES:**

 `1. Start [Coin_Selecionada]` _Inicia la granja, Wallet, Nodo y todo lo necesario para cultivar y farmear._

 `2. Stop [Coin_Selecionada]` _Finaliza todos los procesos de agricultura._

 `3. Sumario` _Muestra estadísticas, sincronización del Nodo, estado de la Wallet..._

 `4. Wallet` _Menú de Opciones Wallet._

 `5. Status Nodo` _Muestra las conexiones del NODO._

 `6. Logs` _Menú de Logs._

 `7. Otras opciones` _Menú de Opciones Avanzadas._

 `8. Cambiar de Crypto` _Permite cambiar a otra Crypto._

 `9. Salir` _Cierra el Script._

<br>

## Menú Wallet

![Menú Wallet - GreeNTools](https://i.ibb.co/zft6vP9/menu-wallet.jpg)

**OPCIONES:**

`4.1. Start Wallet` _Inicia el Nodo y la Wallet._

`4.2. Stop Wallet` _Finaliza el servicio de la Wallet._

`4.3. Status Wallet` _Muestra el saldo de la cartera._

`4.4. Últimas Transacciones` _Muestra las ultimas transacciones realizadas._

`4.5. Volver Atrás` _Vuelve al Menú Principal._

<br>

## Menú Logs

![Menú Logs - GreeNTools](https://i.ibb.co/w4vX5y7/menu-logs.jpg)

 **OPCIONES:**

 `6.1. Log Completo` _Muestra el log en tiempo real._

 `6.2. Log Elegibles` _Muestra los Plots elegibles para un desafío._

 `6.3. Log Warnings` _Muestra los Warning del Log._

 `6.4. Log Errores` _Muestra los Errores._

 `6.5. Log Harvester` _Muestra los desafíos enviados a otras maquinas en la red de cosechadoras._

 `6.6. Log Farmer` _Muestra datos globales de la granja._

 `6.7. Log Prueba Participación` _Muestra aquellas pruebas/desafíos que has participado._

 `6.8. Log Bloques Ganadores` _Muestra los bloques ganadores. ¡MUCHA SUERTE!._

 `6.9. Volver Atrás` _Vuelve al Menú Principal._

<br>

## Menú Opciones Avanzadas

![Menú Opciones Avanzadas - GreeNTools](https://i.ibb.co/m69nLhk/menu-opciones-avanzadas.jpg)

 **OPCIONES:**

 `7.1. Activar UPNP` _Activa el Upnp._

 `7.2. Desactivar UPNP` _Desactiva el Upnp._

 `7.3. Start Harvester` _Inicia el **Modo Harvester** para la red de cosechadoras._

 `7.4. Stop Harvester` _Finalizada el Modo Harvester._

 `7.5. Ver Challengers` _Listado de últimos desafíos de bloque._

 `7.6. Check Plots` _Menú de Opciones Check Plots._

 `7.7. Instalar CA` _Instala el certificado para el Modo Harvester. El certificado debe ir en la carpeta **"c:/CA"**._

 `7.8. Volver Atrás` _Vuelve al Menú Principal._

<br>

## Menú Check Plots

![Menú Plots Check - GreeNTools](https://i.ibb.co/NWCb26Y/menu-plots.jpg)

 `7.6.1. Rápida` _Prueba de todos los Plots con **5 desafíos**._

 `7.6.2. Normal` _Prueba de todos los Plots con **30 desafíos**._

 `7.6.3. Brutal` _Prueba de todos los Plots con **100 desafíos**._

 `7.6.4. Volver Atrás` _Vuelve al Menú Principal._

<br>

***

<br>

### Próximas Mejoras

- Compatibilidad con más Coins.
- Integración Ploteador.
- Integración Cargador de Nodos.

<br>
<br>

Espero que este Script os sirva de ayuda. Continuo trabajando en el Script, todo comentario es bienvenido.

_Saludos **DiaVoLux** ;-)_

<br>

<br>