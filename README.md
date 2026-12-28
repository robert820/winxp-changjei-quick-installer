<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | 經典倉頡與速成安裝器 (Classic Changjei & Quick)" width="300" />
</a>

<h1>經典倉頡與速成安裝器 (Classic Changjei & Quick)</h1>

<p>在 Windows 10 / 11 一鍵還原經典傳統倉頡與速成輸入法體驗</p>

<p>
  <strong>繁體中文</strong> ·
  <a href="docs/readme/README_zh-CN.md">简体中文</a> ·
  <a href="docs/readme/README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/winxp-changjei-quick-installer/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/winxp-changjei-quick-installer?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本軟體為閉源免費軟體（Freeware），授權條款請見 [LICENSE](LICENSE)。

## 主要功能

- **一鍵自動配置 TSF 與相容開關**：自動註冊 TSF 輸入法元件、寫入登錄檔並啟用 TSF3 覆蓋與舊版相容設定。
- **雙輸入法彈性選擇**：可單獨安裝「舊倉頡」或「舊速成（簡易）」，或一次配置兩套。
- **完全離線**：本機運行、無外部聯網行為，不收集鍵盤敲擊紀錄與個人資料。
- **輕鬆還原卸載**：內建解除安裝與登錄檔清理機制，一鍵還原成系統預設。

## 下載與驗證

前往 [GitHub Releases](https://github.com/robert820/winxp-changjei-quick-installer/releases/latest) 下載最新版本與查看更新紀錄。

| 檔案 | 大小 | VirusTotal |
| --- | --- | --- |
| `ClassicChangjeiQuick-v1.0.1.exe` | `6.71 MB` | [VirusTotal](https://www.virustotal.com/gui/file/8eaeda8c8fdb441e34228b7873c99bbe9dd6f074630b0e81977682335e0755ee) |

<details><summary><strong>SHA-256 雜湊值與驗證指令</strong></summary>

`8eaeda8c8fdb441e34228b7873c99bbe9dd6f074630b0e81977682335e0755ee`

```powershell
certutil -hashfile ClassicChangjeiQuick-v1.0.1.exe SHA256
```

</details>

> 本執行檔未購買商業 EV 程式碼簽章，部分防毒軟體可能出現啟發式誤報，建議下載後比對上方 SHA-256 雜湊值。

## 系統需求

| 作業系統 | 支援狀態 | 說明 |
| --- | --- | --- |
| Windows 11 / 10 (64-bit) | 完整支援 | 建議使用最新版本；免安裝單一執行檔 |
| Windows 10 (32-bit) | 完整支援 | 已實測安裝、解除與關閉驗證 |
| Windows 8.1 / 8 | 完整支援 | Win8（64/32 位元）與 Win8.1（64/32 位元，v1.0.1）已實測安裝、解除與關閉（結束碼 0） |
| Windows 7 SP1 | 完整支援 | Win7（64/32 位元）已實測安裝、解除與 v1.0.1 正常關閉（無錯誤事件） |

## 常見問題

<details>
<summary>Windows SmartScreen 顯示「已保護您的電腦」怎麼辦？</summary>

因獨立開發者工具未購買商業 EV 程式碼簽章，首次執行可能觸發 SmartScreen 警告。請點擊「**其他資訊**」→「**仍要執行**」，並確認檔案 SHA-256 與上方驗證表一致。

</details>

## 支援與官方專頁

- DEI 3C 官方部落格（介紹、教學與更新）：[blog.dei3c.com](https://blog.dei3c.com/2026/09/windows-old-changjie-quick.html)
- 下載與更新紀錄：[GitHub Releases](https://github.com/robert820/winxp-changjei-quick-installer/releases/latest)
- 問題回報與建議：[GitHub Issues](https://github.com/robert820/winxp-changjei-quick-installer/issues)

## 授權與第三方聲明

- 授權條款：[LICENSE](LICENSE)
- 第三方元件授權聲明：[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
