---
title: "¿Qué es el certificado SSL y por qué mi navegador dice que mi web no es segura?"
description: "¿Tu navegador dice que tu web no es segura? Descubre qué es un certificado SSL, por qué aparece el aviso, qué tipos existen y cómo solucionarlo paso a paso."
date: 2026-12-10
locale: es
tags: ["certificado SSL", "seguridad web", "HTTPS", "ciberseguridad"]
draft: false
---

Abres tu propia página web y, junto a la dirección, el navegador muestra un aviso: "No seguro". O peor: una pantalla de advertencia a toda página que dice que la conexión no es privada. No has cambiado nada, la web carga igual que siempre y, sin embargo, tus visitantes ven ese mensaje antes que tu contenido.

La causa casi siempre es la misma: falta un certificado SSL, o el que hay tiene algún problema. La buena noticia es que se soluciona, en la mayoría de los casos, en pocos minutos y sin pagar nada. Esta guía explica qué es un certificado SSL, por qué aparece ese aviso y cómo arreglarlo paso a paso.

## ¿Qué es un certificado SSL?

Un certificado SSL es un pequeño archivo digital instalado en el servidor de tu web que cumple dos funciones:

1. **Cifra la conexión** entre el navegador de quien te visita y tu servidor, para que nadie en el camino pueda leer lo que se envía.
2. **Acredita que tu dominio es quien dice ser**, porque lo ha firmado una autoridad de certificación en la que los navegadores confían.

Es lo que convierte `http://` en `https://` y hace aparecer el candado junto a la dirección. Sin él, todo lo que viaja entre el visitante y tu web —contraseñas, formularios, datos de pago— va en texto plano y cualquiera en la misma red podría leerlo.

El nombre es un poco engañoso: SSL (Secure Sockets Layer) es el protocolo original, ya retirado por inseguro. Lo que se usa hoy es su sucesor, TLS (Transport Layer Security), pero todo el mundo sigue diciendo "certificado SSL".

## SSL, TLS y HTTPS: en qué se diferencian

Se usan como si fueran lo mismo, pero son tres piezas distintas:

- **El certificado SSL** es el archivo: contiene tu clave pública, el nombre de tu dominio, quién lo emitió y hasta cuándo es válido.
- **TLS** es el protocolo: las reglas que usan el navegador y el servidor para cifrar la conexión.
- **HTTPS** es el resultado: la versión segura de HTTP que ves en la barra de direcciones cuando todo lo anterior funciona.

En resumen: el certificado es el archivo, TLS es el protocolo y HTTPS es lo que aparece en la barra de direcciones.

## ¿Cómo funciona un certificado SSL?

Cada vez que alguien abre tu web, el navegador y el servidor negocian la conexión segura en un proceso llamado *handshake*. Ocurre en milisegundos y el visitante no lo nota:

1. **El navegador se conecta** y pide al servidor que se identifique.
2. **El servidor responde** enviando una copia de su certificado, con la clave pública dentro.
3. **El navegador verifica** que el certificado esté firmado por una autoridad de confianza, que no haya caducado y que el nombre coincida con el dominio que se está visitando.
4. **Se acuerda una clave de sesión** y a partir de ahí todo lo que viaja entre ambos va cifrado.

Si alguna de esas comprobaciones falla, el visitante ve una advertencia en lugar de tu contenido. Por eso un problema con el certificado puede costarte una visita antes de que lea una sola línea.

## Por qué aparece el aviso de "No seguro"

El aviso no siempre significa lo mismo. Estas son las causas más habituales, de la más común a la más rara:

### 1. Tu web no tiene certificado

Es la causa número uno. Si tu web carga por `http://` y nunca se instaló un certificado, Chrome, Firefox, Safari y Edge muestran "No seguro" junto a la dirección. No es un error: es el navegador avisando de que la conexión no está cifrada.

### 2. El certificado ha caducado

Todos los certificados tienen fecha de caducidad. Los gratuitos duran 90 días y se renuevan solos si la renovación automática está bien configurada; si falla, el certificado caduca y el navegador bloquea la web con una pantalla de advertencia. Es uno de los fallos más frecuentes en webs que "de repente" dejan de funcionar.

### 3. El nombre del dominio no coincide

El certificado se emite para una dirección concreta. Si cubre `tudominio.com` pero no `www.tudominio.com` (o al revés), o si se instaló un certificado de otro dominio, el navegador lo rechaza. Es el error clásico después de cambiar de dominio o de añadir un subdominio nuevo.

### 4. Es un certificado autofirmado

Si el certificado lo firmó el propio servidor en lugar de una autoridad reconocida, el navegador no tiene forma de verificarlo y muestra la advertencia. Los certificados autofirmados valen para pruebas internas, nunca para una web pública.

### 5. Contenido mixto

La página carga por HTTPS, pero algunas imágenes, vídeos o scripts se cargan por `http://`. El navegador entonces retira el candado o muestra parte de la página como no segura. Suele pasar al migrar una web antigua a HTTPS sin actualizar los enlaces internos.

### 6. No hay redirección de HTTP a HTTPS

El certificado está bien instalado, pero la versión `http://` sigue abierta y es la que se indexa o la que comparten tus clientes. Sin una redirección que fuerce el HTTPS, parte de tus visitas seguirán entrando por la versión insegura.

## ¿Qué le cuesta a tu negocio una web sin HTTPS?

No es solo un detalle técnico. Una web marcada como no segura:

- **Pierde confianza al instante.** Muchos visitantes cierran la página al ver el aviso, sobre todo si van a rellenar un formulario o comprar algo.
- **Pierde ventas.** Nadie quiere introducir sus datos de pago en una web que el propio navegador marca como insegura.
- **Pierde posiciones en Google.** Google usa HTTPS como señal de posicionamiento desde hace años, y Chrome marca explícitamente todas las páginas HTTP como "No seguro".

En la práctica, hoy una web sin HTTPS parece abandonada o poco profesional, aunque el contenido sea bueno.

## Tipos de certificados SSL: DV, OV y EV

Los certificados se clasifican según lo que comprueba la autoridad antes de emitirlos. El cifrado es el mismo en los tres; solo cambia el nivel de verificación:

### DV (validación de dominio)

Solo se comprueba que controlas el dominio, con un archivo en la web o un registro DNS. Se emite en minutos y de forma automática. Es el tipo de todos los certificados gratuitos y basta para la inmensa mayoría de webs, blogs y tiendas.

### OV (validación de organización)

Además del dominio, se verifica que la empresa existe de verdad: documentos de registro, dirección y teléfono. El nombre de la organización queda escrito dentro del certificado. La emisión tarda de uno a varios días.

### EV (validación extendida)

La verificación más estricta de la empresa. Antes los navegadores lo mostraban con una barra verde con el nombre de la empresa, pero Chrome y Safari dejaron de destacarlo hace años porque los usuarios no se fijaban en esa señal. Hoy solo tiene sentido cuando lo exige un banco, un contrato o una licitación.

También existen variantes según los dominios que cubren: **wildcard**, que protege un dominio y todos sus subdominios (`*.tudominio.com`), y **multidominio**, que cubre varios dominios distintos con un solo certificado.

## ¿Certificado gratis o de pago?

Un certificado gratuito cifra la conexión exactamente igual que uno de pago: el navegador no los distingue por nivel de protección. La diferencia está en qué se comprueba, cuánto dura y quién se encarga de renovarlo.

La opción gratuita más conocida es **Let's Encrypt**, una autoridad sin ánimo de lucro que emite certificados DV mediante el protocolo ACME: un programa en el servidor valida el dominio, obtiene el certificado y lo renueva solo. La mayoría de los hostings lo incluyen gratis en sus paneles y lo activan con un clic. ZeroSSL es otra alternativa gratuita similar.

Pagar tiene sentido en estos casos:

- **Necesitas un OV o un EV**, porque un cliente, un banco o un contrato lo exige. Let's Encrypt solo emite DV.
- **Quieres soporte y garantía.** Las autoridades de pago ofrecen ayuda directa y un seguro que cubre ciertos daños si el certificado falla.
- **Tu servidor no renueva solo.** Un certificado de pago dura más (hasta 200 días), así que lo cambiarás menos veces al año.

Para una web normal, un blog o una tienda pequeña, el gratuito es lo habitual. Lo importante no es pagar, es que se renueve solo y no caduque.

## Cómo conseguir un certificado SSL paso a paso

### Si tu web está en un hosting compartido

1. Entra en el panel de tu hosting (cPanel, Plesk o el panel propio del proveedor).
2. Busca la sección "SSL", "Seguridad" o "Let's Encrypt".
3. Activa el certificado gratuito para tu dominio y marca también el `www`.
4. Activa la opción "Forzar redirección HTTPS" o "Force HTTPS" para que todo el tráfico use la versión segura.
5. Comprueba que la web carga con el candado.

### Si tu web está en un VPS o servidor propio

1. Instala Certbot, la herramienta oficial de Let's Encrypt.
2. Ejecuta el comando para tu servidor web (por ejemplo, `sudo certbot --nginx -d tudominio.com -d www.tudominio.com`).
3. Certbot verifica el dominio, instala el certificado y configura la redirección a HTTPS.
4. Comprueba la renovación automática con `sudo certbot renew --dry-run`.

### Si usas Cloudflare u otro CDN

Muchos servicios como Cloudflare ofrecen un certificado gratuito en su capa: activas el modo "Full" o "Full (strict)" y el tráfico entre el visitante y Cloudflare queda cifrado. Asegúrate de que también haya un certificado válido entre Cloudflare y tu servidor, o la cadena no estará completa.

## Cómo comprobar que todo funciona

Después de instalarlo, haz estas tres comprobaciones:

1. **Abre tu web en el navegador** y confirma que aparece el candado y la dirección empieza por `https://`. Haz clic en el candado para ver a quién se emitió el certificado y hasta cuándo es válido.
2. **Prueba la versión sin "s"**: escribe `http://tudominio.com` y confirma que te redirige automáticamente a la versión segura.
3. **Analiza la web con SSL Labs** (ssllabs.com/ssltest): te da una nota de la A a la F y señala problemas de configuración, como protocolos antiguos o contenido mixto.

Si algo falla, el propio informe de SSL Labs y el mensaje del navegador te dirán cuál de las seis causas de antes es la culpable.

## Preguntas frecuentes

### ¿Un certificado SSL gratis es seguro?

Sí. Cifra la conexión con la misma solidez que uno de pago. Lo que cambia es el nivel de verificación de la empresa y la duración, no la protección.

### ¿Cuánto dura un certificado SSL?

Los gratuitos de Let's Encrypt duran 90 días y se renuevan automáticamente. Los de pago duran más, pero las reglas se están endureciendo: desde marzo de 2026 ningún certificado público puede durar más de 200 días, y ese límite seguirá bajando en los próximos años. Por eso la renovación automática es cada vez más importante.

### ¿El HTTPS mejora el SEO?

Sí, es una señal de posicionamiento que Google tiene en cuenta, aunque pequeña frente a otros factores. Su efecto real es mayor en confianza y conversiones: una web con el candado retiene más visitantes que una marcada como no segura.

### ¿Necesito un certificado si mi web no vende nada?

Sí. Aunque no haya pagos ni formularios, los navegadores marcan como no seguras todas las webs sin HTTPS, y tus visitantes ven el aviso igualmente. Además, sin cifrado cualquiera en la misma red puede ver qué páginas visitan.

### ¿El certificado SSL protege mi web de hackers?

No del todo. El certificado cifra la conexión y acredita tu dominio, pero no protege el servidor, ni el código de la web, ni las contraseñas débiles. Es una capa de seguridad necesaria, pero no la única.

## Conclusión

El certificado SSL es lo que hay detrás del candado del navegador: cifra la conexión entre tus visitantes y tu web y demuestra que tu dominio es quien dice ser. Cuando el navegador dice que tu web no es segura, casi siempre es por una de seis causas: no hay certificado, ha caducado, no coincide con el dominio, es autofirmado, hay contenido mixto o falta la redirección a HTTPS.

Para la mayoría de las webs, la solución es un certificado gratuito de Let's Encrypt con renovación automática, que se activa en pocos minutos desde el panel del hosting. Comprueba el candado, la redirección y la fecha de caducidad, y el aviso desaparecerá. Y si tu web la gestiona otra persona, ya sabes exactamente qué pedirle: HTTPS activo, redirección forzada y renovación automática.
