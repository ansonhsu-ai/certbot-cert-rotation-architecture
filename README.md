# Certbot 憑證自動置換架構圖

一份 HTML 網頁式 3D 架構圖，呈現以下流程：

- Mac Mini 安裝 Certbot，經 ACME 向 Let's Encrypt 或 TWCA 自動申請／續期憑證。
- 內網設備使用 DNS-01 驗證，經公開 DNS 新增 TXT 記錄。
- 憑證取得後依設備格式轉換（PEM／PFX，含中繼鏈與私鑰）。
- Mac Mini 上的 Codex 使用 KOPSPTY 終端機，以排程經 SSH 連到不支援 ACME 的設備，置換憑證、重載服務、驗證生效與到期日。
- 失敗告警與紀錄，到期前提前續期，避免憑證過期。

## 開啟方式

直接開啟 `index.html`，或透過 GitHub Pages 線上瀏覽。

## 注意事項

- 公司 FQDN 須為公開網域下的名稱；`.lan`、`.local`、短主機名無法由公開 CA 核發。
- Let's Encrypt 只提供 DV 憑證；內部名稱會進入公開 Certificate Transparency 記錄，不想暴露可用萬用字元憑證。
- 憑證有效期正在縮短：現行 90 天，2027-02-10 起預設 64 天，2028-02-16 起 45 天，2029-03-15 起上限 47 天。
- TWCA 的 ACME 目錄網址、帳號綁定與驗證方式，待向 TWCA 確認。
- Certbot 可安裝於 Linux／macOS／BSD／Windows，官方重心為 Linux／BSD；macOS 非官方重心。

圖中每張節點說明卡都分開標示「文件事實／架構建議／待確認」。
