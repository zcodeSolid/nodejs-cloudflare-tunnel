# 🌐 Node.js + Cloudflare Tunnel Test

Hey there! 👋
This is a tiny project to show how you can take a **local Node.js server** and make it publicly accessible using **Cloudflare Tunnel**. Perfect for sharing your local stuff without messing with your router or firewall.

---

## 🗂 Project Layout

```
cf-tunnel-node/
├── public/         ← Your static files (index.html, images, CSS…)
├── server.js       ← Node.js server using Express
├── package.json    ← Node dependencies
└── README.md       ← Yep, this file 😎
```

---

## ⚡ Requirements

* Node.js (v14+ recommended)
* npm (comes with Node)
* cloudflared (Cloudflare Tunnel)

---

## 🚀 How to Run

1. **Clone this repo**

```bash
git clone https://github.com/zcodeSolid/nodejs-cloudflare-tunnel.git
cd cf-tunnel-node
```

2. **Install dependencies**

```bash
npm install
```

3. **Start the Node server**

```bash
node server.js
```

Open [http://127.0.0.1:8080](http://127.0.0.1:8080) to check it’s working locally.

4. **Start the Cloudflare Tunnel** (in a new terminal)

```bash
cloudflared tunnel --url http://127.0.0.1:8080
```

You’ll get a URL like:

```
https://randomname.trycloudflare.com
```

Open it in your browser and voilà! Your local server is now online for everyone.

---

## 📝 Notes / Tips

* The `trycloudflare.com` URL changes every time you restart the tunnel.
* If you want a permanent URL, Cloudflare lets you set up a **named tunnel**.
* Be careful sharing the URL publicly—anyone with the link can access it.
* All static files go in `public/` so you can easily add images, CSS, or JS.

---

## 🎉 That’s it!

Play around, share your local stuff, or use it for testing.
It’s super easy and secure thanks to Cloudflare Tunnel. 😎
