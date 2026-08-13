# Reverse Proxy

以 `Nginx + Docker Compose` 建立本機開發用的反向代理入口，集中處理多服務的 TLS 終止、網域分流與轉發標頭。

## 功能

- 單一入口管理多個服務（`80` / `443`）
- 依 `server_name` 分流到不同後端
- HTTP 自動轉向 HTTPS，並掛載本機 TLS 憑證
- 透過 `host.docker.internal` 轉發到執行在宿主機上的開發服務
- 每個網域一個設定檔，新增服務不需改動既有設定
- TLS 只開放 1.2 / 1.3、啟用 HTTP/2、隱藏版本號
- 支援 WebSocket 升級；未匹配網域的請求直接斷線

## 技術棧

- `nginx:stable`
- Docker Compose
- Nginx reverse proxy（`proxy_pass`、`X-Forwarded-*`）
- 本機 DNS 以 `hosts` 檔模擬

## 架構

```text
Browser
  https://app-a.local.test        https://app-b.local.test
              │                              │
              └──────────────┬───────────────┘
                             ▼
              Nginx Reverse Proxy (container)
                ├─ /etc/nginx/conf.d/*.conf
                └─ /etc/nginx/certs/*
                             │
              ┌──────────────┴───────────────┐
              ▼                              ▼
   host.docker.internal:8081      host.docker.internal:8083
```

## 專案結構

```text
reverse-proxy/
├─ docker-compose.yml
├─ hosts.example
├─ README.md
└─ nginx/
   ├─ certs/                                    # 憑證（不納入版控）
   │  └─ .gitkeep
   └─ conf.d/
      ├─ 00-common.conf.example                 # 共用設定（全站一份）
      └─ example.local.com.conf.example         # 單一網域模板
```

`nginx/certs/` 下的憑證與 `nginx/conf.d/*.conf` 皆已列入 `.gitignore`，
版控中只保留 `.example` 模板。

`conf.d` 依檔名排序載入，`00-common.conf` 的前綴是為了確保它早於
各網域設定被讀取（其中定義的 `$connection_upgrade` 會被後者引用）。

## 事前準備

需要 Docker Desktop（或 Docker Engine + Compose v2），以及本機可用的 TLS 憑證。
開發環境建議用 [mkcert](https://github.com/FiloSottile/mkcert) 產生受信任的自簽憑證：

```bash
mkcert -install
mkcert -cert-file nginx/certs/my-service.local.test.pem \
       -key-file  nginx/certs/my-service.local.test-key.pem \
       my-service.local.test
```

## 快速啟動

**第一次使用需先建立共用設定**（只需做一次）：

```bash
cp nginx/conf.d/00-common.conf.example nginx/conf.d/00-common.conf
```

啟動：

```bash
docker compose up -d
docker compose ps
docker compose logs -f reverse-proxy
```

停止：

```bash
docker compose down
```

## 新增一個網域

**1. 複製模板**

```bash
cp nginx/conf.d/example.local.com.conf.example \
   nginx/conf.d/my-service.conf
```

Windows PowerShell：

```powershell
Copy-Item .\nginx\conf.d\example.local.com.conf.example `
          .\nginx\conf.d\my-service.conf
```

**2. 調整三個地方**

| 項目 | 說明 |
|---|---|
| `server_name` | 改成你的網域，例如 `my-service.local.test` |
| `ssl_certificate` / `ssl_certificate_key` | 改成對應的憑證檔名 |
| `proxy_pass` | 改成後端服務的位址與埠 |

TLS、安全標頭、WebSocket、逾時等設定模板內已備妥，通常不需更動。
完整內容見 `nginx/conf.d/example.local.com.conf.example`。

**3. 加入 hosts**

```text
127.0.0.1 my-service.local.test
```

- macOS / Linux：`/etc/hosts`
- Windows：`C:\Windows\System32\drivers\etc\hosts`（需系統管理員權限）

**4. 重載設定**

```bash
docker exec local-reverse-proxy nginx -t     # 先驗證語法
docker exec local-reverse-proxy nginx -s reload
```

## 驗證與除錯

```bash
docker compose ps                              # 容器狀態
docker compose logs --tail=200 reverse-proxy   # 近期日誌
docker exec local-reverse-proxy nginx -T       # 匯出實際生效的完整設定
curl -kI https://my-service.local.test         # 確認回應與轉址
```

常見問題：

| 症狀 | 可能原因 |
|---|---|
| `502 Bad Gateway` | 後端服務沒啟動，或 `proxy_pass` 的埠號錯誤 |
| 憑證警告 | 未執行 `mkcert -install`，或憑證的網域與 `server_name` 不符 |
| 連不到宿主機服務 | 後端只綁 `127.0.0.1`，容器連不進去；改綁 `0.0.0.0` |
| 改了設定沒生效 | 忘記 `nginx -s reload`，或設定檔副檔名不是 `.conf` |
| `unknown "connection_upgrade" variable` | 沒有建立 `00-common.conf`（見「快速啟動」） |
| 連線直接被關閉 | Host 標頭沒有對應的 `server_name`，被 `default_server` 以 444 擋下 |

## 安全設定

`00-common.conf.example`：

| 設定 | 作用 |
|---|---|
| `server_tokens off` | 回應標頭與錯誤頁不顯示 nginx 版本號 |
| `default_server` + `return 444` | 未匹配 `server_name` 的請求直接斷線，避免被當成任意 Host 的跳板 |

`example.local.com.conf.example`：

| 設定 | 作用 |
|---|---|
| `ssl_protocols TLSv1.2 TLSv1.3` | 停用 TLS 1.0 / 1.1 |
| `ssl_ciphers`（ECDHE + AEAD） | 只保留具前向保密性的套件 |
| `ssl_session_tickets off` | 避免 session ticket 金鑰輪替不足削弱前向保密性 |
| `http2 on` | 啟用 HTTP/2 |
| `X-Content-Type-Options: nosniff` | 阻止瀏覽器猜測 MIME 型別 |
| `Referrer-Policy` | 跨站導覽時不外洩完整路徑 |
| `client_max_body_size 20m` | 限制請求主體大小 |

**HSTS 預設為註解狀態。** 送出後瀏覽器會在 `max-age` 期間強制該網域走
HTTPS，之後想在同網域跑純 HTTP 服務會連不上，需手動清除瀏覽器的 HSTS
紀錄。僅在確定該網域永遠使用 HTTPS 時才解除註解。

## 注意事項

- `nginx/certs/` 內的憑證與私鑰**不應納入版控**，`.gitignore` 已排除
- `nginx/conf.d/*.conf` 同樣已排除，避免真實網域與內部位址外流
- 本設定為本機開發用途。若要用於對外環境，至少需改用正式憑證、啟用 HSTS、
  加上速率限制與存取日誌保留策略，並重新檢視 cipher suite 是否符合當時的建議值
