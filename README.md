# Signal flow graph solver

Two tools for control engineering, in the browser:

- **Signal flow graphs:** draw the nodes and arrows, and it gives you the overall transfer function. It also lists the forward paths, the loops and the loops that don't touch.
- **Routh stability:** type a characteristic equation, and it says whether the system is stable, with the Routh table and the roots.

You can use letters as gains. For a path `G1`, `G2` with feedback `-H1` around `G1`, it answers `G1·G2 / (1 + G1·H1)`.

For `s^3+2s^2+3s+10` it says unstable, with two roots on the right-hand side.

The solver is Python with Flask. The drawing board is React.

## Run it

You need Python and Node.js. Start both parts, each in its own terminal:

```bash
cd flask-backend
pip install -r requirements.txt
python app.py
```

```bash
cd react-frontend
npm install
npm run dev
```

Then open the address it prints.

## Made by

Lojine Sameh, Badr Elsayed, Abdulrahman Ismail, Abdelrahman Nasr, Mohamed Mostafa and Nour Khaled, for a control engineering course at Alexandria University.
