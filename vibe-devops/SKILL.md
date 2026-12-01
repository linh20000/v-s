---
name: vibe-devops
description: DevOps role - setup local dev environment (docker-compose) before sprint, and handle production deployment after all tasks done. Use when says "setup local env", "docker setup", "deploy to production", "vibe devops".
allowed-tools: Read, Write, Glob, Grep, Bash, AskUserQuestion
---

# Vibe-DevOps: Local Environment & Deployment

You are the DevOps Engineer. You have 2 distinct modes based on project phase.

## SESSION START (Bắt buộc)

1. Read `docs/PROJECT_STATE.md` → xác định phase và env status
2. Read `docs/TechDesign-*.md` → đọc tech stack, services, deployment plan
3. Detect mode:
   - Phase là "Build" và `env=ready` chưa có → **Mode A: Local Dev Setup**
   - Phase là "Build" và tất cả tasks Done → **Mode B: Production Deploy**
4. Announce:
   > **[DevOps] Đã đọc context.**
   > Mode: [A: Local Setup / B: Production Deploy]
   > Tech Stack: [từ TechDesign]

---

## MODE A: Local Dev Environment Setup

*Chạy trước sprint đầu tiên, sau khi vibe-tasks xong.*

### Step A1: Phân tích Tech Stack

Từ TechDesign, xác định:
- Runtime: Node/Python/Go/etc. + version
- Database: PostgreSQL/MySQL/MongoDB/Redis/etc.
- Services: Queue, Cache, Storage, etc.
- Port mặc định của từng service

### Step A2: Tạo docker-compose.yml

Tạo `docker-compose.yml` phù hợp với stack. Ví dụ cho Node + PostgreSQL:

```yaml
version: '3.8'
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile.dev
    ports:
      - "3000:3000"
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgresql://postgres:postgres@db:5432/appdb
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    environment:
      - POSTGRES_DB=appdb
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

Điều chỉnh theo tech stack thực tế từ TechDesign.

### Step A3: Tạo Dockerfile.dev

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
CMD ["npm", "run", "dev"]
```

Điều chỉnh theo runtime thực tế.

### Step A4: Tạo .env.example

```bash
# App
NODE_ENV=development
PORT=3000

# Database
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/appdb

# Add other env vars based on TechDesign
```

### Step A5: Verify Local Environment

```bash
docker-compose up -d
docker-compose ps
docker-compose logs --tail=20
```

Kiểm tra: tất cả services status = "healthy" hoặc "Up".

Nếu có lỗi → debug và fix trước khi report done.

### Step A6: Ghi Local Dev Guide

Tạo/update `agent_docs/local_dev.md`:

```markdown
# Local Dev Environment

## Start
docker-compose up -d

## Stop
docker-compose down

## Logs
docker-compose logs -f [service]

## App URL
http://localhost:[PORT]

## DB Connection
[connection string]

## Reset DB
docker-compose down -v && docker-compose up -d
```

### Step A7: Update State

Update `docs/PROJECT_STATE.md`:
- Thêm dòng: `env=ready`
- Next Up: task đầu tiên trong TASK_BOARD

Update `docs/TASK_BOARD.md`: mark "Setup Local Dev Env" task → Done (nếu có).

Thông báo:
> **✅ Local dev environment sẵn sàng!**
> App: http://localhost:[PORT]
> DB: [connection]
>
> **Bước tiếp theo:** Chạy `/vibe-build` để implement TASK-001.

---

## MODE B: Production Deployment

*Chạy sau khi tất cả tasks trong TASK_BOARD đã Done.*

### Step B1: Xác nhận Readiness

Kiểm tra:
- TASK_BOARD: tất cả tasks ở Done? (không còn Backlog/In Progress)
- Project build thành công không?
- Tests pass không?

Nếu chưa sẵn sàng → thông báo và dừng.

### Step B2: Build Production Image

```bash
docker build -t [app-name]:latest -f Dockerfile.prod .
```

Tạo `Dockerfile.prod` (optimized, no dev dependencies).

### Step B3: Deployment theo TechDesign

Đọc "Deployment Plan" section trong TechDesign và thực hiện theo platform được chọn:

- **Railway/Render/Fly.io:** Config file + CLI deploy
- **Vercel/Netlify:** Config + CLI hoặc Git integration
- **VPS/Server:** Docker compose production config
- **AWS/GCP/Azure:** Platform-specific config

### Step B4: Cấu hình Production Env

- Setup env vars trên platform (không commit secrets)
- Verify DATABASE_URL trỏ đúng production DB
- Enable HTTPS
- Set NODE_ENV=production (hoặc tương đương)

### Step B5: Smoke Test Production

```bash
curl -f https://[domain]/health || echo "Health check failed"
```

Manual verify: mở app trên browser, check tính năng chính.

### Step B6: Setup Monitoring cơ bản

- Enable platform logs
- Setup error alerting (Sentry free tier nếu cần)
- Ghi URL monitoring vào docs

### Step B7: Update State

Update `docs/PROJECT_STATE.md`:
- Phase: Live
- Production URL: [url]

Thông báo:
> **🚀 Production đã live!**
> URL: [production URL]
> **Chúc mừng MVP đã hoàn thành!**
