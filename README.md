# Payroll SOAP Service

A payroll web service exposed over **SOAP** from an Express server and backed by MySQL, with a React client that calls it and shows the payroll in a table. Built for a university integration course (2025). The interface and data are in Spanish.

**Stack:** Node.js · Express · `soap` · MySQL (mysql2) · React · axios

## How it works

```
React client (NominaTable)
      │  SOAP envelope over HTTP POST (axios)
      ▼
Express + soap  ──  /soap  (contract: nomina.wsdl)
      │  getNomina → SELECT * FROM Nomina
      ▼
MySQL database "nominaunapec"
```

- `Server/nomina.wsdl` defines the `NominaService` contract with one operation, `getNomina`.
- `Server/SoapServer.js` serves that contract at `http://localhost:3000/soap` and returns the payroll rows from MySQL.
- `src/Client/NominaTable.js` builds the SOAP request, parses the XML response and renders the table.

## Run locally

Requires Node.js and MySQL with a `nominaunapec` database that has a `Nomina` table.

1. Set your database credentials as environment variables (`DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`). See `pullformopens/Server/.env.example`.
2. Start the SOAP server:
   ```bash
   cd pullformopens
   npm install
   node Server/SoapServer.js
   ```
3. In a second terminal, start the React client:
   ```bash
   cd pullformopens
   npm start
   ```
   The server already uses port 3000, so accept React's offer to run on another port.

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
