
本文档介绍如何通过 API 批量创建下载任务。

## 目录

- [认证方式](#认证方式)
- [API 端点](#api-端点)
- [请求参数](#请求参数)
- [示例](#示例)
  - [cURL](#curl)
  - [Python](#python)
  - [JavaScript](#javascript)
- [批量创建示例](#批量创建示例)
- [常见问题](#常见问题)

---

## 认证方式

所有 API 需要通过 `auth_token` Cookie 进行认证。

### 登录获取 Cookie

```bash
curl -c cookies.txt -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"your_password"}'
```

> **注意**：首次登录会创建默认管理员用户 `admin/admin123`

---

## API 端点

| 方法 | 路径 | 说明 |
|-----|------|------|
| POST | `/api/tasks` | 创建下载任务 |
| GET | `/api/tasks` | 获取任务列表 |
| GET | `/api/tasks/:id` | 获取任务详情 |
| DELETE | `/api/tasks/:id` | 删除任务 |
| GET | `/api/tasks/:id/log` | 获取任务日志 |

---

## 请求参数

### 创建任务

```json
{
  "url": "https://example.com/video.m3u8",
  "output_name": "video",
  "thread_count": 32,
  "retry_count": 15,
  "headers": "Cookie: xxx; User-Agent: xxx",
  "base_url": "https://example.com/",
  "del_after_done": true,
  "binary_merge": false,
  "auto_select": true,
  "key": "KID:KEY 或直接 KEY",
  "decryption_engine": "MP4DECRYPT",
  "custom_args": "--log-level DEBUG",
  "custom_proxy": "http://127.0.0.1:7890"
}
```

### 参数说明

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|-----|------|-----|-------|------|
| `url` | string | 是 | - | m3u8 视频链接 |
| `output_name` | string | 是 | - | 输出文件名（不含扩展名） |
| `thread_count` | int | 否 | 32 | 下载线程数（1-128） |
| `retry_count` | int | 否 | 15 | 重试次数（0-100） |
| `headers` | string | 否 | - | 请求头，多个用 `;` 分隔 |
| `base_url` | string | 否 | - | 基础 URL，用于补全相对路径 |
| `del_after_done` | bool | 否 | true | 下载完成后删除临时文件 |
| `binary_merge` | bool | 否 | false | 启用二进制合并（更快） |
| `auto_select` | bool | 否 | false | 自动选择最佳轨道 |
| `key` | string | 否 | - | 解密密钥，格式：`KID:KEY` 或直接 `KEY` |
| `decryption_engine` | string | 否 | MP4DECRYPT | 解密引擎 |
| `custom_args` | string | 否 | - | 其他命令行参数 |
| `custom_proxy` | string | 否 | - | 代理地址 |

### 解密引擎

- `MP4DECRYPT` - 默认，推荐
- `FFMPEG`
- `SHAKA_PACKAGER`

---

## 示例

### cURL

```bash
# 1. 登录获取 cookie
curl -c cookies.txt -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin123"}'

# 2. 创建任务
curl -b cookies.txt -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/video.m3u8",
    "output_name": "my_video",
    "thread_count": 32,
    "auto_select": true
  }'
```

### Python

```python
import requests

BASE_URL = "http://localhost:8080"

def login(username, password):
    """登录获取 cookie"""
    resp = requests.post(f"{BASE_URL}/api/auth/login",
        json={"username": username, "password": password})
    resp.raise_for_status()
    return resp.cookies

def create_task(cookies, url, output_name, **kwargs):
    """创建下载任务"""
    data = {
        "url": url,
        "output_name": output_name,
        "thread_count": 32,
        "retry_count": 15,
        "del_after_done": True,
        "binary_merge": False,
        "auto_select": False,
        **kwargs
    }
    resp = requests.post(f"{BASE_URL}/api/tasks",
        json=data, cookies=cookies)
    resp.raise_for_status()
    return resp.json()

if __name__ == "__main__":
    # 登录
    cookies = login("admin", "admin123")

    # 创建任务
    task = create_task(cookies,
        url="https://example.com/video.m3u8",
        output_name="my_video",
        auto_select=True)
    print(f"任务已创建: {task}")
```

### JavaScript

```javascript
const BASE_URL = 'http://localhost:8080';
const cookies = new Map();

async function login(username, password) {
  const res = await fetch(`${BASE_URL}/api/auth/login`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ username, password })
  });
  // cookies 会自动保存
}

async function createTask(url, outputName, options = {}) {
  const res = await fetch(`${BASE_URL}/api/tasks`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    credentials: 'include',  // 携带 cookie
    body: JSON.stringify({
      url,
      output_name: outputName,
      thread_count: 32,
      ...options
    })
  });
  return res.json();
}

// 使用
await login('admin', 'admin123');
const task = await createTask(
  'https://example.com/video.m3u8',
  'my_video',
  { auto_select: true }
);
console.log('任务已创建:', task);
```

---

## 批量创建示例

### cURL 批量创建

```bash
#!/bin/bash
# batch_create.sh

BASE_URL="http://localhost:8080"
USERNAME="admin"
PASSWORD="admin123"

# 登录
curl -c cookies.txt -X POST "${BASE_URL}/api/auth/login" \
  -H "Content-Type: application/json" \
  -d "{\"username\":\"${USERNAME}\",\"password\":\"${PASSWORD}\"}"

# 视频列表
VIDEOS=(
  "https://example.com/video1.m3u8"
  "https://example.com/video2.m3u8"
  "https://example.com/video3.m3u8"
)

# 批量创建
for url in "${VIDEOS[@]}"; do
  filename=$(echo "$url" | sed 's/.*\/\([^\/]*\)\.m3u8/\1/')
  curl -b cookies.txt -X POST "${BASE_URL}/api/tasks" \
    -H "Content-Type: application/json" \
    -d "{
      \"url\": \"${url}\",
      \"output_name\": \"${filename}\",
      \"auto_select\": true
    }"
  echo ""
done

rm -f cookies.txt
```

### Python 批量创建

```python
import requests

BASE_URL = "http://localhost:8080"

def batch_create_tasks(username, password, tasks):
    """
    批量创建任务

    Args:
        username: 用户名
        password: 密码
        tasks: 任务列表，每项包含 url 和 output_name
    """
    # 登录获取 session
    session = requests.Session()
    session.post(f"{BASE_URL}/api/auth/login",
        json={"username": username, "password": password})

    results = []
    for task in tasks:
        resp = session.post(f"{BASE_URL}/api/tasks", json={
            "url": task["url"],
            "output_name": task["output_name"],
            "thread_count": task.get("thread_count", 32),
            "auto_select": task.get("auto_select", True),
            "del_after_done": task.get("del_after_done", True),
        })
        results.append({
            "url": task["url"],
            "status": "success" if resp.status_code == 200 else "failed",
            "response": resp.json() if resp.status_code == 200 else resp.text
        })

    return results

if __name__ == "__main__":
    videos = [
        {"url": "https://example.com/video1.m3u8", "output_name": "video1"},
        {"url": "https://example.com/video2.m3u8", "output_name": "video2"},
        {"url": "https://example.com/video3.m3u8", "output_name": "video3"},
    ]

    results = batch_create_tasks("admin", "admin123", videos)
    for r in results:
        print(f"{r['url']}: {r['status']}")
```

### Shell 脚本（带配置文件）

```bash
#!/bin/bash
# create_tasks.sh

BASE_URL="${API_URL:-http://localhost:8080}"
COOKIES="cookies.txt"

# 读取配置文件
CONFIG_FILE="${1:-tasks.txt}"
[ -f "$CONFIG_FILE" ] || { echo "Usage: $0 [config_file]"; exit 1; }

# 登录
echo "登录中..."
curl -s -c "$COOKIES" -X POST "${BASE_URL}/api/auth/login" \
  -H "Content-Type: application/json" \
  -d "{\"username\":\"${USERNAME:-admin}\",\"password\":\"${PASSWORD:-admin123}\"}"

# 读取任务并创建
echo "创建任务..."
while IFS= read -r line || [ -n "$line" ]; do
  [ -z "$line" ] && continue
  [ "${line:0:1}" = "#" ] && continue

  url=$(echo "$line" | awk '{print $1}')
  name=$(echo "$line" | awk '{print $2}')

  [ -z "$url" ] && continue
  [ -z "$name" ] && name=$(echo "$url" | grep -oP '(?<=/)[\w-]+\.m3u8' | sed 's/\.m3u8//')

  echo -n "创建任务 ($name)... "
  resp=$(curl -s -b "$COOKIES" -X POST "${BASE_URL}/api/tasks" \
    -H "Content-Type: application/json" \
    -d "{\"url\":\"${url}\",\"output_name\":\"${name}\",\"auto_select\":true}")

  if echo "$resp" | grep -q '"id"'; then
    echo "成功"
  else
    echo "失败: $resp"
  fi
done < "$CONFIG_FILE"

rm -f "$COOKIES"
```

**配置文件格式 `tasks.txt`：**

```text
# URL 输出文件名
https://example.com/video1.m3u8 video1
https://example.com/video2.m3u8 video2
https://example.com/video3.m3u8 video3
```

---

## 常见问题

### Q: 返回 401 未授权？

A: 需要先登录获取 cookie，确保请求时携带了 `auth_token` cookie。

### Q: 同一个用户多次登录会怎样？

A: 每次登录都会更新 cookie，建议使用同一个 cookie 批量操作。

### Q: 如何查看任务状态？

A: 调用 `GET /api/tasks` 查看所有任务，或 `GET /api/tasks/:id` 查看单个任务。

### Q: 如何获取日志？

A: 调用 `GET /api/tasks/:id/log` 获取任务下载日志。

### Q: 代理设置不生效？

A: 确保 `custom_proxy` 格式正确，如 `http://127.0.0.1:7890`。

### Q: 如何实现并发创建？

A: 使用 Python `concurrent.futures` 或 JavaScript `Promise.all`。

```python
from concurrent.futures import ThreadPoolExecutor

def create_one(task):
    return create_task(cookies, task['url'], task['output_name'])

with ThreadPoolExecutor(max_workers=5) as executor:
    results = list(executor.map(create_one, tasks))
```

---

## 相关文档

- [项目 README](../README.md)
- [部署指南](部署指南.md)
- [常见问题](FAQ.md)