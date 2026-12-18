![Andrés Simahan · Senior QA Engineer. Web and API automation, defensive security.](.github/portada/en.png)

[Español](README.md) · [Résumé](https://andres-simahan.web.app/en.html) · [LinkedIn](https://www.linkedin.com/in/andres-simahan/)

## How would I know if Ana was charged twice?

Ana sends a payment. The screen stops responding, so she taps **Send** again. Both attempts return success. I still need to find out how much money left her account.

I'm **Andrés Simahan**. I've worked in QA for over eight years, including banking and fintech. I automate web and API tests. I'm expanding into application security, with a particular interest in what happens when a transaction fails halfway through.

### Explore the work

- **[Read and run the test](https://github.com/andresdesert/qa-reintentos/blob/main/README.en.md)**<br>
  The same status codes, two different balances. A Node.js exercise with no packages to install.

- **[Try CyberWallet Lab](https://cyberwallet-lab.onrender.com/)**<br>
  A wallet I built with Java, Spring Boot and React. Replay a transfer and compare the receipt with the ledger. The interface is in Spanish.

- **[Would you ship it? · Atalaya](https://andresdesert.github.io/atalaya-demo/en.html)**<br>
  Every test passed. Atalaya compares two releases of a fictional shop using real Playwright and Semgrep reports, and shows what stopped being checked.

- **[Customize a store · Cauce](https://andresdesert.github.io/cauce-demo/#en)**<br>
  My design system. Change the brand and try the cart, a booking and a transfer. If a purchase stays unconfirmed, the buyer can check the order.

- **[Can your store handle the sale? · Traza](https://andresdesert.github.io/traza-demo-web/en.html)**<br>
  Compares two architectures under simulated demand. It does not measure a production system.

All examples use fictional data. CyberWallet may take a little while to start after a period of inactivity.

### A question for an interview

Yesterday's receipt and today's balance disagree. Is that a bug? I'd start by looking at what happened between the two readings. The retry exercise includes a test for that situation.
