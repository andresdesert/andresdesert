![Andrés Simahan · Senior QA Engineer. Web and API automation, defensive security.](.github/portada/en.png)

[Español](README.md) · [Résumé](https://andres-simahan.web.app/en.html) · [LinkedIn](https://www.linkedin.com/in/andres-simahan/)

## How would I know if Ana was charged twice?

Ana sends a payment. The screen stops responding, so she taps **Send** again. Both attempts return success. I still need to find out how much money left her account.

I'm **Andrés Simahan**. I've worked in QA for over eight years, including banking and fintech. I automate web and API tests. I'm expanding into application security, with a particular interest in what happens when a transaction fails halfway through.

### Explore the work

- **[Follow Ana's transfer](https://andres-simahan.web.app/atalaya-en.html#wallet-case)**<br>
  An interactive story. Decide whether Ana was charged twice, right in your browser.

- **[Read and run the test](https://github.com/andresdesert/qa-reintentos/blob/main/README.en.md)**<br>
  The same status codes, two different balances. A Node.js exercise with no packages to install.

- **[Try CyberWallet Lab](https://cyberwallet-lab.onrender.com/)**<br>
  A wallet I built with Java, Spring Boot and React. Replay a transfer and compare the receipt with the ledger. The interface is in Spanish.

- **[Investigate a bug in Atalaya](https://andres-simahan.web.app/entrevista.html)**<br>
  A reservation expires at 120 seconds. Test just before, on and after the boundary, then check the fix. This exercise is in Spanish.

All examples use fictional data. CyberWallet may take a little while to start after a period of inactivity.

### A question for an interview

Yesterday's receipt and today's balance disagree. Is that a bug? I'd start by looking at what happened between the two readings. The retry exercise includes a test for that situation.
