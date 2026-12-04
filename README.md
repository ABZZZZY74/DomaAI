# DomaAI — Discord AI Homework Bot

DomaAI is a beginner-friendly Discord bot built with **Node.js 18+** and **discord.js v14**. Students simply click a button on an embed, fill out a quick pop-up form (modal), and let **Google Gemini** (with automatic **Groq** fallback) solve and explain their homework while updating the embed live.

---

## Features

- **Zero AI Commands for Students:** Run `/homework-panel` once to post an interactive embed with a **Start Homework** button.
- **Pop-Up Form (Modal):** Collects Name, Subject, Year Group, Homework Question, and Extra Instructions.
- **Primary + Backup AI:** Uses **Google Gemini (`gemini-2.5-flash`)** first and automatically switches to **Groq (`llama-3.3-70b-versatile`)** if Gemini fails, times out, or hits rate limits.
- **Live Embed Updates:** Shows an animated loading embed while thinking, then replaces it with formatted sections (`Summary`, `Step-by-Step Explanation`, `Final Answer`, `Study Tip`).
- **Long Answer & Concurrency Safe:** Automatically splits long answers across follow-up embeds (or attaches a `.md` file if extra long) and handles multiple students submitting at the same time.
- **Free Hosting Ready:** Includes a lightweight HTTP health-check server on `PORT` so cloud hosts keep the bot alive.

---

## 1. Get Your API Keys

### A. Discord Bot Token & Client ID
1. Go to the [Discord Developer Portal](https://discord.com) and click **New Application**.
2. Give it a name (e.g., **DomaAI**) and copy the **Application ID** (`DISCORD_CLIENT_ID`) on the **General Information** tab.
3. Open the **Bot** tab on the left:
   - Click **Reset Token** and copy your token (`DISCORD_TOKEN`).
   - Scroll down to **Privileged Gateway Intents** and enable **Server Members Intent** (optional) — slash commands and modals work without Message Content Intent!
4. Open **OAuth2 → URL Generator**:
   - Check **`bot`** and **`applications.commands`**.
   - Under Bot Permissions, check **Send Messages**, **Embed Links**, **Attach Files**, and **Use Slash Commands**.
   - Copy the generated URL, open it in your browser, and invite **DomaAI** to your server.

### B. Google Gemini API Key (Primary AI)
1. Visit [Google AI Studio](https://google.com).
2. Click **Create API Key**, select or create a project, and copy the key (`GEMINI_API_KEY`).

### C. Groq API Key (Automatic Backup AI)
1. Visit the [Groq Console](https://groq.com).
2. Sign in, click **Create API Key**, name it `DomaAI`, and copy the key (`GROQ_API_KEY`).

---

## 2. Configure Environment Variables

1. Duplicate `.env.example` and rename it to `.env`:
   ```bash
   cp .env.example .env
   ```
2. Fill in your keys inside `.env`:
   ```env
   DISCORD_TOKEN=your_discord_bot_token
   DISCORD_CLIENT_ID=your_discord_application_id
   DISCORD_GUILD_ID=your_test_server_id_optional
   GEMINI_API_KEY=your_google_gemini_api_key
   GROQ_API_KEY=your_groq_api_key
   PORT=3000
   ```
   > **Tip:** Providing `DISCORD_GUILD_ID` registers `/homework-panel` in your server **instantly**. Leave it blank to register globally across all servers (takes up to 1 hour).

---

## 3. Install, Register Commands & Start Locally

Make sure you have **Node.js 18 or higher** installed:

```bash
# 1. Install dependencies
npm install

# 2. Register the /homework-panel slash command
npm run deploy

# 3. Start DomaAI
npm start
```

In Discord, type `/homework-panel` in any channel where DomaAI has permission to post.

---

## 4. Deploying to a Free Hosting Service

You can upload this entire folder (excluding `.env` and `node_modules`) to GitHub and connect it to **Render**, **Koyeb**, **Railway**, or a **Pterodactyl** bot host:

1. **Upload the files** (or push to a private GitHub repository).
2. **Add your Environment Variables** (`DISCORD_TOKEN`, `DISCORD_CLIENT_ID`, `DISCORD_GUILD_ID`, `GEMINI_API_KEY`, `GROQ_API_KEY`) in your host's dashboard settings.
3. **Set the Build & Start Commands:**
   - **Build Command:** `npm install`
   - **Start Command:** `npm run deploy && npm start`
4. Once online, run `/homework-panel` in your Discord channel and click **Start Homework**!
5. 
