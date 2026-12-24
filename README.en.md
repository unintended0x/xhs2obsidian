<p align="center">
  <img src="assets/logo.png" alt="XHS Sync Logo" width="100" />
</p>

<h1 align="center">XHS Sync · Xiaohongshu → Obsidian</h1>

<p align="center">
  Sync Xiaohongshu (RedNote) bookmarks, likes and posts to Obsidian — with media localization and AI classification.
</p>

<p align="center">
  <a href="https://github.com/unintended0x/xhs2obsidian/releases/latest">
    <img src="https://img.shields.io/github/v/release/unintended0x/xhs2obsidian?style=flat-square&color=ff2442" alt="Latest Release" />
  </a>
  <a href="https://github.com/unintended0x/xhs2obsidian/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/unintended0x/xhs2obsidian?style=flat-square" alt="License" />
  </a>
  <img src="https://img.shields.io/badge/Obsidian-Desktop%20Only-7c3aed?style=flat-square&logo=obsidian" alt="Desktop Only" />
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-blue?style=flat-square" alt="Platform" />
</p>

<p align="center">
  <a href="README.md">中文</a> · <a href="#english">English</a>
</p>

<p align="center">
  <img src="assets/screenshot-vault.png" alt="Obsidian Vault preview" width="780" />
</p>

---

## English

### ✨ Features

| Feature | Description |
|---------|-------------|
| 📚 **3 content types** | Bookmarks · Likes · Posts |
| 🖼️ **Local media** | Images and videos downloaded locally for offline access |
| 🤖 **AI classification** | Auto-categorize notes into custom folders via any OpenAI-compatible API |
| 💬 **Comment sync** | Optionally sync top-level and sub-comments with configurable limits |
| ⏱️ **Auto sync** | Background timer-based sync, pauses on rate-limit or auth failure |
| 🔄 **Incremental sync** | Tracks synced IDs to avoid duplicates |
| 📁 **Album folders** | Bookmarks organized into album sub-folders |
| 📝 **Structured notes** | Frontmatter with id, author, tags, aiTags, category, likes, comments |

### 🚀 Installation

Install via **BRAT** so future versions update automatically. Manually replacing files won't receive updates.

1. Open Obsidian → **Settings → Community plugins → Browse**, search for **BRAT** and install/enable it

   <img src="assets/brat-step1-browse.png" alt="Community plugins → Browse" width="720" />

   <img src="assets/brat-step2-search.png" alt="Search for BRAT and install it" width="480" />

2. Go back to **Settings → Community plugins** and open **BRAT** in the left plugin list
3. Click the **＋** next to **Beta plugin list**

   <img src="assets/brat-step3-plus.png" alt="The plus button next to Beta plugin list" width="720" />

4. In the "Beta plugin's GitHub repository" dialog, enter the repository URL and press Enter (it will select "Latest version" by default):

   ```
   https://github.com/unintended0x/xhs2obsidian
   ```

   <img src="assets/brat-step4-repo.png" alt="Enter the GitHub repository URL and add the plugin" width="720" />

5. Click **Add plugin**. Once installed, make sure **XHS Sync** is enabled in Obsidian **Settings → Community plugins**
6. BRAT will automatically detect new GitHub Releases and keep the plugin up to date

> **Note:** This plugin uses Electron browser windows and only works on Obsidian **desktop** (macOS / Windows / Linux).

### 📖 Quick Start

1. **Login** — Settings → XHS Sync → **Login** → complete login in the built-in browser → click **Extract Cookie**
2. **Configure** — Choose your sync target (bookmarks, likes, or posts)
3. **Sync** — Click the cloud icon in the ribbon, or use the command palette (`Cmd/Ctrl+P`)

### ⚙️ Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| Root folder | `RedNote` | Storage directory in your vault |
| Sync target | Bookmarks | What to sync via ribbon icon |
| Sync tags | On | Write hashtags to frontmatter |
| Sync albums | Off | Organize bookmarks into album sub-folders |
| Fetch comments | Off | Sync comments and replies per note |
| Auto sync | Off | Background sync at a fixed interval |
| Sync interval | 10 min | Minimum 10 minutes recommended |
| AI classify | Off | Requires OpenAI-compatible API credentials |

### ❓ FAQ

**Q: "Please login first" error**  
Your cookie has expired. Click "Re-login" in settings to refresh.

**Q: Sync stops with a rate-limit error**  
Reduce batch size to 3–5 and wait a few minutes before retrying.

**Q: Images or videos are missing**  
XHS media URLs expire quickly. Sync soon after saving content. Clear cache to retry failed downloads.

---

## 🤝 Contributing

Issues and PRs are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting.

## ⚠️ Disclaimer

This plugin is not affiliated with or endorsed by Xiaohongshu (小红书). It accesses only your own personal data via the web interface. Use responsibly and in compliance with Xiaohongshu's Terms of Service.

## 📄 License

[MIT](LICENSE) © unintended0x
