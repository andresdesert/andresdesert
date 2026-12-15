![Andrés Simahan · Senior QA Engineer. Automatización web y API, seguridad defensiva.](.github/portada/es.png)

[English](README.en.md) · [CV y experiencia](https://andres-simahan.web.app/) · [LinkedIn](https://www.linkedin.com/in/andres-simahan/)

## ¿Cómo sé si a Ana le cobraron dos veces?

Ana toca **Enviar**. La pantalla se queda congelada y vuelve a intentarlo. Aunque los dos intentos devuelvan éxito, todavía me falta saber cuánto dinero salió de su cuenta.

Soy **Andrés Simahan**. Trabajo en QA desde hace más de ocho años, con experiencia en banca y fintech. Automatizo pruebas web y de API. Estoy profundizando en seguridad de aplicaciones, en especial en lo que pasa cuando un flujo falla a mitad de camino.

### Elegí por dónde empezar

- **[Seguir la transferencia de Ana](https://andres-simahan.web.app/atalaya.html#wallet-case)**<br>
  Una historia interactiva para decidir si el pago se duplicó. Se abre en el navegador.

- **[Leer y ejecutar la prueba](https://github.com/andresdesert/qa-reintentos)**<br>
  Los mismos códigos HTTP, dos saldos distintos. Un ejemplo en Node.js que corre sin instalar paquetes.

- **[Probar CyberWallet Lab](https://cyberwallet-lab.onrender.com/)**<br>
  Una billetera que desarrollé con Java, Spring Boot y React. Reenviá una orden y compará el comprobante con el historial.

- **[Investigar un fallo en Atalaya](https://andres-simahan.web.app/entrevista.html)**<br>
  Una reserva vence a los 120 segundos. Probá el segundo anterior, el exacto y el siguiente. Después revisá la corrección.

Los casos usan datos ficticios. CyberWallet puede tardar en arrancar después de un período de inactividad.

### Una pregunta para la entrevista

Si el recibo de ayer y el saldo de hoy difieren, ¿hay un bug? Primero miraría qué ocurrió entre las dos lecturas. En la prueba de reintentos dejé ese caso cubierto.
