Laboratorio DMZ – Cisco Packet Tracer

Objetivo: Este laboratorio tiene como objetivo practicar la configuración de una red con una zona desmilitarizada (DMZ), donde se pueda publicar un servidor web de manera segura.
El ejercicio busca comprender cómo funcionan las conexiones entre una red interna, una red externa y una zona intermedia protegida.

Contenido del repositorio

Archivo pkt topología del laboratorio con todos los dispositivos configurados.

Informe del laboratorio: descripción del proceso paso a paso, comandos aplicados, pruebas realizadas y conclusiones.

Capturas de evidencia: imágenes que muestran la conectividad y las pruebas de seguridad realizadas.

Resumen del trabajo

Se configuró un router principal con tres interfaces que conectan la red interna, la DMZ y la red externa.
Se aplicó NAT estático para publicar el servidor web, y se crearon ACLs para controlar qué tipo de tráfico puede circular entre las redes.

La red interna puede acceder al servidor DMZ. El servidor DMZ no puede iniciar conexiones hacia la LAN. Desde Internet, solo se permite el acceso web al servidor.