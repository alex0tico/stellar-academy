# Lo indispensable para desarrollar

**Alex Hernández, Stellar Academy**

Hoja de ruta y lista de verificación para armar tu proyecto y revisar que esté listo para entregar. Está escrita para el hackathon [Build Your Bridge](https://demo.stellarpassport.xyz/hackathons/build-your-bridge-hackathon) y también te sirve si estás construyendo tu primer producto sobre Stellar fuera de esa convocatoria.

## Contenido

- [Para qué sirve y cómo usarla](#para-qué-sirve-y-cómo-usarla)
- [Hoja de ruta](#hoja-de-ruta)
- [Si no programas](#si-no-programas)
- [Lista de verificación](#lista-de-verificación)
- [Qué pide el hackathon](#qué-pide-el-hackathon)
- [Errores frecuentes](#errores-frecuentes)
- [Antes de enviar: 10 minutos](#antes-de-enviar-10-minutos)
- [Enlaces útiles](#enlaces-útiles)

## Para qué sirve y cómo usarla

Esta guía hace dos trabajos. Primero te muestra el orden sano para construir: de la idea a un envío que otra persona pueda abrir. Después te deja una lista para marcar, con calma, si tu proyecto está completo.

Léela una vez de arriba abajo. Luego vuelve a la lista cada vez que avances. Las casillas de esta página, en el repositorio de Stellar Academy, no guardan el avance de tu equipo. Copia la lista a un issue o al README de **tu** repositorio y márcala ahí.

Puedes usarla aunque nunca hayas programado. Si una palabra te resulta nueva, sigue leyendo: cada término se explica en el momento en que aparece. Si ya programas, los mismos pasos te sirven para no entregar de más ni dejarte nada afuera.

Todo el ejercicio va en **testnet**, la red de pruebas de Stellar. Ahí los fondos no tienen valor real. La red principal, donde sí hay valor, queda fuera de este trabajo. La regla de oro está al inicio del [repositorio](../README.md): no compartas llaves privadas ni frases semilla.

La fecha límite que usa esta guía, para el hackathon, es el **domingo 20 de diciembre de 2026 a las 23:59, hora de Chile continental (UTC−3)**. De dónde sale esa hora, y qué más pide la convocatoria, está en [Qué pide el hackathon](#qué-pide-el-hackathon). Si la página oficial cambia un horario, manda lo que diga la página ese día.

## Hoja de ruta

Siete pasos. Cada uno deja un resultado que puedes mostrar.

```mermaid
flowchart TD
    A["1. Idea y problema"] --> B["2. Una sola función central: el MVP"]
    B --> C["3. Repositorio público en GitHub, con README"]
    C --> D["4. Construir: interfaz y Stellar en testnet"]
    D --> E["5. Publicar la demo"]
    E --> F["6. Video corto y pitch"]
    F --> G["7. Enviar"]
```

### 1. Idea y problema

Escribe el problema en dos o tres frases, como se lo contarías a un compañero. Quién lo vive, qué le duele y qué hace hoy para resolverlo. Si necesitas un párrafo de jerga para explicarlo, todavía no está claro.

### 2. Una sola función central: el MVP

Un MVP (producto mínimo viable) es la versión más chica con la que alguien puede probar tu idea. Elige **una** función y termina esa. Un pago de prueba, un registro de una cuenta, una firma, un contrato que hace una sola cosa. Cinco funciones a medias no se pueden demostrar. Una función completa, sí.

### 3. Repositorio público en GitHub, con README

El código vive en un repositorio público de GitHub. El README es la puerta de entrada. Quien lo abra, sin escribirte, tiene que entender el problema, la solución, cómo ejecutar el proyecto, qué direcciones o IDs de contrato de testnet usa, quiénes son el equipo y bajo qué licencia está el código.

### 4. Construir: interfaz y Stellar en testnet

La interfaz es la pantalla que usa una persona. Detrás, el proyecto tiene que hablar de verdad con la testnet de Stellar. Según lo que estés haciendo, eso puede ser:

- Conectar una wallet del navegador. La wallet de la Stellar Development Foundation se llama hoy **Varial** y antes se llamaba **Freighter**. La guía oficial sigue en la ruta de Freighter: [Varial (antes Freighter)](https://developers.stellar.org/docs/build/guides/freighter). Se instala desde [varialwallet.com](https://varialwallet.com/).
- Conectar varias wallets con [Stellar Wallets Kit](https://stellarwalletskit.dev/).
- Hablar con la red usando un [SDK de Stellar](https://developers.stellar.org/docs/tools/sdks), las librerías oficiales para distintos lenguajes.
- Desplegar un contrato en Soroban, si tu función de verdad lo necesita. El mapa está en [contratos inteligentes](../03-smart-contracts/README.md) y en la [documentación de Soroban](https://developers.stellar.org/docs/build/smart-contracts/overview).

No hace falta usar las cuatro cosas. Hace falta que el flujo principal deje una huella que otra persona pueda ver en [Stellar Expert, red de pruebas](https://stellar.expert/explorer/testnet): una transacción, una cuenta o un contrato.

Para fondear una cuenta de prueba existe **Friendbot**, un servicio que regala XLM de testnet. La explicación oficial está en [Networks → Friendbot](https://developers.stellar.org/docs/networks#friendbot). La forma más simple, si estás empezando, es el botón de fondeo dentro de la wallet en testnet o [Stellar Lab](https://developers.stellar.org/docs/tools/lab/account#fund-account).

### 5. Publicar la demo

Una demo publicada es un enlace que abre tu proyecto en el navegador, sin clonar el repositorio. Servicios habituales y gratuitos para eso son Vercel, Netlify y GitHub Pages. Elige uno, publica y guarda el enlace. Si el proyecto solo abre en tu computador, quien evalúa no puede probarlo.

### 6. Video corto y pitch

El video muestra el flujo, con la interacción real en testnet. El pitch es el relato que lo acompaña: problema, solución, por qué Stellar, demo, equipo y próximos pasos. En la página del hackathon, la ayuda del campo de video dice que con dos a cuatro minutos basta.

### 7. Enviar

Completa el formulario en la página del hackathon y presiona enviar antes del plazo. Un borrador guardado todavía no es una entrega. Prueba antes cada enlace en una ventana de incógnito: así ves lo mismo que ve alguien que no tiene tu sesión iniciada.

## Si no programas

Puedes llegar al mismo lugar apoyándote en herramientas de inteligencia artificial. A esa forma de trabajar, en Stellar Academy, se le dice a veces *vibecoding*: le pides a una IA que proponga la pantalla y el código, y tú revisas, ejecutas y corriges. La categoría [Desarrollo con IA](../04-desarrollo-con-ia/README.md) ordena ese hábito.

El camino honesto se ve así:

1. Tú redactas el problema y la función única, con tus palabras. La IA no elige el problema por ti.
2. Le pides una aplicación pequeña que haga solo eso, y que use testnet.
3. La ejecutas en tu computador. Si no parte, le pegas el error (el mensaje, no tus llaves) y le pides que lo corrija.
4. Conectas una wallet de prueba o el flujo que haya generado, y haces **una** acción real en testnet.
5. Confirmas esa acción en Stellar Expert.
6. Publicas la demo, grabas el video y escribes el README tú, aunque la IA te haya dejado un borrador.

La IA se equivoca con seguridad y con nombres de librerías. Si te propone pegar una frase semilla en el código, usar la red principal, o inventar un paquete que no aparece en [developers.stellar.org](https://developers.stellar.org/), te detienes y contrastas con la documentación. Tú firmas lo que entregas: tienes que poder explicar, en simple, qué hace el proyecto y dónde quedó la transacción de prueba.

Nunca pegues en el chat de una IA una llave privada, una frase semilla ni el contenido de un archivo `.env`.

## Lista de verificación

Marca cada casilla en el issue o README de tu repositorio.

### Idea y problema

- [ ] Explico el problema en dos o tres frases, sin palabras técnicas.
- [ ] Sé a quién le pasa: una persona concreta, con una situación concreta.
- [ ] El proyecto tiene una sola función central, y esa función se puede probar de principio a fin.
- [ ] Puedo señalar en qué momento esa función usa Stellar.

### Repositorio

- [ ] El repositorio es público.
- [ ] El README explica el problema y la solución.
- [ ] El README explica cómo ejecutar el proyecto, paso a paso.
- [ ] El README incluye los IDs de contrato y las direcciones de testnet, si el proyecto los usa.
- [ ] El README nombra al equipo.
- [ ] Hay un archivo de licencia.
- [ ] Hay un `.gitignore` (la lista de archivos que Git no debe subir).
- [ ] No hay un archivo `.env` en el repositorio, ni llaves dentro del código o del historial.
- [ ] El enlace del repositorio abre en una ventana de incógnito.

### Producto

- [ ] Una persona que no estuvo en el desarrollo completa el flujo principal sin ayuda.
- [ ] Ese flujo habla de verdad con la testnet de Stellar.
- [ ] La transacción, la cuenta o el contrato se ve en [Stellar Expert (testnet)](https://stellar.expert/explorer/testnet).
- [ ] Guardé el enlace de Stellar Expert de esa prueba para el README o para el video.

### Seguridad

- [ ] Todo está en testnet. No uso cuentas ni fondos de la red principal.
- [ ] No compartí ni subí una llave privada ni una frase semilla: ni al repositorio, ni a un chat, ni a una IA.
- [ ] Los secretos están en variables de entorno, en mi computador, fuera de Git.
- [ ] La wallet con la que pruebo no es la wallet donde guardo valor real.

Si quieres el porqué de estas reglas, está en [Seguridad](../06-seguridad/README.md) y en [Wallets y cuentas](../02-wallets-y-cuentas/README.md).

### Demo y presentación

- [ ] Hay un enlace en vivo y abre la demo sin instalar nada.
- [ ] Hay un video corto. En el formulario del hackathon, la ayuda dice que dos a cuatro minutos alcanzan.
- [ ] El video muestra el flujo y una interacción real con testnet.
- [ ] El pitch cubre seis puntos: problema, solución, por qué Stellar, demo, equipo y próximos pasos.

### Entrega

- [ ] Cada integrante tiene su propio perfil de builder en Stellar Passport, con GitHub conectado.
- [ ] El equipo está inscrito en el hackathon.
- [ ] Elegí uno de los dos desafíos (challenges) que muestra la página.
- [ ] Completé los campos que el formulario marca como obligatorios. La lista vigente está en la [sección siguiente](#formulario-de-envío).
- [ ] El repositorio público quedó enlazado en el envío.
- [ ] Presioné enviar, no solo guardar borrador, antes del **domingo 20 de diciembre de 2026 a las 23:59, hora de Chile continental**.
- [ ] Probé en incógnito el enlace del repositorio, el de la demo y el del video.

## Qué pide el hackathon

Esta sección sale de la página oficial, consultada el 17 de diciembre de 2026:

[https://demo.stellarpassport.xyz/hackathons/build-your-bridge-hackathon](https://demo.stellarpassport.xyz/hackathons/build-your-bridge-hackathon)

Los datos de abajo son los que esa página publica: el texto de la convocatoria y el registro que la página carga. Si el texto descriptivo y los horarios discrepan, o si la página cambió después del 17 de diciembre de 2026, **confirma en la página y entrega según lo que veas ese día**.

La convocatoria está en inglés. Las etiquetas de los campos se dejan en inglés, que es como aparecen en el formulario, con una explicación en español al lado.

### Qué es, según la página

Build Your Bridge es un hackathon en línea de Stellar Chile, Stellar Türkiye y Rise In. Reúne a quienes construyen desde LATAM, Türkiye y APAC para hacer productos reales sobre Stellar y Soroban, con el apoyo de Trustless Work, Reflector, Cavos, Fystack y Gaian. Los equipos son de 1 a 5 personas. El texto dice que también son bienvenidas las personas que participan solas.

Al consultarla, el estado era «submissions open» (envíos abiertos) y el registro seguía habilitado.

### Desafíos y pistas

El texto describe tres áreas dentro del track principal:

- **Payments & Remittances:** enviar dinero más rápido, más barato y al alcance de más personas: pagos transfronterizos, herramientas para comercios y apps de remesas para comunidades reales.
- **DeFi & Savings:** herramientas para ahorrar, ganar y proteger dinero en Stellar.
- **Open / Builder Tools:** SDKs, herramientas de desarrollo, infraestructura o cualquier cosa que facilite construir sobre Stellar.

Hay dos desafíos, con este texto publicado:

1. **Build your Bridge.** «Build on Stellar in any of these areas: Payments & Remittances, DeFi & Savings, or Open / Builder Tools. Using two or more ecosystem tools (Reflector, Trustless Work, Passkey Kit / Smart Wallets, ZK on Soroban) earns a bonus.»
2. **Stellar Payments with Fystack & Gaian.** Hay que construir una app de pagos o remesas en Stellar usando las APIs de Fystack o de Gaian. Fystack se describe para wallets MPC y custodia con XLM y USDC. Gaian, para que las personas paguen códigos QR y cuentas bancarias locales con cripto en Stellar. El texto exige integrar **al menos una** de esas APIs.

Herramientas de ecosistema que el texto dice que se pueden usar en cualquier track, y que combinar dos o más da un bono:

- Reflector: oráculo de precios en cadena para Soroban.
- Trustless Work: infraestructura de escrow.
- Cavos: wallets embebidas de autocustodia, sin frase semilla y con transacciones sin gas en Stellar.
- Passkey Kit / Smart Wallets: ingreso sin semilla, con passkeys.
- ZK on Soroban: pruebas de conocimiento cero.

El bono del desafío «Build your Bridge» nombra en su frase a Reflector, Trustless Work, Passkey Kit / Smart Wallets y ZK on Soroban. La lista general de herramientas de ecosistema también incluye Cavos. En el texto revisado, la página deja sin aclarar si Cavos cuenta para ese bono. Hay preguntas de participantes sobre ese punto y sobre otras dudas; varias seguían sin respuesta oficial el 17 de diciembre de 2026. Mientras una pregunta siga sin respuesta, no la tomes como regla. Vuelve a mirar la página si ese detalle cambia tu proyecto.

### Formulario de envío

En la pestaña de participación, el formulario pide elegir un **Challenge** (está marcado como obligatorio en la página: «Choose the challenge your project competes in.») y los campos de este esquema:

| Campo en la página | ¿Obligatorio? | Texto de ayuda publicado | En simple |
| --- | --- | --- | --- |
| Project name | Sí | «Shown as the title of your project everywhere in this hackathon.» | El nombre del proyecto. |
| Repository | Sí | «Public link to the code. Judges read it.» | Enlace público al código. |
| Live demo | No | «A deployed version, if you have one.» | Enlace de la demo publicada, si ya la tienes. |
| Demo video | No | «Two to four minutes is plenty. Most judges watch this first.» | Video de dos a cuatro minutos. |
| What does it do? | Sí | «A short paragraph. Plain words beat jargon.» El placeholder dice: «The problem, and how your project solves it.» | Un párrafo corto: el problema y cómo lo resuelves. |
| How does it use Stellar? | Sí | «Be specific — this is usually a judging criterion.» El placeholder dice: «Which parts of the network or SDK you built on.» | Qué parte de la red o qué SDK usaste, en concreto. |
| Builder Profile | Sí | (la página no publica un texto de ayuda para este campo) | Enlace a tu perfil de builder. |
| GitHub Profile | Sí | (la página no publica un texto de ayuda para este campo) | Enlace a tu perfil de GitHub. |

La lista pública de proyectos de esa misma página solo muestra el nombre y el resumen. Por eso el enlace al código va en el campo **Repository**. Si el día que entregues el formulario muestra menos campos, completa los que aparezcan y deja igual los enlaces importantes dentro del resumen. La página manda sobre esta tabla.

También puedes guardar un borrador («Save draft»). El envío queda hecho cuando confirmas «Submit». La página permite retirar un envío («Withdraw») mientras los envíos sigan abiertos.

### Elegibilidad, como está escrita

El texto marca esto como obligatorio:

- Cada integrante debe tener su propio perfil de builder en Stellar Passport, con GitHub conectado. Si a alguien del equipo le falta ese perfil, el equipo queda descalificado de forma automática.
- El repositorio del proyecto debe ser público y estar enlazado en Stellar Passport.

Cómo unirse, en los tres pasos que publica la página:

1. Crear tu Stellar Passport, conectar GitHub y armar tu perfil de builder. Sin eso, el equipo queda descalificado.
2. Inscribirte en este hackathon en Passport.
3. Formar el equipo, construir y enlazar el repositorio antes del 20 de diciembre.

### Criterios de evaluación

La página dice quién evalúa y qué considera un buen envío. En el texto revisado no hay una rúbrica con puntajes, pesos ni una lista titulada «judging criteria». Lo que sí publica, bajo el título «What makes a strong submission», es esto:

- «A working demo, even a simple one.» Una demo que funcione, aunque sea simple.
- «A clear README that explains what it does, how to run it and which Stellar tools you used.» Un README claro: qué hace, cómo se ejecuta y qué herramientas de Stellar usaste.
- «A real problem solved for real users.» Un problema real, resuelto para personas reales.

Además, la ayuda del campo «How does it use Stellar?» dice: «Be specific — this is usually a judging criterion.» Sé concreto: eso suele ser un criterio de evaluación.

Quién evalúa, según el texto: personas de Stellar Chile, Rise In, la Stellar Development Foundation y Trustless Work. La página no detalla el método más allá de eso.

### Premios, como están publicados

La página muestra los premios de dos maneras. Las dos se transcriben tal cual.

En el texto de la descripción:

- «Prizes: $1,500 USD»
- Track Build Your Bridge («$1,100»): 1.º «$600», 2.º «$300», 3.º «$200»
- Track Stellar Payments with Fystack & Gaian («$400»): 1.º «$250», 2.º «$150»

En el registro que carga la página, el pozo es «1,500 USDC» y cada puesto indica activo USDC, monto y puntos:

| Desafío | Puesto | Monto | Puntos publicados en el puesto |
| --- | --- | --- | --- |
| Build your Bridge | 1st place | 600 USDC | 300 |
| Build your Bridge | 2nd place | 300 USDC | 150 |
| Build your Bridge | 3rd place | 200 USDC | 100 |
| Stellar Payments with Fystack & Gaian | 1st place | 250 USDC | 200 |
| Stellar Payments with Fystack & Gaian | 2nd place | 150 USDC | 100 |

En el bloque de premios de la página también aparece «Passport points: +50 for registering».

La página no explica la diferencia entre la redacción en dólares y los montos en USDC. No la completes por tu cuenta: lee las dos y, si necesitas saber en qué activo se paga, confirma en la página o con la organización.

### Plazos

Marcas con zona, tal como vienen en el registro (`Z` significa UTC). En diciembre de 2026, Chile continental usa UTC−3. Restar tres horas da la hora de Chile continental. Temuco está en ese huso. En Rapa Nui el desfase de verano es otro: convierte desde la marca UTC.

| Hito | Marca publicada | Hora de Chile continental (UTC−3) |
| --- | --- | --- |
| Apertura del registro | `2026-11-30T03:00:00.000Z` | 30 de noviembre de 2026, 00:00 |
| Apertura de envíos | `2026-12-08T13:00:00.000Z` | 8 de diciembre de 2026, 10:00 |
| Cierre de envíos | `2026-12-21T02:59:00.000Z` | **domingo 20 de diciembre de 2026, 23:59** |
| Inicio de la evaluación | `2026-12-21T03:00:00.000Z` | 21 de diciembre de 2026, 00:00 |
| Fin de la evaluación | `2026-12-30T02:59:00.000Z` | 29 de diciembre de 2026, 23:59 |

El registro también trae `start_date: 2026-11-30 10:00:00` y `end_date: 2026-12-30 23:59:00`, **sin** zona horaria escrita en el dato. No se les asigna una zona aquí.

El texto de la descripción resume el calendario así:

- Registration: Nov 30 – Dec 7
- Kickoff: Dec 8
- Building period: Dec 8 – 20
- Submission deadline: Dec 20
- Judging: Dec 21 – 29
- Demo Day and winners: Dec 30

Ese párrafo dice que el registro va del 30 de noviembre al 7 de diciembre. El 17 de diciembre de 2026 el registro seguía habilitado en los datos de la página. No des por cerrado el registro solo por esa frase: míralo en la página.

La hora que importa para enviar es la marca `2026-12-21T02:59:00.000Z`, es decir, las 23:59 del domingo 20 de diciembre de 2026 en Chile continental.

### Recursos que la propia página enlaza

- [Stellar Docs](https://developers.stellar.org/docs)
- [Soroban Smart Contracts](https://developers.stellar.org/docs/build/smart-contracts/overview)
- [Reflector (price oracle)](https://reflector.network/docs)
- [Trustless Work (escrow)](https://docs.trustlesswork.com)
- [Passkey Kit / Smart Wallets](https://github.com/kalepail/passkey-kit)
- [ZK on Stellar](https://developers.stellar.org/docs/build/apps/zk)
- [Fystack docs](https://docs.fystack.io/)
- [Gaian API docs](https://developer.gaian.network/v2/introduction)
- [Gaian self-serve onboarding](https://developer.gaian.network/self-serve/overview)
- [Caatinga Docs](https://caatinga.xyz/docs/)
- [Cavos Docs](https://docs.cavos.xyz/)

El texto de la descripción también nombra [Stellar Passport](https://demo.stellarpassport.xyz).

## Errores frecuentes

- **Abrir cinco funciones y no cerrar ninguna.** Vuelve al paso 2 y deja una sola, funcionando.
- **Repositorio privado, o README que solo dice «npm install».** Quien evalúa tiene que entender el problema, cómo se ejecuta y qué herramientas de Stellar usaste.
- **Subir el archivo `.env` o una frase semilla.** Si ya se subió, esa llave quedó expuesta. Deja de usarla, crea otra cuenta de testnet y avisa a tu equipo. Borrar el archivo en un commit nuevo no alcanza: el secreto sigue en el historial. Tampoco lo pegues en un chat para «arreglarlo».
- **Probar en la red principal, o con la wallet del dinero real.** Cambia la wallet a testnet antes de conectar tu proyecto.
- **Una demo que solo abre en tu computador, o un enlace que pide tu usuario.** Publica y ábrelo en incógnito.
- **Decir que usas Stellar y no tener ni una transacción en Stellar Expert.** Haz una acción real y guarda el enlace.
- **Video largo, o video que no muestra la prueba.** Dos a cuatro minutos, con la transacción a la vista.
- **Guardar borrador y cerrar el computador.** Entra de nuevo y confirma que el estado dice enviado.
- **Un integrante sin perfil de builder, o sin GitHub conectado.** El texto de elegibilidad dice que eso descalifica al equipo completo.
- **Dejar que la IA invente direcciones, paquetes o un contrato en la red principal.** Contrasta cada enlace con la documentación oficial antes de entregarlo.
- **Enviar cuando en Chile continental ya pasó las 23:59 del 20 de diciembre de 2026.** El plazo es un reloj, no una intención.

## Antes de enviar: 10 minutos

Pon un temporizador. Hazlo en una ventana de incógnito, con el repositorio ya en GitHub.

1. **Minutos 0 a 2.** Abre el repositorio. ¿Es público? ¿El README dice el problema, la solución, cómo ejecutarlo, las direcciones de testnet y el equipo?
2. **Minutos 2 a 4.** Busca en el repositorio: `.env`, `SECRET`, `seed`, `S...` de una llave secreta. No debe aparecer nada de eso. Revisa también que el `.gitignore` exista.
3. **Minutos 4 a 6.** Abre la demo y recorre el flujo principal una sola vez, como si fueras otra persona.
4. **Minutos 6 a 8.** Abre [Stellar Expert en testnet](https://stellar.expert/explorer/testnet) y encuentra la transacción de esa prueba. Copia el enlace al README si todavía no está.
5. **Minutos 8 a 9.** Reproduce el video entero. Se ve, se escucha y muestra la misma prueba.
6. **Minuto 9 a 10.** En el formulario: challenge elegido, nombre, repositorio, resumen, cómo usa Stellar, perfil de builder y perfil de GitHub. Cada integrante tiene perfil. El reloj de Chile continental todavía no marca las 23:59 del 20 de diciembre de 2026. Ahí sí, envía.

Si uno de esos puntos falla, arregla ese punto antes de seguir con el resto. Un envío corto y verdadero alcanza más que uno apresurado.

## Enlaces útiles

Todos estos enlaces se comprobaron el 17 de diciembre de 2026.

- Documentación oficial de Stellar: [developers.stellar.org](https://developers.stellar.org/) y el [índice de docs](https://developers.stellar.org/docs)
- Redes, testnet y Friendbot: [Networks](https://developers.stellar.org/docs/networks#friendbot) y el servicio [friendbot.stellar.org](https://friendbot.stellar.org)
- Fondear una cuenta de prueba desde el laboratorio: [Stellar Lab](https://developers.stellar.org/docs/tools/lab/account#fund-account)
- Wallet Varial, antes Freighter: [guía oficial](https://developers.stellar.org/docs/build/guides/freighter), [conectarla a testnet](https://developers.stellar.org/docs/build/guides/freighter/connect-testnet) y descarga en [varialwallet.com](https://varialwallet.com/)
- Stellar Wallets Kit: [documentación](https://stellarwalletskit.dev/) y [código](https://github.com/Creit-Tech/Stellar-Wallets-Kit), también citado en [Wallets de la documentación de Stellar](https://developers.stellar.org/docs/tools/developer-tools/wallets)
- SDKs: [herramientas de SDK](https://developers.stellar.org/docs/tools/sdks)
- Contratos Soroban: [visión general](https://developers.stellar.org/docs/build/smart-contracts/overview)
- Explorador de la red de pruebas: [stellar.expert/explorer/testnet](https://stellar.expert/explorer/testnet)
- Discord de Tellus Cooperative: [discord.gg/3HNPJUkUw](https://discord.gg/3HNPJUkUw)
- Página del hackathon: [Build Your Bridge](https://demo.stellarpassport.xyz/hackathons/build-your-bridge-hackathon)

[← Volver a Producto y MVP](README.md) · [Volver al inicio](../README.md)
