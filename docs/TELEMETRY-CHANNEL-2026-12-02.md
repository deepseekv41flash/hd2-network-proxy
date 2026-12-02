# 遥测通道 `testament.api.wwsga.me/{uuid}/telemetry` — 实测解剖

> build `26568081` / 客户端 `helldivers2.exe 1.8.47139.0` / 测试号实机，2026-12-02。
> 本文只记录**线上明文可观测**的东西：请求头、请求体、字段语义、以及几个会骗人的字段名。
>
> 与 [hd2-datamined](https://github.com/deepseekv41flash/hd2-datamined)（离线数据表逆向）的分工：
> 这条属于**网络层**，和 `Status` 改写是同一类工作，只是目标换成了「客户端往外报什么」。

---

## 0. 结论速览

| 结论 | 证据等级 |
|---|---|
| 客户端把**行为事件**批量 POST 到 `testament.api.wwsga.me/{uuid}/telemetry`，**不是** `api.live.prod.thehelldiversgame.com` | ✅ 实测 |
| 请求体是**明文 JSON**（`Content-Length` 与 body 字符数**精确相等** ⇒ 应用层无额外压缩/加密） | ✅ 实测 |
| 批量上报：一个请求里 `count` 个 `events`，实测 `count: 2` | ✅ 实测 |
| `header` 固定 15 个字段，**每个事件都重复带一份** | ✅ 实测 |
| `user_id` 有**三处独立印证**（见 §5） | ✅ 实测 |
| `psn_account` **不是** PSN 账号，是平台显示名 | ✅ 实测（踩过） |
| 判断"是否绑定 PSN"要看 **`np_account_id`**（未绑定 = `""`） | ✅ 实测（踩过） |
| `session_id` **不是**时间戳，语义未解 | ✅ 实测 + 反证 |
| 上报告的是**UI 导航/菜单进入**这类事件，不含装备/进度/背包 | ✅ 实测（样本内） |

---

## 1. 端点与请求头（逐行实测）

```http
POST /{uuid}/telemetry HTTP/1.1
Host: testament.api.wwsga.me
Content-Type: application/json
X-WWS-SCHEMA-ID: v1.0
User-Agent: Stingray WIN64 : stingray:47139 65ced4e456ae7032d4cd36088a367dbcf93994b1
Authorization: <uuid-A>:<uuid-B>
Content-Length: 999
```

要点：

- **`Host` 是独立主机** `testament.api.wwsga.me`，跟 `api.live.prod.thehelldiversgame.com`
  完全不是一台。任何只 mock 了后者的自建服 / 离线环境，这条流量会**照样打到外网**。
- 路径第一段 `{uuid}` 是**每次会话一个 UUID**，不是账号 id。
- `X-WWS-SCHEMA-ID: v1.0` —— 引擎侧（WWS = Wwise? 实为 Stingray 的遥测 schema 标记）的 schema 版本。
- `User-Agent` 里的 `stingray:47139` 与 `helldivers2.exe` 文件版本 `1.8.47139.0` 的 **47139 对齐**，
  后面那串 40 位 hex 是引擎构建指纹（**未验证**它是否等于某个已知 build id）。
- `Content-Length: 999` 与正文 **999 个字符**逐字相等 ⇒ **发送态就是 JSON 明文**，
  没有被 LZ4/zstd/自定义加密再包一层。这是"能不能用本仓 MITM 骨架抓"的判据。
- **`Authorization` 的具体值不在此公开**（它是一次会话的凭证，形态为 `uuid:uuid`，冒号分隔）。字段形态本身是实测。

### build 标识有三个，别混

| 标识 | 值 | 出处 |
|---|---|---|
| depot / Steam build | `26568081` | 数据表研究用 |
| 可执行文件版本 | `1.8.47139.0` | `helldivers2.exe` 文件版本；UA 里的 `47139` 与之对齐 |
| 遥测 `build_version` 字段 | `"19543"` | 请求体 header |

三者互不相等。**拿 `build_version` 去对 Steam build id 会失败。**

---

## 2. 请求体（实测原文）

```json
{
 "count": 2,
 "events": [
  {
   "header": {
    "user_id": "13887067702231565058",
    "psn_account": "CAS MONSTER",
    "title_id": "553850",
    "session_id": "1775082719",
    "platform": "Steam",
    "platform_user_id": "steam:76561199881579811",
    "device_type": "PC",
    "build_version": "19543",
    "environment": "np",
    "sub_environment": "",
    "client_timezone": 480,
    "machine_id": "<已隐去>",
    "client_timestamp": 1796200478,
    "war_id": 801,
    "np_account_id": ""
   },
   "data": {
    "event_type": "AssignmentsEnter",
    "location": "ain",
    "presonal_order_ids": ["58ecd9e7"],
    "major_order_ids": ["91cdb6aa"]
   }
  },
  {
   "header": { "...同上，逐字段完全相同..." },
   "data": { "event_type": "MenuEnter", "name": "Main" }
  }
 ]
}
```

> 样例取自一个**一次性测试号**；`machine_id`（硬件标识）与 `Authorization` 值隐去，其余照实录。
> `presonal_order_ids` 的拼写错误（应为 `personal_`）**是服务端/客户端 schema 里本来就有的**，
> 不是本文笔误——这反过来证明我们看到的是线上真实字段名。

---

## 3. `header` 15 字段逐条

| # | 字段 | 实测值形态 | 含义 | 证据 |
|---|---|---|---|---|
| 1 | `user_id` | 20 位十进制字符串 | **HD2 账号 id**，等于设置文件名前缀的十六进制还原（§5） | ✅ 三处印证 |
| 2 | `psn_account` | 字符串 | **平台显示名**。未绑 PSN 时回退成 Steam PersonaName | ✅ 踩过，见 §4 |
| 3 | `np_account_id` | 字符串 / `""` | **PSN 绑定判据**。未绑定 = 空串 | ✅ 踩过，见 §4 |
| 4 | `title_id` | `"553850"` | Steam AppID | ✅ |
| 5 | `session_id` | 10 位十进制字符串 | **语义未解**。不是登录 sessionId（那是 UUID），也**不是**时间戳（见 §4） | ⚠ 未解 |
| 6 | `platform` | `"Steam"` | 平台枚举 | ✅ |
| 7 | `platform_user_id` | `"steam:76561199881579811"` | 平台前缀 + SteamID64 | ✅ |
| 8 | `device_type` | `"PC"` | 设备类型枚举 | ✅ |
| 9 | `build_version` | `"19543"` | 客户端内部 build 号（≠ depot id，≠ exe 版本） | ✅ |
| 10 | `environment` | `"np"` | 环境枚举 | ⚠ 取值 `np` 含义未解 |
| 11 | `sub_environment` | `""` | 子环境，实测为空 | ⚠ |
| 12 | `client_timezone` | `480` | 时区偏移**分钟数** ⇒ UTC+8 | ✅ 480/60 = 8 |
| 13 | `machine_id` | UUID 形态字符串 | 硬件/安装标识，跨会话稳定 | ✅（值隐去） |
| 14 | `client_timestamp` | `1796200478` | **真 unix 时间戳** ⇒ 2026-12-02 08:34:38 UTC / 16:34:38 +08 | ✅ |
| 15 | `war_id` | `801` | 战争编号，与 `WarSeason/801` 一致 | ✅ |

**结构性观察**：`header` 是**每事件重复**的，不是请求级公共头。两个事件同批时，两份 header
逐字段完全相同（除 `client_timestamp` 若跨秒会不同）。

---

## 4. 三个"字段名骗人"的坑（都踩过）

### 4.1 `psn_account` 不是 PSN 账号

未绑定 PSN 的测试号上，`psn_account` 的值是 **Steam PersonaName 的逐字符拷贝**
（`CAS MONSTER`，与 `loginusers.vdf` 里 `PersonaName` 完全相同），另外还等于
`user_settings.config` 里的相关项。

⇒ **不能用它判断绑定状态**。写自建服时若拿它当"PSN 名"索引，会把 Steam 昵称当 PSN 名存库。

### 4.2 绑定判据是 `np_account_id`

同一测试号：`np_account_id: ""`（空串）= 未绑定。**这才是判据。**

### 4.3 `session_id` 不是时间戳

`1775082719` 若按 unix 秒解读是 **2026-04-01 22:31:59 UTC**——早于本次会话约 8 个月，
和任何观测到的时间都对不上。而登录 sessionId 是 UUID（形如
`01a23554-…`，见本仓其他抓包）。⇒ `session_id` 是**第三个东西**，语义至今未解，**别猜**。

---

## 5. `user_id` 的三处独立印证

```
user_id  13887067702231565058
   = 0xC0B8C67F93500302
   = 小写十六进制 c0b8c67f93500302
   ⇔  %APPDATA%\Arrowhead\Helldivers2\saves\c0b8c67f93500302_user_settings.config   （文件名前缀）
   ⇔  服务端 Pes/GetMessages 响应里的 accountId
```

三处来源彼此独立（本地设置文件名 / 上行遥测体 / 下行接口响应），值完全相同。

⇒ **设置文件名的 16 位十六进制前缀就是 `user_id` 的十六进制形式，不是哈希。**
（我们一开始把它当哈希反查，走了弯路。）

---

## 6. 同一个字段名，两个不同域：`accountId`

| 接口 | `accountId` 实际是 |
|---|---|
| `Pes/GetMessages` | HD2 的 20 位账号 id（与 `user_id` 同域） |
| `Pes/GetMotd` | **SteamID64** |

⇒ 对表时**必须按接口分别建映射**，不能全局把 `accountId` 当一个东西。

---

## 7. 为什么这条归本仓（而不是 datamined）

- 它是**在线链路**：一次 HTTPS 上行请求，涉及主机、路径、鉴权、schema 版本。
- 它的分析手段与本仓一致：抓包 → 拆字段 → 对表 → 三态判定。
- 它跟 `.dl_bin` 数据表**没有关系**：body 里一个数据表 id 都没有。

---

## 8. 对自建服 / 离线 mock 的意义

1. **必须把 `testament.api.wwsga.me` 一起处理**。只拦
   `api.live.prod.thehelldiversgame.com` 的话，遥测照常出网——而它带的是
   `user_id` / `machine_id` / `platform_user_id` 这种稳定标识。
2. 既然是明文 JSON，**用本仓既有的 hosts + 自签 CA 骨架再加一条 SAN 就能观测**
   （追加域名到 hosts，重签证书时把 `testament.api.wwsga.me` 写进 SAN）。不需要任何特殊权限。
3. **响应侧**未测：不知道服务端返回什么、客户端是否校验。别假定它是 fire-and-forget。

---

## 9. 未解项（明确列出，避免后人重复猜）

| 项 | 状态 |
|---|---|
| `session_id` 语义 | ❌ 不是时间戳、不是登录 UUID。来源未知 |
| `environment: "np"` 含义 | ❌ 未解（`np` 可能是 `non-production`？**纯猜测，未验证**） |
| `sub_environment` 何时非空 | ❌ 未观测到非空值 |
| 服务端响应体 / 是否校验 | ❌ 未测 |
| `event_type` 全集 | ❌ 样本内只见到 `AssignmentsEnter`、`MenuEnter`。**不打算穷举**——它是可变枚举，没有终点 |
| UA 里 40 位 hex 的构成 | ❌ 未验证是否等于某已知 build 指纹 |
| 上报频率 / 批量上限 | ❌ 只知道会攒批（`count: 2`），上限未知 |

---

## 10. 复现步骤（纯用户态）

```powershell
# 1) 把遥测主机的地址解析到本机（与本仓既有的 api.live.prod 条目并列）
#    127.0.0.1  testament.api.wwsga.me
# 2) 自签 CA 重签时，把 testament.api.wwsga.me 写进 SAN；客户端信任该 CA
# 3) 代理里加一条规则：POST */telemetry → 打印 method / path / 全部 header / 原始 body
# 4) 起游戏，进一次「任务/指令」页再回主菜单（实测这两个动作刚好凑出 count: 2）
# 5) 核对判据：Content-Length == body 字符数 ⇒ 明文，可直接 json.loads
```

**判据**（缺一条就不算抓到发送态）：
- `Host` 命中 `testament.api.wwsga.me`
- `X-WWS-SCHEMA-ID` 存在
- `Content-Length` 与 body 字符数**相等**
- body 能 `json.loads` 且含 `count` + `events[].header` 的 15 键

---

## 11. 一句话给未来的自己

> 这个通道的价值不在"能改什么"（响应侧还没测），而在于：
> **它是客户端主动外报的、带稳定硬件与账号标识的明文 JSON，而且走的是和游戏主 API 完全不同的主机。**
> 搭离线环境时漏掉它，等于把 `user_id` / `machine_id` 直接送出去。
