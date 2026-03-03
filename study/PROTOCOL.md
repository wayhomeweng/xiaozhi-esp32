# xiaozhi-esp32 与服务端全部交互接口

本文档整理了 xiaozhi-esp32 设备与云端服务器之间的所有交互接口，包括 HTTP 接口、WebSocket 协议、MQTT+UDP 协议，以及设备本地 HTTP 服务。

---

## 一、HTTP 接口（设备 → 云端服务器）

### 1.1 OTA 版本检查

```
POST {OTA_URL}
```

**请求 Headers：**

| Header | 值 | 说明 |
|--------|---|------|
| `Device-Id` | `00:11:22:33:44:55` | MAC 地址 |
| `Client-Id` | `xxxxxxxx-xxxx-...` | 设备 UUID |
| `Activation-Version` | `"1"` 或 `"2"` | 有序列号时为 2 |
| `Serial-Number` | 32 字节 | 可选，eFuse 序列号 |
| `User-Agent` | `{BOARD}/{version}` | 如 `esp32-s3-box/2.2.3` |
| `Accept-Language` | `zh-CN` / `en` | 当前语言 |
| `Content-Type` | `application/json` | |

**请求 Body：**

```json
{
  "version": 2,
  "language": "en",
  "flash_size": 4194304,
  "minimum_free_heap_size": "123456",
  "mac_address": "00:11:22:33:44:55",
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "chip_model_name": "esp32s3",
  "chip_info": {
    "model": 1,
    "cores": 2,
    "revision": 0,
    "features": 0
  },
  "application": {
    "name": "xiaozhi",
    "version": "2.2.3",
    "compile_time": "...",
    "idf_version": "5.4",
    "elf_sha256": "abcd..."
  },
  "partition_table": [
    {
      "label": "app",
      "type": 1,
      "subtype": 2,
      "address": 65536,
      "size": 1048576
    }
  ],
  "ota": {
    "label": "ota_0"
  },
  "display": {
    "monochrome": false,
    "width": 320,
    "height": 240
  },
  "board": {}
}
```

**响应 Body (200)：**

```json
{
  "firmware": {
    "version": "2.2.4",
    "url": "http://example.com/firmware.bin",
    "force": 0
  },
  "activation": {
    "message": "请输入激活码",
    "code": "ABC123",
    "challenge": "challenge_string",
    "timeout_ms": 30000
  },
  "mqtt": {
    "host": "mqtt.example.com",
    "port": 1883,
    "username": "user",
    "password": "pass",
    "topic": "..."
  },
  "websocket": {
    "host": "ws.example.com",
    "port": 8080,
    "path": "/ws",
    "token": "bearer_token"
  },
  "server_time": {
    "timestamp": 1704067200000,
    "timezone_offset": 480
  }
}
```

**响应字段说明：**

| 字段 | 说明 |
|------|------|
| `firmware.version` | 新固件版本号 |
| `firmware.url` | 固件下载 URL |
| `firmware.force` | 0/1，是否强制升级 |
| `activation.message` | 激活提示消息 |
| `activation.code` | 激活码 |
| `activation.challenge` | HMAC 验证挑战字符串 |
| `activation.timeout_ms` | 激活超时毫秒数 |
| `mqtt.*` | MQTT 连接配置，写入 NVS |
| `websocket.*` | WebSocket 连接配置，写入 NVS |
| `server_time.timestamp` | 服务端当前时间戳（毫秒） |
| `server_time.timezone_offset` | 时区偏移（分钟） |

---

### 1.2 设备激活

```
POST {OTA_URL}/activate
```

**请求 Headers：** 同 1.1

**请求 Body：**

```json
{
  "algorithm": "hmac-sha256",
  "serial_number": "32_byte_serial",
  "challenge": "server_challenge",
  "hmac": "hex_hmac_sha256"
}
```

**响应：** `200` 成功 / `202` 待激活

---

### 1.3 固件下载

```
GET {firmware.url}
```

**响应：** 二进制固件文件，`Content-Length` 标明大小

---

### 1.4 摄像头图片识别

```
POST {vision_url}
```

**请求 Headers：**

```
Device-Id: MAC地址
Client-Id: UUID
Authorization: Bearer {token}
Content-Type: multipart/form-data; boundary=----ESP32_CAMERA_BOUNDARY
```

**请求 Body（multipart）：**

```
------ESP32_CAMERA_BOUNDARY
Content-Disposition: form-data; name="question"

用户提问文字
------ESP32_CAMERA_BOUNDARY
Content-Disposition: form-data; name="file"; filename="camera.jpg"
Content-Type: image/jpeg

[JPEG 二进制数据]
------ESP32_CAMERA_BOUNDARY--
```

**响应：** JSON（图片分析结果）

---

### 1.5 屏幕截图上传

```
POST {upload_url}
```

**请求 Headers：**

```
Content-Type: multipart/form-data; boundary=----ESP32_SCREEN_SNAPSHOT_BOUNDARY
```

**请求 Body（multipart）：**

```
------ESP32_SCREEN_SNAPSHOT_BOUNDARY
Content-Disposition: form-data; name="file"; filename="screenshot.jpg"
Content-Type: image/jpeg

[JPEG 二进制数据]
------ESP32_SCREEN_SNAPSHOT_BOUNDARY--
```

**响应：** HTTP 200

---

### 1.6 预览图下载

```
GET {preview_image_url}
```

**响应：** 二进制图片数据

---

### 1.7 Assets 资源下载

```
GET {assets_download_url}
```

**响应：** 二进制资源分区数据

---

### 1.8 HTTP 接口汇总

| 接口 | 方法 | Content-Type | 认证方式 | Body 格式 |
|------|------|-------------|---------|----------|
| OTA 版本检查 | POST/GET | application/json | Headers | JSON |
| 设备激活 | POST | application/json | Headers | JSON |
| 固件下载 | GET | - | 无 | Binary |
| 摄像头图片识别 | POST | multipart/form-data | Bearer Token | Multipart |
| 屏幕截图上传 | POST | multipart/form-data | 无 | Multipart |
| 预览图下载 | GET | - | 无 | Binary |
| Assets 下载 | GET | - | 无 | Binary |

---

## 二、WebSocket 协议

### 2.1 连接握手

**WebSocket Upgrade 附加 Headers：**

```
Authorization: Bearer <token>
Protocol-Version: 1 | 2 | 3
Device-Id: <mac_address>
Client-Id: <uuid>
```

---

### 2.2 JSON 文本消息

#### 设备 → 服务端

| 类型 | state | 触发时机 | JSON 结构 |
|------|-------|---------|-----------|
| `hello` | - | 连接建立后 | `{"type":"hello","version":1,"transport":"websocket","features":{"mcp":true,"aec":false},"audio_params":{"format":"opus","sample_rate":16000,"channels":1,"frame_duration":60}}` |
| `listen` | `detect` | 唤醒词识别到 | `{"session_id":"xxx","type":"listen","state":"detect","text":"你好小智"}` |
| `listen` | `start` | 开始录音 | `{"session_id":"xxx","type":"listen","state":"start","mode":"auto\|manual\|realtime"}` |
| `listen` | `stop` | 停止录音 | `{"session_id":"xxx","type":"listen","state":"stop"}` |
| `abort` | - | 打断播放 | `{"session_id":"xxx","type":"abort","reason":"wake_word_detected"}` |
| `mcp` | - | MCP 工具响应 | `{"session_id":"xxx","type":"mcp","payload":{"jsonrpc":"2.0","id":1,"result":{"content":[{"type":"text","text":"true"}],"isError":false}}}` |

#### 服务端 → 设备

| 类型 | state | 触发时机 | JSON 结构 |
|------|-------|---------|-----------|
| `hello` | - | 握手确认 | `{"type":"hello","transport":"websocket","session_id":"xxx","audio_params":{"sample_rate":24000,"channels":1,"frame_duration":60}}` |
| `stt` | - | ASR 识别结果 | `{"session_id":"xxx","type":"stt","text":"用户说的话"}` |
| `llm` | - | 表情控制 | `{"session_id":"xxx","type":"llm","emotion":"happy","text":"😀"}` |
| `tts` | `start` | TTS 开始 | `{"session_id":"xxx","type":"tts","state":"start"}` |
| `tts` | `sentence_start` | 当前句子开始 | `{"session_id":"xxx","type":"tts","state":"sentence_start","text":"你好呀"}` |
| `tts` | `sentence_end` | 当前句子结束 | `{"session_id":"xxx","type":"tts","state":"sentence_end","text":"你好呀"}` |
| `tts` | `stop` | TTS 结束 | `{"session_id":"xxx","type":"tts","state":"stop"}` |
| `mcp` | - | MCP 工具调用 | `{"session_id":"xxx","type":"mcp","payload":{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.light.set_rgb","arguments":{"r":255,"g":0,"b":0}},"id":1}}` |
| `system` | - | 系统指令 | `{"session_id":"xxx","type":"system","command":"reboot"}` |
| `alert` | - | 警告通知 | `{"session_id":"xxx","type":"alert","status":"error","message":"网络异常","emotion":"sad"}` |
| `custom` | - | 自定义消息 | `{"session_id":"xxx","type":"custom","payload":{...}}` |

---

### 2.3 二进制音频帧

#### Version 1（默认）— 无头部

```
[Opus 音频裸数据]
```

#### Version 2 — 带时间戳（支持 AEC）

```
Offset  大小   字段            字节序
0       2     version         Big-endian (=2)
2       2     type            Big-endian (0=音频)
4       4     reserved        Big-endian
8       4     timestamp       Big-endian (毫秒)
12      4     payload_size    Big-endian
16      N     payload         Opus 数据
```

#### Version 3 — 精简头部

```
Offset  大小   字段            字节序
0       1     type            (0=音频)
1       1     reserved
2       2     payload_size    Big-endian
4       N     payload         Opus 数据
```

---

## 三、MQTT + UDP 协议

### 3.1 MQTT 控制通道（JSON 消息）

#### MQTT 连接参数

```yaml
endpoint: "host:port"      # 8883 (TLS)
client_id: "设备ID"
username: "用户名"
password: "密码"
keepalive: 240              # 秒
publish_topic: "设备发布主题"
```

#### 设备 → 服务端（通过 publish_topic）

| 类型 | 结构 | 说明 |
|------|------|------|
| `hello` | `{"type":"hello","version":3,"transport":"udp","features":{"mcp":true},"audio_params":{"format":"opus","sample_rate":16000,"channels":1,"frame_duration":60}}` | 请求音频通道 |
| `listen` | 同 WebSocket | 录音控制 |
| `abort` | 同 WebSocket | 打断 |
| `mcp` | 同 WebSocket | MCP 响应 |
| `goodbye` | `{"session_id":"xxx","type":"goodbye"}` | 关闭通道 |

#### 服务端 → 设备（通过 subscribe_topic）

| 类型 | 结构 | 说明 |
|------|------|------|
| `hello` | `{"type":"hello","transport":"udp","session_id":"xxx","audio_params":{...},"udp":{"server":"IP","port":8888,"key":"hex_aes_key","nonce":"hex_nonce"}}` | 返回 UDP 配置和 AES 密钥 |
| `goodbye` | `{"session_id":"xxx","type":"goodbye"}` | 终止会话 |
| 其他 | `stt / tts / llm / mcp / system / alert / custom` | 同 WebSocket，格式完全一致 |

---

### 3.2 UDP 加密音频通道

**双向传输，AES-128-CTR 加密。**

#### 数据包格式（16 字节头 + 加密载荷）

```
Offset  大小   字段            字节序        说明
0       1     type            -             固定 0x01
1       1     flags           -             保留，0x00
2       2     payload_len     Big-endian    加密载荷长度
4       4     ssrc            Big-endian    同步源标识
8       4     timestamp       Big-endian    音频时间戳(ms)
12      4     sequence        Big-endian    递增序列号
16      N     payload         -             AES-CTR 加密的 Opus 数据
```

#### AES-CTR 加密细节

```
算法：AES-128-CTR
密钥：服务端 hello 返回的 udp.key（hex → 16 字节二进制）
基础 Nonce：服务端 hello 返回的 udp.nonce（hex → 16 字节二进制）

每包 Nonce 构造（确保每包唯一）：
  nonce[0-1]   = 基础 nonce
  nonce[2-3]   = payload_len  (big-endian)
  nonce[4-7]   = 基础 nonce
  nonce[8-11]  = timestamp    (big-endian)
  nonce[12-15] = sequence     (big-endian)
```

#### 序列号校验

```
收到 sequence < remote_sequence    → 丢弃（旧包）
收到 sequence ≠ remote_sequence+1  → 警告但仍处理（乱序）
正常 sequence = remote_sequence+1  → 更新 remote_sequence
```

---

## 四、设备本地 HTTP 服务（WiFi 配网）

设备在 WiFi 配网模式下，通过 AP 热点启动本地 HTTP 服务，地址为 `http://192.168.4.1`。

由外部组件 [78/esp-wifi-connect](https://github.com/78/esp-wifi-connect) 提供。

### 4.1 WiFi 配置页

| 端点 | 方法 | 功能 |
|------|------|------|
| `/` | GET | 主配网页面（HTML） |
| `/scan` | GET | 扫描周围 WiFi，返回 JSON（SSID/信号强度/加密方式） |
| `/submit` | POST | 提交 WiFi SSID + 密码进行连接 |
| `/done.html` | GET | 配网完成页面 |
| `/exit` | POST | 退出配网模式（不重启） |

### 4.2 已保存网络管理

| 端点 | 方法 | 功能 |
|------|------|------|
| `/saved/list` | GET | 返回已保存的 SSID 列表（JSON） |
| `/saved/set_default` | GET | 设置默认 SSID（`?index=N`） |
| `/saved/delete` | GET | 删除已保存的 SSID（`?index=N`） |

### 4.3 高级设置

| 端点 | 方法 | 功能 |
|------|------|------|
| `/advanced/config` | GET | 获取当前高级设置（JSON） |
| `/advanced/submit` | POST | 保存高级设置 |

**高级设置可配置项：**

| 设置项 | 说明 | 存储位置 |
|--------|------|---------|
| OTA URL | 固件更新服务器地址 | NVS `wifi.ota_url` |
| 最大 WiFi 发射功率 | 0~20+ dBm | NVS |
| 记住 BSSID | 绑定特定路由器 AP | NVS |
| 休眠模式 | 省电开关（默认开启） | NVS |

### 4.4 捕获门户

注册约 10 个捕获门户检测端点（兼容 iOS/Android/Windows 自动弹出配网页），所有请求重定向到 `/`。

---

## 五、协议对比

| 特性 | WebSocket | MQTT+UDP |
|------|-----------|----------|
| 控制消息 | WebSocket Text 帧 | MQTT Topic 发布 |
| 音频传输 | WebSocket Binary 帧 | UDP 加密包 |
| 加密 | TLS（WSS） | MQTT TLS + UDP AES-CTR |
| 延迟 | 较低 | 音频极低（UDP） |
| JSON 消息格式 | **完全一致** | **完全一致** |
| 独有字段 | 二进制协议 v1/v2/v3 | `udp{server,port,key,nonce}` |
| 会话结束 | 连接断开 | `goodbye` 消息 |

两种协议的 **所有 JSON 消息类型和结构完全相同**，差异仅在传输层。

---

## 六、完整交互时序

```
┌──────────┐                                    ┌──────────┐
│  ESP32   │                                    │  Server  │
└────┬─────┘                                    └────┬─────┘
     │                                               │
     │  ═══════════ 1. OTA/配置阶段 (HTTP) ═══════════  │
     │  POST /ota/ (系统信息)                          │
     │ ──────────────────────────────────────────────> │
     │  200 {firmware, websocket/mqtt 配置, server_time}│
     │ <────────────────────────────────────────────── │
     │                                               │
     │  ══════ 2. 建立通信通道 (WebSocket/MQTT) ══════  │
     │  [WebSocket] Upgrade + Auth Headers            │
     │ ──────────────────────────────────────────────> │
     │                                               │
     │  hello {version, features, audio_params}       │
     │ ──────────────────────────────────────────────> │
     │  hello {session_id, audio_params, [udp config]} │
     │ <────────────────────────────────────────────── │
     │                                               │
     │  ═══════════ 3. 对话循环 ═══════════════════    │
     │                                               │
     │  listen {state:"detect", text:"你好小智"}       │
     │ ──────────────────────────────────────────────> │
     │  listen {state:"start", mode:"auto"}           │
     │ ──────────────────────────────────────────────> │
     │  [BINARY] Opus 音频帧 (持续)                    │
     │ ══════════════════════════════════════════════> │
     │                                               │
     │  stt {text:"今天天气怎么样"}                     │
     │ <────────────────────────────────────────────── │
     │  llm {emotion:"thinking"}                      │
     │ <────────────────────────────────────────────── │
     │                                               │
     │  tts {state:"start"}                           │
     │ <────────────────────────────────────────────── │
     │  tts {state:"sentence_start", text:"今天晴天"}  │
     │ <────────────────────────────────────────────── │
     │  [BINARY] Opus 音频帧 (TTS 语音)                │
     │ <══════════════════════════════════════════════ │
     │  llm {emotion:"happy"}                         │
     │ <────────────────────────────────────────────── │
     │  tts {state:"sentence_end", text:"今天晴天"}    │
     │ <────────────────────────────────────────────── │
     │  tts {state:"stop"}                            │
     │ <────────────────────────────────────────────── │
     │                                               │
     │  listen {state:"start", mode:"auto"} (自动继续) │
     │ ──────────────────────────────────────────────> │
     │                                               │
     │  ═══════════ 4. MCP 设备控制 ═══════════════    │
     │                                               │
     │  mcp {method:"tools/call", name:"self.light"}  │
     │ <────────────────────────────────────────────── │
     │  mcp {id:1, result:{content:[{text:"true"}]}}  │
     │ ──────────────────────────────────────────────> │
     │                                               │
     │  ═══════════ 5. 打断场景 ═══════════════════    │
     │                                               │
     │  abort {reason:"wake_word_detected"}           │
     │ ──────────────────────────────────────────────> │
     │  listen {state:"detect", text:"你好小智"}       │
     │ ──────────────────────────────────────────────> │
     │  (回到对话循环)                                 │
     │                                               │
```

---

## 七、地址配置

### 配置优先级（从高到低）

1. **OTA 服务端下发** — 自动覆盖写入 NVS
2. **WiFi 配网页高级设置** — 仅 OTA URL
3. **NVS 持久化存储** — Settings 类读写
4. **Kconfig 编译默认值** — 仅 OTA URL 有默认值

### 各地址的配置方式

| 地址 | NVS 命名空间.键 | Kconfig 默认值 | 配网页可改 | OTA 下发 |
|------|----------------|---------------|:---------:|:--------:|
| OTA URL | `wifi.ota_url` | `https://api.tenclass.net/xiaozhi/ota/` | ✅ | - |
| WebSocket URL | `websocket.url` | 无 | ❌ | ✅ |
| WebSocket Token | `websocket.token` | 无 | ❌ | ✅ |
| WebSocket 协议版本 | `websocket.version` | 无 | ❌ | ✅ |
| MQTT Endpoint | `mqtt.endpoint` | 无 | ❌ | ✅ |
| MQTT Client ID | `mqtt.client_id` | 无 | ❌ | ✅ |
| MQTT Username | `mqtt.username` | 无 | ❌ | ✅ |
| MQTT Password | `mqtt.password` | 无 | ❌ | ✅ |
| MQTT Publish Topic | `mqtt.publish_topic` | 无 | ❌ | ✅ |
| MQTT Keepalive | `mqtt.keepalive` | 240 (代码默认) | ❌ | ✅ |
| Assets 下载 URL | `assets.download_url` | 无 | ❌ | MCP 设置 |
| Vision URL | 运行时设置 | 无 | ❌ | MCP 设置 |

> **接入自建服务器只需修改 OTA URL 一个地址**，其余所有配置由 OTA 服务器统一下发。

---

## 八、全部网络接口汇总

```
xiaozhi-esp32 全部网络接口：

1. HTTP 客户端 → 云端服务器
   ├── OTA 版本检查       POST {OTA_URL}
   ├── 设备激活           POST {OTA_URL}/activate
   ├── 固件下载           GET  {firmware.url}
   ├── 摄像头图片识别      POST {vision_url}     (multipart)
   ├── 截图上传           POST {upload_url}      (multipart)
   ├── 预览图下载          GET  {preview_url}
   └── Assets 资源下载     GET  {assets_url}

2. WebSocket 客户端 → 云端服务器
   └── 双向 JSON + 二进制音频
       ├── 设备发送: hello / listen / abort / mcp
       └── 服务端发送: hello / stt / llm / tts / mcp / system / alert / custom

3. MQTT 客户端 → 云端 Broker
   └── 双向 JSON 控制消息
       ├── 设备发送: hello / listen / abort / mcp / goodbye
       └── 服务端发送: hello / stt / llm / tts / mcp / system / alert / goodbye

4. UDP 客户端 → 云端 UDP 服务
   └── AES-128-CTR 加密 Opus 音频（双向）

5. HTTP 服务端（设备本地，WiFi 配网模式）← 用户手机浏览器
   ├── /                    GET   WiFi 配网主页
   ├── /scan                GET   扫描 WiFi
   ├── /submit              POST  提交 WiFi 凭据
   ├── /done.html           GET   完成页
   ├── /exit                POST  退出配网
   ├── /saved/list          GET   已存 SSID 列表
   ├── /saved/set_default   GET   设置默认 SSID
   ├── /saved/delete        GET   删除已存 SSID
   ├── /advanced/config     GET   高级设置读取
   ├── /advanced/submit     POST  高级设置保存
   └── 捕获门户端点 (~10个)        自动弹出配网页
```
