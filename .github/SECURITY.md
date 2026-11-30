# Security Policy

[English](#english) | [中文](#中文)

## English

### Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, pull requests, or discussions.**

Report them privately through GitHub's private vulnerability reporting:

**[Report a vulnerability](https://github.com/Wei-Shaw/sub2api/security/advisories/new)**

(Repository → **Security** tab → **Report a vulnerability**.) Only the maintainers can see the report, and the advisory becomes the place to discuss, fix, and eventually publish the issue.

If you cannot use GitHub private vulnerability reporting, email **dev@sub2api.org** instead, with `[Security]` in the subject line.

A useful report includes:

- The affected component and version (release tag or commit)
- Impact: what an attacker can do and which privileges they need
- Minimal reproduction steps or a proof of concept
- Any non-default configuration required to trigger the issue
- A suggested fix, if you have one

### Supported Versions

Sub2API releases frequently, and fixes ship in a new release rather than being backported.

| Version | Supported |
| ------- | --------- |
| Latest release | ✅ |
| Older releases | ❌ |

Please confirm that the issue reproduces on the latest release or on `main` before reporting.

### Scope

In scope: the Sub2API backend, frontend, official Docker images, and deployment files in this repository.

Usually out of scope:

- Issues that require already-compromised admin credentials or server access
- Risks arising from explicitly weakening documented security settings (for example, disabling `security.url_allowlist`)
- Vulnerabilities in upstream AI providers or third-party dependencies with no Sub2API-specific impact (please report those upstream)
- Missing best-practice headers or scanner output without a demonstrated impact

### Disclosure Process

1. We acknowledge the report and assess its validity and severity.
2. We develop a fix privately in the advisory and may ask you to verify it.
3. We publish a release containing the fix, then publish the GitHub Security Advisory (with a CVE when applicable), crediting you unless you prefer to stay anonymous.

Please keep details private until the advisory is published. This is a volunteer-maintained project, so response times are best effort.

## 中文

### 報告漏洞

**請不要通過公開的 Issue、Pull Request 或 Discussion 報告安全漏洞。**

請使用 GitHub 私密漏洞報告功能提交：

**[提交漏洞報告](https://github.com/Wei-Shaw/sub2api/security/advisories/new)**

（倉庫 → **Security** 標籤頁 → **Report a vulnerability**。）報告僅維護者可見，後續的討論、修復與公告發布都在該安全公告中進行。

如果無法使用 GitHub 私密漏洞報告，也可以傳送郵件至 **dev@sub2api.org**，郵件標題請註明 `[Security]`。

報告中建議包含：

- 受影響的元件與版本（Release tag 或 commit）
- 影響：攻擊者能做什麼、需要什麼許可權
- 最小復現步驟或 PoC
- 觸發問題所需的非預設配置
- 修復建議（如有）

### 支援的版本

Sub2API 發版頻繁，安全修復隨新版本釋出，不向舊版本回移。

| 版本 | 是否支援 |
| ---- | -------- |
| 最新 Release | ✅ |
| 更早的版本 | ❌ |

報告前請先確認問題在最新 Release 或 `main` 上仍可復現。

### 範圍

範圍內：本倉庫中的 Sub2API 後端、前端、官方 Docker 映象與部署檔案。

通常不在範圍內：

- 需要事先已掌握管理員憑據或伺服器許可權才能利用的問題
- 因主動關閉文件中的安全配置（如關閉 `security.url_allowlist`）而產生的風險
- 上游 AI 服務商或第三方依賴自身的漏洞，且對 Sub2API 無特定影響（請向上游報告）
- 僅缺少最佳實踐響應頭或掃描器輸出，但未證明實際影響

### 披露流程

1. 我們確認收到報告，並評估其有效性與嚴重程度。
2. 我們在安全公告中私下開發修復，可能請你協助驗證。
3. 我們先發布包含修復的版本，再公開 GitHub 安全公告（適用時申請 CVE），並致謝報告者（如你希望匿名則不署名）。

在公告發布前請勿公開漏洞細節。本專案由志願者維護，響應時間盡力而為。
