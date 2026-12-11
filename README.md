# MGHF website prototype

Interactive, high-fidelity prototype of the Micro-Green Housing Finance website (7 pages: Home, About Us, Home Purchase Loan, Self-Construction Loan, Renovation Loan, Loan Against Property, Top-Up Home Loan), built for senior management review.

## Run locally
No build step. Serve the folder with any static server, for example:

    python3 -m http.server 8000

then open http://localhost:8000. Pages use hash routes such as `#about` and `#loan-against-property`.

## Notes
- Plain HTML, CSS and JavaScript (`index.html`, `app.js`, `assets/`).
- EMI calculator figures are illustrative (default rate 9.5%).
- Forms validate input but do not send or store any data.
- Items marked "To be confirmed" and placeholder pages need MGHF sign-off before launch.
