## 部署到服务器

前提：服务器上已装好 Python 3.10+、Node.js 18+ 和 Nginx。

**1. 拉取代码**

```bash
cd ~/zero-to-tech
git pull
```

**2. 前端：装依赖、写配置、构建**

```bash
npm install
cp .env.example .env.production   # 按下面「配置说明」填好（线上留空）
npm run build                     # 产物进 out/，由 Nginx 提供服务
```

**3. 后端：建环境、装依赖、写配置**

```bash
cd backend
python3 -m venv --prompt=zero-to-tech .venv   # 首次部署才需要
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env              # 按下面「配置说明」填好
```

**4. 后端：委托给 systemd**（首次部署才需要）

新建 `/etc/systemd/system/zero-backend.service`：

```ini
[Unit]
Description=zero-to-tech backend

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/zero-to-tech/backend
ExecStart=/home/ubuntu/zero-to-tech/backend/.venv/bin/fastapi run --host 127.0.0.1
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl start zero-backend     # 启动
sudo systemctl enable zero-backend    # 开机自启
sudo systemctl status zero-backend    # 看到 active (running) 就对了
```

**5. Nginx：静态文件 ＋ `/api/` 反向代理**（首次部署才需要）

编辑 `/etc/nginx/sites-enabled/default`：

```nginx
server {
    listen 80 default_server;
    server_name _;

    root /home/ubuntu/zero-to-tech/out;
    index index.html;

    location / {
        try_files $uri $uri.html $uri/ =404;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:8000;     # 末尾不要加斜杠

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx

```
**6. 域名与 HTTPS**（首次部署才需要）

1. 在域名控制台加两条 A 记录：主机记录分别填 `@` 和 `www`，记录值都填服务器 IP（服务器在中国大陆的，要先完成 ICP 备案）
2. 给网站单独建一份以域名命名的配置，`default` 只留作兜底：

   ```bash
   sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/example.com
   sudo vim /etc/nginx/sites-available/example.com
   sudo vim /etc/nginx/sites-available/default
   sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
   sudo nginx -t && sudo systemctl reload nginx
   ```

   - `example.com`：两行 `listen` 去掉 `default_server`，`server_name _;` 改成 `server_name example.com www.example.com;`，再加一行 `access_log /var/log/nginx/example.com.access.log;`
   - `default`：整个换成兜底块——`listen 80 default_server;`、`listen [::]:80 default_server;`、`server_name _;`、`return 404;`

3. 安装 certbot，签发证书（两个域名都要选上，直接回车即全选）：

   ```bash
   sudo snap install --classic certbot
   sudo ln -s /snap/bin/certbot /usr/bin/certbot
   sudo certbot --nginx
   sudo certbot renew --dry-run      # 彩排一次续期，跑通就不用管了
   ```

**7. 安全组 / 防火墙**

只放行 **22（SSH）**、**80（HTTP）** 和 **443（HTTPS）**。**8000 不要放行**——后端只监听 `127.0.0.1`，由 Nginx 转发进去。


**8. 验证**

```bash
curl localhost/api/profile        # 服务器本机，注意不带端口
```

浏览器访问 `http://bebajiju.cn`，地址栏不再标"不安全"；再敲 `http://` 开头的，应该自动跳到 `https://`。做一次分析、看一眼历史记录。

## 日常发布

```bash
cd ~/zero-to-tech
git pull

npm run build                          # 前端改了才需要
sudo systemctl restart zero-backend    # 后端改了才需要
```

## 常用运维命令

```bash
sudo systemctl status zero-backend     # 看状态
sudo systemctl restart zero-backend    # 重启
sudo systemctl stop zero-backend       # 停掉
journalctl -u zero-backend -f          # 实时看日志（Ctrl+C 退出）
journalctl -u zero-backend -n 50       # 看最后 50 行

sudo nginx -t                          # 改完 Nginx 配置先验语法
sudo systemctl reload nginx            # 再让它重读
```
# 文字实验室

零到全栈课程的贯穿项目。输入一段中文，查看情绪分和全文拼音。分析记录存入数据库，每个访客可以查看自己的历史。

## 技术栈

- 前端用 Next.js（静态导出）和 React
- 后端用 FastAPI 和 Uvicorn
- 文本分析用 snownlp 和 pypinyin
- 数据存储用 PostgreSQL 16，线上由 Nginx 提供静态文件并转发 API 请求

## 项目结构

| 路径 | 内容 |
| --- | --- |
| `app/`、`components/` | 页面和 React 组件 |
| `css/`、`public/` | 样式和静态资源 |
| `backend/main.py` | 分析和历史记录 API |
| `backend/storage.py` | 数据库连接、建表和读写 |
| `backend/requirements.txt` | 后端依赖 |

## 准备环境和配置

需要 Node.js 18.18+、Python 3.10+ 和 PostgreSQL 16。先启动 PostgreSQL，用管理员身份创建项目用户和数据库。

```sql
CREATE USER textlab_backend;
CREATE DATABASE textlab OWNER textlab_backend;
```

在同一个 `psql` 会话里用 `\password textlab_backend` 设置密码。首次启动后端时会自动创建历史记录表和索引。

参考项目里的 `.env.example` 和 `backend/.env.example` 准备配置文件。

| 配置 | 本地 | 线上 |
| --- | --- | --- |
| 前端 `NEXT_PUBLIC_API_BASE_URL` | 在 `.env.local` 填 `http://localhost:8000` | 在 `.env.production` 留空，前端用相对路径访问 `/api/` |
| 后端 `ALLOWED_ORIGINS` | `http://localhost:3000` | 站点地址，例如 `https://example.com` |
| 后端 `DATABASE_URL` | 本地数据库的连接串 | 服务器数据库的连接串 |

后端两项都写在 `backend/.env`。连接串形如 `postgresql://textlab_backend:PASSWORD@localhost:5432/textlab`，把 `PASSWORD` 换成对应环境的密码。真实密码只放在各自环境的 `.env` 里。

## 本地运行

在项目根目录打开两个终端。第一个终端用来启动后端，先按系统创建并激活虚拟环境。已有 `.venv` 时，直接激活即可。

**macOS / Ubuntu**

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
```

**Windows（PowerShell）**

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

激活后，安装依赖并启动后端。三个系统的写法一样。

```bash
pip install -r requirements.txt
fastapi dev                     # http://localhost:8000
```

在另一个终端从项目根目录启动前端。

```bash
npm install
npm run dev                     # http://localhost:3000
```

## 部署到服务器

服务器另需安装 Nginx。准备好 PostgreSQL 和线上配置后，按下面的顺序部署。

1. **前端**。在项目根目录运行 `npm install` 和 `npm run build`，构建产物在 `out/`。
2. **后端**。在 `backend` 创建并激活虚拟环境，执行 `pip install -r requirements.txt`。将下面的配置保存为 `/etc/systemd/system/zero-backend.service`，按实际部署账号和目录修改。

   ```ini
   [Service]
   User=ubuntu
   WorkingDirectory=/home/ubuntu/zero-to-tech/backend
   ExecStart=/home/ubuntu/zero-to-tech/backend/.venv/bin/fastapi run --host 127.0.0.1
   Restart=always

   [Install]
   WantedBy=multi-user.target
   ```

   运行 `sudo systemctl daemon-reload` 和 `sudo systemctl enable --now zero-backend`。

3. **Nginx**。网站根目录指向项目的 `out/`，页面路由用 `try_files $uri $uri.html $uri/ =404;`，在 `/api/` 的配置里用 `proxy_pass http://127.0.0.1:8000;`。预留给后端和数据库的 8000 和 5432 都留在本机。
