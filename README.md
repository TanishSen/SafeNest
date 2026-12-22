# SafeNest

Hospital dashboard for SafeNest, a patient-safety system that uses RFID cards and Bluetooth bands. It won 2nd place at Technothon 2025.

The dashboard shows who is in range of their hub, whose band has been tampered with, and how many beds each hub has left. Staff can search the patient list, add a patient and remove one.

Everything on screen is sample data from [`src/utils/data.jsx`](src/utils/data.jsx). Changes last until you reload, and the side menu is a design only. For a version that pairs with a real Bluetooth band, see [SafeNest-Dashboard](https://github.com/TanishSen/SafeNest-Dashboard).

## Run it

You need Node 20.19 or newer.

```bash
npm install
npm run dev
```

Open http://localhost:5173.

`npm run lint` and `npm run build` are the checks that run on every pull request.

Built with React, Vite, Tailwind CSS and Recharts.
