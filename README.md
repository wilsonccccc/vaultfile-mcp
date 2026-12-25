# 🛡️ VaultFile MCP (aultfile-mcp)

> **Zero-upload local privacy & file utility MCP Server for AI Coding Agents** — official companion to **[VaultFile (https://ddukkit.com/files/)](https://ddukkit.com/files/)** (48 100% browser-executed file tools with 0 bytes uploaded).

[![Live Web Studio](https://img.shields.io/badge/Live_Web_Tools-48_Zero--Upload_Tools-10b981?style=for-the-badge)](https://ddukkit.com/files/)
[![License: MIT](https://img.shields.io/badge/License-MIT-4f46e5?style=for-the-badge)](./LICENSE)

## ⚡ 1-Command Install (Zero Dependencies · Node.js 20+)

### Claude Code
\\\ash
claude mcp add vaultfile -- npx -y github:yonggunyoung/vaultfile-mcp
\\\

### Cursor / Google Antigravity / Windsurf (mcp_config.json)
\\\json
{
  "mcpServers": {
    "vaultfile": {
      "command": "npx",
      "args": ["-y", "github:yonggunyoung/vaultfile-mcp"]
    }
  }
}
\\\

## 🧰 Built-in Local MCP Tools (0 External API Calls)

| Tool | What It Does Locally | Web UI Companion |
| :--- | :--- | :--- |
| \edact_pii\ | Scrubs emails, US SSNs, Luhn-validated credit cards, EU IBANs & AWS/OpenAI/Stripe/GitHub API keys into \[EMAIL_1]\ tokens before prompting external LLMs | [AI Prompt Privacy Scrubber](https://ddukkit.com/files/pii-text-redactor/) |
| \hash_file_checksum\ | Hardware-fast SHA-256, SHA-512 & MD5 binary verification | [File Hash Checksum Verifier](https://ddukkit.com/files/file-hash-checksum/) |
| \parse_ofx_to_csv\ | Converts QuickBooks/Bank OFX, QFX & QBO exports to clean QuickBooks/Xero CSV | [Bank Statement QBO/OFX Cleaner](https://ddukkit.com/files/bank-statement-csv-cleaner/) |
| \shift_subtitles\ | Converts SRT ↔ WebVTT ↔ plain transcript & shifts cues by ±ms | [Subtitle SRT/VTT Shifter](https://ddukkit.com/files/subtitle-srt-vtt-converter/) |
| \create_ics_invite\ | Generates RFC 5545 \.ics\ calendar invites for Apple/Google/Outlook | [Universal ICS Generator](https://ddukkit.com/files/ics-calendar-generator/) |

## 🌐 Need Visual Browser Tools? (48 Free Tools · 6 Languages)
Visit **[https://ddukkit.com/files/](https://ddukkit.com/files/)** for:
- **PDF Studio**: Merge, Split, Compress to exact 100KB/200KB/500KB, Visual Side-by-Side Contract Diff, Permanent Blackout Flatten Redactor, USD/EUR Freelance PDF Invoice Generator
- **Privacy & Images**: Lossless iPhone GPS/EXIF Scrubber, Edge-Aware Background Remover, HEIC/WebP/AVIF Batch Converter, US Visa (2×2") & EU Passport (35×45mm) Cropper, Brand Palette & WCAG Auditor
- **Audio & Video**: Pure-JS MP4/WebM → Animated GIF89a (no 30MB FFmpeg download), WebAudio Trimmer & Podcast Silence Cutter
- **1-Click Pipelines**: Chain Convert → Resize → Exact-KB Compress → Strip EXIF → Bulk Rename → ZIP locally!

Available in English (\/files/\), Korean (\/files/ko/\), Japanese (\/files/ja/\), Spanish (\/files/es/\), German (\/files/de/\), and Portuguese (\/files/pt/\).
