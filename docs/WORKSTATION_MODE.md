# Workstation mode

Run the self-contained web preview with:

```powershell
npm run dev:workstation
```

Open `http://127.0.0.1:3000`. The launcher starts the production Next.js web build with `WORKSTATION_MODE=true`. Member routes such as `/discover`, `/matches`, `/messages`, `/dates`, `/likes`, and `/profile` open the device-only preview. The preview uses four fictional profiles, stores changes in the current browser tab for 24 hours, and supports likes, passes, scripted conversations, and simulated date planning without Supabase or an API process.

This mode is for local product review and demonstrations. It does not create accounts, send messages, store member data, or make video calls. When the Supabase project and providers are restored, use the normal `npm run dev:api`, `npm run dev:web`, and `npm run dev:admin` commands for live service integration.
