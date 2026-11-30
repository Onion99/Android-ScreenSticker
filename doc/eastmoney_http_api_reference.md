# 东方财富公开 HTTP 接口调用开发文档

> **文档说明**：东方财富网未提供官方公开 API 文档，本文档整理的接口源自其网页端与移动端公开异步 HTTP 接口。文档中绝大多数接口已于 **2026-11-30** 完成实测验证，并标注了实测状态、参数陷阱、数值缩放倍率及已失效接口替代方案，供后端、量化及移动端开发人员参考。
>
> **合规与使用边界**：本组接口仅建议用于个人研究、学习与低频数据看板；若用于高并发服务、商业化产品或实盘交易，请采购具备正式数据授权的商业行情源或通过券商合规通道接入。

---

## 目录

1. [接口总览与实测可用性矩阵](#一-接口总览与实测可用性矩阵)
2. [公共规范与通用编码规则](#二-公共规范与通用编码规则)
3. [实时行情与盘口接口 (`push2`)](#三-实时行情与盘口接口-push2eastmoneycom)
4. [历史 K 线、分时走势与资金流向 (`push2his`)](#四-历史-k-线分时走势与资金流向-push2hiseastmoneycom)
5. [市场情绪与专题股池 (`push2ex`)](#五-市场情绪与专题股池-push2exeastmoneycom)
6. [数据中心通用报表 (`datacenter-web`)](#六-数据中心通用报表-datacenter-webeastmoneycom)
7. [公司公告、F10 资料、全局搜索与基金接口](#七-公司公告f10-资料全局搜索与基金接口)
8. [风控机制、常见错误排查与工程最佳实践](#八-风控机制常见错误排查与工程最佳实践)

---

## 一、 接口总览与实测可用性矩阵

状态标识：✅ 2026-11-30 实测 `HTTP 200` 正常返回业务数据 | ⚠️ 有条件限制或需特定参数/解压 | ❌ 已下线或配置已失效

| 业务域 | 域名 & 路径 | 用途说明 | 实测状态 |
| :--- | :--- | :--- | :---: |
| 全市场行情列表 | `push2.eastmoney.com/api/qt/clist/get` | 沪深京A股、板块、ETF、可转债列表及实时快照 | ✅ |
| 批量自选报价 | `push2.eastmoney.com/api/qt/ulist.np/get` | 指定多只 `secids` 批量获取实时报价 | ✅ |
| 个股实时详情 | `push2.eastmoney.com/api/qt/stock/get` | 单只个股/指数实时行情、市值、内外盘等 | ⚠️ *(盘口五档盘后为空)* |
| 逐笔成交明细 | `push2.eastmoney.com/api/qt/stock/details/get` | 最新交易日分时逐笔成交 Tick 明细 | ✅ |
| 实时流推送 (SSE) | `16.push2.eastmoney.com/api/qt/stock/details/sse` | 基于 SSE 的个股分时/逐笔长连接流 | ⚠️ *(需自动重连)* |
| 历史 K 线 | `push2his.eastmoney.com/api/qt/stock/kline/get` | 日/周/月/分钟 K 线（支持不/前/后复权） | ✅ |
| 分时走势 | `push2his.eastmoney.com/api/qt/stock/trends2/get` | 单日/多日分时图数据 | ⚠️ *(必传 `ut`，否则强断)* |
| 日度历史资金流 | `push2his.eastmoney.com/api/qt/stock/fflow/daykline/get` | 历史日级主力/超大单/大中小单净流入 | ✅ |
| 分钟/即时资金流 | `push2.eastmoney.com/api/qt/stock/fflow/kline/get` | 日内分钟级资金流向 | ✅ |
| 情绪专题股池 | `push2ex.eastmoney.com/getTopic{ZT\|ZB\|DT\|QS\|CX}Pool` & `getYesterdayZTPool` | 涨停、炸板、跌停、强势、次新、昨日涨停池 | ⚠️ *(必传 `sort`，价格×1000)* |
| 数据中心报表 | `datacenter-web.eastmoney.com/api/data/v1/get` | 龙虎榜、三大财务表、业绩报表、分红、股东户数 | ⚠️ *(部分旧 `reportName` 失效)* |
| 上市公司公告 | `np-anotice-stock.eastmoney.com/api/security/ann` | 个股/全市场上市公司公告列表 | ✅ |
| F10 深度资料 | `emweb.securities.eastmoney.com/PC_HSF10/...` | 公司概况、核心题材、新财务三大表 | ⚠️ *(部分接口强制返回 gzip)* |
| 全局代码联想 | `searchapi.eastmoney.com/api/suggest/get` | 股票代码/简称/拼音检索及 `QuoteID` 转换 | ✅ |
| 基金信息/估值 | `fund.eastmoney.com/pingzhongdata/{code}.js` | 开放式基金费率、持仓、净值 JS 数据 | ✅ |
| 基金估值 (旧/App) | `fundgz.1234567.com.cn/js/{code}.js` / `fundmobapi.eastmoney.com/...` | 旧估值已 301 下线；App 接口存在风控错误 `61136403` | ❌ / ⚠️ |

---

## 二、 公共规范与通用编码规则

### 2.1 HTTP 请求基础规范
* **协议与方法**：除特殊说明外，全部使用 `HTTPS GET` 请求。
* **推荐公共请求头**：
  ```http
  User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36
  Referer: https://quote.eastmoney.com/
  ```
  > 访问 `datacenter-web` / `np-anotice-stock` 时 `Referer` 可设为 `https://data.eastmoney.com/`；访问 `emweb` 时设为 `https://emweb.securities.eastmoney.com/`。
* **JSONP 转纯 JSON**：网页抓包 URL 中常带有 `cb=jQuery...` 参数；**在服务端或脚本请求时移除 `cb` 参数**，接口将直接返回标准 JSON。
* **压缩响应处理**：部分接口（如 `emweb` 的 `CompanySurvey/PageAjax`）即使客户端未传 `Accept-Encoding: gzip`，也会直接返回 gzip 压缩字节流（文件头 `0x1f 0x8b`）。使用 `requests` / `OkHttp` 等现代库会自动解压；使用原生 `urllib` 等底层客户端时需主动检测并解压。

### 2.2 证券唯一标识 `secid`（或 `secids`）规则
格式为 **`{市场编号}.{证券代码}`**，批量接口 `secids` 使用英文逗号 `,` 拼接：

| 市场 / 品种 | 市场前缀 | 示例 (`secid`) | 说明 |
| :--- | :---: | :--- | :--- |
| 沪市 A 股 / 科创板 / 沪市指数 | `1` | `1.600519`、`1.688103`、`1.000001`（上证指数） | 代码通常以 `6`、`5`、`9` 或沪指 `000` 开头 |
| 深市 A 股 / 创业板 / 深市指数 | `0` | `0.000001`（平安银行）、`0.300052`、`0.399001`（深证成指）、`0.399006`（创业板指） | 含深市主板、创业板及深市指数 |
| 北交所 | `0` | `0.920092`、`0.430047` | 行情接口中市场号通常为 `0` |
| 港股 | `116` | `116.00700`（腾讯控股） | 5 位港股代码 |
| 美股 | `105` | `105.AAPL`（苹果） | 美股 ticker（部分市场代码为 `106` / `107`） |

> 若无法确定某只标的前缀，可先调用 [7.3 全局搜索联想接口](#73-全局搜索联想接口)，返回的 `QuoteID` 字段即标准 `secid`。

### 2.3 市场范围过滤 `fs` 语法（用于 `clist/get`）
语法由 `m:{市场}+t:{类型}` 或 `b:{板块代码}` 组成，多条件以英文逗号 `,` 隔开：

| 目标范围 | `fs` 参数值 | 说明 |
| :--- | :--- | :--- |
| **沪深京 A 股全集** | `m:0+t:6,m:0+t:80,m:1+t:2,m:1+t:23,m:0+t:81+s:2048` | 主板 + 创业板 + 科创板 + 北交所 |
| **沪深 A 股（不含北交所）** | `m:0+t:6,m:0+t:80,m:1+t:2,m:1+t:23` | 实测 `total = 5565`（2026-11-30） |
| **沪市 A 股** | `m:1+t:2,m:1+t:23` | 沪主板 (`t:2`) + 科创板 (`t:23`) |
| **深市 A 股** | `m:0+t:6,m:0+t:80` | 深主板 (`t:6`) + 创业板 (`t:80`) |
| **北交所** | `m:0+t:81+s:2048` | 单独拉取北交所股票 |
| **行业板块列表** | `m:90+t:2` | 东财标准行业板块 |
| **概念板块列表** | `m:90+t:3` | 东财标准概念板块 |
| **行业 + 概念板块** | `m:90+t:2,m:90+t:3` | 板块全集 |
| **指定板块成分股** | `b:BK0475` | 替换为具体板块 `BK` 代码（可通过行业/概念列表获取） |
| **可转债** | `b:MK0354` | 沪深两市全部可转债 |
| **场内 ETF** | `b:MK0021` | 全部场内 ETF 基金 |
| **美股 / 港股** | 美股：`m:105,m:106,m:107`；港股：`m:128,m:140` | 跨市场列表 |

### 2.4 通用控制参数 `ut` / `fltt` / `invt`
* **`ut`（User Token）**：网页端匿名凭证串。常见公开可用值：
  * `bd1d9ddb04089700cf9c27f6f7426281`（用于 `clist/get`、`ulist.np/get`、`details/sse`）
  * `fa5fd1943c7b386f172d6893dbfba10b`（用于 `stock/get`、`trends2/get`）
  * `7eea3edcaed734bea9cbfc24409ed989`（用于 `push2ex` 情绪股池、`trends2/get`）
* **`fltt=2`**：浮点数格式化标识。**必须传入 `2`**，否则价格、涨跌幅等小数会被放大为整型。
* **`invt=2`**：内部格式控制位，固定传 `2`。

---

## 三、 实时行情与盘口接口 (`push2.eastmoney.com`)

### 3.1 全市场 / 板块列表快照 `GET /api/qt/clist/get`
* **状态**：✅ 实测可用
* **接口地址**：`https://push2.eastmoney.com/api/qt/clist/get`

#### 请求参数
| 参数 | 必填 | 示例值 | 说明 |
| :--- | :---: | :--- | :--- |
| `pn` | 是 | `1` | 页码，从 `1` 开始 |
| `pz` | 是 | `50` | 每页条数（全市场建议合理分页，避免单次过大触发风控） |
| `po` | 是 | `1` | 排序方向：`1` 降序，`0` 升序 |
| `np` | 是 | `1` | 固定传 `1` |
| `ut` | 是 | `bd1d9ddb04089700cf9c27f6f7426281` | 匿名标识串 |
| `fltt` | 是 | `2` | 浮点格式化开关，固定传 `2` |
| `invt` | 是 | `2` | 固定传 `2` |
| `fid` | 是 | `f3` | 排序字段名（如 `f3` 按涨跌幅、`f12` 按代码、`f62` 按主力净流入） |
| `fs` | 是 | `m:0+t:6,m:0+t:80,m:1+t:2,m:1+t:23` | 市场/板块筛选表达式 |
| `fields` | 是 | `f2,f3,f4,f5,f6,f12,f13,f14` | 逗号分隔的返回字段编号 |

#### 常用 `fields` 字段对照表（适用于 `clist/get` 与 `ulist.np/get`）
| 字段 | 含义 | 单位/说明 | 字段 | 含义 | 单位/说明 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| `f2` | 最新价 | 元 | `f14` | 股票/板块名称 | 字符串 |
| `f3` | 涨跌幅 | %（如 `20.03`） | `f15` | 当日最高价 | 元 |
| `f4` | 涨跌额 | 元 | `f16` | 当日最低价 | 元 |
| `f5` | 成交量 | 手（1手=100股） | `f17` | 今开盘价 | 元 |
| `f6` | 成交额 | 元 | `f18` | 昨收盘价 | 元 |
| `f7` | 振幅 | % | `f20` | 总市值 | 元 |
| `f8` | 换手率 | % | `f21` | 流通市值 | 元 |
| `f9` | 动态市盈率 | 倍 | `f22` | 市净率 / 涨速相关 | 数值 |
| `f10` | 量比 | 倍 | `f62` | 主力净流入额 | 元 |
| `f11` | 5分钟涨跌 | % | `f128` | 所属行业板块 | 字符串 |
| `f12` | 证券代码 | 如 `"300663"` | `f136` | 关联板块代码 | 字符串 |
| `f13` | 市场编号 | `0` 深 / `1` 沪 | `f184` | 主力净流入占比 | % |

#### 实测返回示例
```json
{
  "rc": 0,
  "data": {
    "total": 5565,
    "diff": [
      {
        "f2": 7.97, "f3": 20.03, "f4": 1.33, "f5": 817246, "f6": 625902211.39,
        "f7": 12.95, "f8": 17.49, "f9": -25.43, "f10": 3.43,
        "f12": "300663", "f13": 0, "f14": "科蓝软件",
        "f15": 7.97, "f16": 7.11, "f17": 7.29, "f18": 6.64,
        "f20": 3813333700, "f21": 3724792722, "f22": 0.0,
        "f62": 104202788.0, "f184": 16.65
      }
    ]
  }
}
```

---

### 3.2 批量指定证券报价 `GET /api/qt/ulist.np/get`
* **状态**：✅ 实测可用
* **接口地址**：`https://push2.eastmoney.com/api/qt/ulist.np/get`
* **请求参数**：`fltt=2`、`invt=2`、`np=3`、`ut=bd1d9ddb04089700cf9c27f6f7426281`、`secids=1.600519,0.000001`、`fields=f2,f3,f4,f5,f6,f12,f13,f14`
* **返回结构**：与 `clist/get` 一致，数据位于 `data.diff` 数组（`data.total` 为传入总数）。

---

### 3.3 个股实时详情快照 `GET /api/qt/stock/get`
* **状态**：⚠️ 实测基础行情正常；盘口五档字段在盘后或部分品种下返回空字典
* **接口地址**：`https://push2.eastmoney.com/api/qt/stock/get`
* **核心参数**：`ut=fa5fd1943c7b386f172d6893dbfba10b`、`fltt=2`、`invt=2`、`secid=1.600519`、`fields=...`

> **重要差异提示**：`stock/get` 的字段编号体系**与 `clist/get` 不同**！请勿直接把 `clist` 的 `f2/f3/f12/f14` 套用到 `stock/get`。

#### `stock/get` 实测有效核心字段（贵州茅台 `1.600519` 验证）
| 字段 | 含义 | 实测示例值 | 字段 | 含义 | 实测示例值 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| `f43` | 最新价 | `1465.5` | `f57` | 股票代码 | `"600519"` |
| `f44` | 最高价 | `1490.0` | `f58` | 股票简称 | `"贵州茅台"` |
| `f45` | 最低价 | `1456.36` | `f60` | 昨收价 | `1472.36` |
| `f46` | 今开盘 | `1465.0` | `f116` | 总市值（元） | `1831994586265.5` |
| `f47` | 总成交量（手） | `47754` | `f117` | 流通市值（元） | `1831994586265.5` |
| `f48` | 总成交额（元） | `7007969842.0` | `f161` | 内盘（主动卖手数） | `26658` |
| `f49` | 外盘（主动买手数） | `21097` | `f168` | 换手率（%） | `0.38` |
| `f50` | 量比 | `1.09` | `f169` | 涨跌额（元） | `-6.86` |
| `f51` | 涨停价 | `1619.6` | `f170` | 涨跌幅（%） | `-0.47` |
| `f52` | 跌停价 | `1325.12` | | | |

> **关于五档盘口 (`f11~f20`, `f31~f40`)**：公开资料中 `f11~f20` 或 `f31~f40` 常用于五档买卖价量，但在 **2026-11-30 15:21 收盘后** 仅请求这组字段时，接口返回 `{"rc": 0, "data": {}}`。若需使用盘口档位，建议在交易时段通过网页 F12 实测核对当前档位字段编号，并做好字段缺失兼容。

---

### 3.4 逐笔成交明细 `GET /api/qt/stock/details/get`
* **状态**：✅ 实测可用
* **接口地址**：`https://push2.eastmoney.com/api/qt/stock/details/get`
* **请求参数**：
  * `secid`：`1.600519`
  * `fields1`：`f1,f2,f3,f4`
  * `fields2`：`f51,f52,f53,f54,f55`
  * `pos`：游标位置，传负数表示从最新记录往前取条数（例如 `pos=-3` 取最近 3 笔，`pos=-1000000` 取全天）
* **实测返回**：
  ```json
  {
    "rc": 0,
    "data": {
      "code": "600519", "market": 1, "decimal": 2, "prePrice": 1472.36,
      "details": [
        "15:10:06,1465.50,1,1,1",
        "15:16:00,1465.50,1,1,1"
      ]
    }
  }
  ```
  `details` 逗号分隔列依次对应：`时间, 成交价, 成交手数, 笔数/单量相关, 买卖方向标识`。

### 3.5 实时流式推送 (SSE) `GET /api/qt/stock/details/sse`
* **状态**：⚠️ 长连接节点易因风控或网络波动断开，需实现断线重连
* **接口地址**：`http://16.push2.eastmoney.com/api/qt/stock/details/sse`（亦可用 `push2.eastmoney.com` 或编号节点如 `67.push2`）
* **常用参数**：`fields1=f1,f2,f3,f4`、`fields2=f51,f52,f53,f54,f55`、`mpi=2000`、`ut=bd1d9ddb04089700cf9c27f6f7426281`、`fltt=2`、`pos=-0`、`secid=1.688103`
* **响应协议**：标准 Server-Sent Events（SSE），服务端持续输出 `data: {...json...}\n\n` 行，客户端按行读取并剥离 `data:` 前缀解析 JSON。

---

## 四、 历史 K 线、分时走势与资金流向 (`push2his.eastmoney.com`)

### 4.1 历史 K 线 `GET /api/qt/stock/kline/get`
* **状态**：✅ 实测可用
* **接口地址**：`https://push2his.eastmoney.com/api/qt/stock/kline/get`
* **请求参数**：
  * `secid`：如 `1.600519`
  * `klt`（周期类型）：`1`（1分）、`5`、`15`、`30`、`60` 分钟；`101`（日线）、`102`（周线）、`103`（月线）
  * `fqt`（复权方式）：`0` 不复权、`1` 前复权、`2` 后复权
  * `beg` / `end`：起止日期（`YYYYMMDD`，如 `beg=20230101&end=20500101`）
  * `lmt`：最多返回条数（如 `lmt=120`，传大数可取全量）
  * `fields1`：`f1,f2,f3,f4,f5,f6`
  * `fields2`：`f51,f52,f53,f54,f55,f56,f57,f58,f59,f60,f61`
* **实测返回 (`data.klines`)**：
  ```text
  "2026-11-30,1465.00,1465.50,1490.00,1456.36,47754,7007969842.00,2.28,-0.47,-6.86,0.38"
  ```
  依次对应 `f51`~`f61`：**日期, 开盘价, 收盘价, 最高价, 最低价, 成交量(手), 成交额(元), 振幅(%), 涨跌幅(%), 涨跌额(元), 换手率(%)**。

### 4.2 分时走势 `GET /api/qt/stock/trends2/get`
* **状态**：⚠️ **必须传入 `ut` 参数**（实测不传 `ut` 会直接触发 `RemoteDisconnected` 断开连接；传入 `ut` 后在 `push2his` 和 `push2` 均正常返回 241 条数据）
* **接口地址**：`https://push2his.eastmoney.com/api/qt/stock/trends2/get`
* **请求参数**：
  * `secid`：`1.600519`
  * `ut`：`fa5fd1943c7b386f172d6893dbfba10b`（**必填**）
  * `ndays`：`1`（单日分时）或 `5`（五日分时）
  * `iscr`：`0`
  * `fields1`：`f1,f2,f3,f4,f5,f6,f7,f8,f9,f10,f11,f12,f13`
  * `fields2`：`f51,f52,f53,f54,f55,f56,f57,f58`
* **实测返回 (`data.trends`)**：
  ```text
  "2026-11-30 09:31,1466.36,1458.88,1470.00,1456.36,1893,276827472.00,1462.860"
  ```
  依次对应：**时间, 开盘价, 最新/收盘价, 最高价, 最低价, 成交量(手), 成交额(元), 分时均价**。

### 4.3 资金流向接口 (`fflow`)
* **日度历史资金流**：✅ `GET https://push2his.eastmoney.com/api/qt/stock/fflow/daykline/get`
  * 参数：`secid=1.600519`、`lmt=30`、`klt=101`、`fields1=f1,f2,f3,f7`、`fields2=f51,f52,f53,f54,f55,f56,f57,f58,f59,f60,f61,f62,f63`
  * 返回 `data.klines` 依次为：**日期, 主力净流入(元), 小单净流入, 中单净流入, 大单净流入, 超大单净流入, 主力净占比(%), 小单净占比, 中单净占比, 大单净占比, 超大单净占比, 收盘价, 涨跌幅(%)**。
* **日内分钟资金流**：✅ `GET https://push2.eastmoney.com/api/qt/stock/fflow/kline/get`
  * 参数同上，将 `klt` 改为 `1`（返回当日每分钟各资金体量累计净流入）。

---

## 五、 市场情绪与专题股池 (`push2ex.eastmoney.com`)

用于短线复盘、打板情绪监控（涨停、炸板、跌停、强势、次新、昨日涨停表现）。

### 5.1 接口路径清单（均已实测通过）
* **今日涨停池**：`https://push2ex.eastmoney.com/getTopicZTPool`
* **今日炸板池**：`https://push2ex.eastmoney.com/getTopicZBPool`
* **今日跌停池**：`https://push2ex.eastmoney.com/getTopicDTPool`
* **今日强势股池**：`https://push2ex.eastmoney.com/getTopicQSPool`
* **今日次新股池**：`https://push2ex.eastmoney.com/getTopicCXPool`
* **昨日涨停今日表现池**：`https://push2ex.eastmoney.com/getYesterdayZTPool`

### 5.2 公共请求参数
| 参数 | 必填 | 示例值 | 说明 |
| :--- | :---: | :--- | :--- |
| `ut` | 是 | `7eea3edcaed734bea9cbfc24409ed989` | 固定凭证 |
| `dpt` | 是 | `wz.ztzt` | 专题板块标识 |
| `date` | 是 | `20261130` | 交易日期（`YYYYMMDD`）；非交易日 `data.pool` 为空 |
| `sort` | **是** | `fbt:asc` / `zdp:desc` | **实测必填！缺失返回 `rc=102, data=null`** |
| `Pageindex` | 是 | `0` | 页码，从 `0` 开始 |
| `pagesize` | 是 | `300` | 每页条数（建议 ≤ 300；当 `已拉取条数 < data.tc` 时翻页） |

### 5.3 返回字段与换算规则
数据列表位于 `data.pool`，总数为 `data.tc`，查询日期为 `data.qdate`。

* **数值换算铁律**：
  * `p`（最新价）、`ztp`（涨停价）：**除以 `1000`** 还原为元（如 `16800` → `16.80` 元）。
  * `fbt` / `lbt` / `yfbt`（封板时间）：整型 `HHMMSS`（如 `92500` → `09:25:00`）。
  * `amount`、`ltsz`、`tshare`、`fund`（封单资金）：单位为 **元**（`/ 1e8` 为亿元）。
  * `zdp`、`hs`、`zf`、`zs`：已为 **百分比数值**（如 `10.02` 即 `10.02%`）。

* **字段速查**：
  * **通用**：`c` 代码、`m` 市场（`0`深/`1`沪）、`n` 名称、`p` 现价×1000、`zdp` 涨跌幅%、`amount` 成交额、`ltsz` 流通市值、`tshare` 总市值、`hs` 换手率%、`hybk` 行业板块、`zttj` 涨停统计（`{"days": 天数, "ct": 次数}`）。
  * **涨停池 (`ZTPool`)**：`lbc` 连板数、`fbt` 首次封板时间、`lbt` 最后封板时间、`fund` 封单资金、`zbc` 炸板次数。
  * **炸板池 (`ZBPool`)**：`ztp` 涨停价×1000、`fbt`、`zbc`、`zf` 振幅%、`zs` 涨速%。
  * **跌停池 (`DTPool`)**：`fund`、`lbt`、`pe`、`fba`、`days`、`oc`。
  * **强势池 (`QSPool`)**：`ztp`、`ztf`、`nh`（`1` 表示创新高）、`cc`、`lb` 量比、`zs`。
  * **次新池 (`CXPool`)**：`ztp`、`ztf`、`ipod` 上市日期、`ods` 开板天数、`od`、`o`、`nh`。
  * **昨日涨停 (`YesterdayZTPool`)**：`ztp`、`zf`、`zs`、`yfbt` 昨日首封时间、`ylbc` 昨日连板数。

---

## 六、 数据中心通用报表 (`datacenter-web.eastmoney.com`)

### 6.1 统一查询接口 `GET /api/data/v1/get`
* **接口地址**：`https://datacenter-web.eastmoney.com/api/data/v1/get`
* **通用参数**：
  * `reportName`：报表标识符（见下表）
  * `columns`：返回列（全列传 `ALL`，或逗号拼接英文列名以减少体积）
  * `filter`：类 SQL 过滤表达式，例如 `(SECURITY_CODE="600519")` 或 `(TRADE_DATE='2026-11-25')(SECURITY_CODE='000021')`
  * `pageNumber`（从 `1` 开始）、`pageSize`、`sortColumns`、`sortTypes`（`-1` 降序 / `1` 升序）
  * `source=WEB`、`client=WEB`

### 6.2 `reportName` 实测可用清单与避坑

#### ✅ 实测有效报表（2026-11-30 验证 `success: true` / 返回真实数据）
| `reportName` | 报表内容 | 常用 `sortColumns` / `filter` 示例 |
| :--- | :--- | :--- |
| `RPT_DAILYBILLBOARD_DETAILS` | 龙虎榜每日上榜个股明细 | `TRADE_DATE` / `(TRADE_DATE='2026-11-27')` |
| `RPT_BILLBOARD_DAILYDETAILSBUY` | 龙虎榜营业部/机构买入席位明细 | `TRADE_DATE` / `(TRADE_DATE='...')(SECURITY_CODE='...')` |
| `RPT_BILLBOARD_DAILYDETAILSSELL` | 龙虎榜营业部/机构卖出席位明细 | `TRADE_DATE` / `(TRADE_DATE='...')(SECURITY_CODE='...')` |
| `RPT_LICO_FN_CPD` | 业绩报表 / 核心财务指标汇总 | `REPORTDATE` / `(SECURITY_CODE="600519")` |
| `RPT_DMSK_FN_BALANCE` | 上市公司资产负债表 | `REPORT_DATE` / `(SECURITY_CODE="600519")` |
| `RPT_DMSK_FN_INCOME` | 上市公司利润表 | `REPORT_DATE` / `(SECURITY_CODE="600519")` |
| `RPT_DMSK_FN_CASHFLOW` | 上市公司现金流量表 | `REPORT_DATE` / `(SECURITY_CODE="600519")` |
| `RPT_SHAREBONUS_DET` | 历史分红送转方案明细 | `PLAN_NOTICE_DATE` / `(SECURITY_CODE="600519")` |
| `RPT_HOLDERNUMLATEST` | 最新股东户数及变动情况 | `END_DATE` / `(SECURITY_CODE="000876")` |

#### ❌ 实测已失效报表（返回 `code: 9501, message: "报表配置不存在"`）
以下曾广泛流传于早期博客中的报表名经实测**已不可用**：
* `RPT_DMSK_FN_CPD`（请改用 **`RPT_LICO_FN_CPD`**）
* `RPT_F10_FN_BALANCE` / `RPT_F10_FN_PROFIT` / `RPT_F10_FN_CASH`（请改用 **`RPT_DMSK_FN_BALANCE` / `INCOME` / `CASHFLOW`** 或第七章 `emweb` F10 接口）
* `RPT_NOTICE_CN`（请改用 **`np-anotice-stock.eastmoney.com/api/security/ann`**）

---

## 七、 公司公告、F10 资料、全局搜索与基金接口

### 7.1 上市公司公告 `GET /api/security/ann`
* **状态**：✅ 实测可用
* **接口地址**：`https://np-anotice-stock.eastmoney.com/api/security/ann`
* **核心参数**：`sr=-1`（时间倒序）、`page_size=20`、`page_index=1`、`ann_type=A`、`client_source=web`、`stock_list=600519`（可选，不传则全市场）、`f_node=0`、`s_node=0`、`keyword`（可选关键词）。
* **返回结果**：位于 `data.list`，含 `art_code`、`title`、`notice_date`、`display_time`、`columns` 等字段。

### 7.2 F10 深度资料 (`emweb.securities.eastmoney.com/PC_HSF10`)
* **注意**：该域名下 `code` 参数通常使用 **大写前缀+代码**（如 `SH600519`、`SZ000001`）。

| 模块 | 接口路径 | 实测状态 & 关键说明 |
| :--- | :--- | :--- |
| **公司概况** | `/CompanySurvey/PageAjax?code=SH600519` | ⚠️ **强制返回 gzip 压缩流**，需做 gzip 解压；返回 `jbzl` 等对象 |
| **核心题材** | `/CoreConception/PageAjax?code=SH600519` | ✅ 直接返回明文 JSON（含 `ssbk` 所属板块等） |
| **新财务-资产负债表** | `/NewFinanceAnalysis/zcfzbAjaxNew` | 需传 `companyType` / `reportDateType` / `reportType` / `dates` / `code` |
| **新财务-利润表** | `/NewFinanceAnalysis/lrbAjaxNew` | ✅ 实测通过：`companyType=4&reportDateType=0&reportType=1&dates=2026-09-30&code=SH600519` |
| **新财务-现金流量表** | `/NewFinanceAnalysis/xjllbAjaxNew` | 参数同利润表 |
| **主营业务构成** | `/BusinessAnalysis/Index?type=web&code=SH600519` | 页面/分析接口 |

> `NewFinanceAnalysis` 参数枚举：`companyType`（`1`银行、`2`保险、`3`证券、`4`一般工商企业）；`reportDateType`（`0`按报告期、`1`按年度、`2`按单季度）；`reportType`（`1`累计、`2`单季度）；`dates` 为逗号分隔财报截止日（如 `2026-09-30`）。

### 7.3 全局搜索联想 `GET /api/suggest/get`
* **状态**：✅ 实测可用
* **接口地址**：`https://searchapi.eastmoney.com/api/suggest/get`
* **核心参数**：`input=600519`（支持代码、简称、拼音）、`type=14`（全市场检索）、`count=10`
* **返回关键字段 (`QuotationCodeTable.Data`)**：`Code`、`Name`、`PinYin`、`SecurityTypeName`（如 `"沪A"`）、**`QuoteID`**（如 `"1.600519"`，可直接作为 `secid` 使用）。

### 7.4 基金数据与实时估值接口
1. **基金持仓与综合 JS 数据（✅ 实测可用）**：
   * 地址：`https://fund.eastmoney.com/pingzhongdata/{基金代码}.js`（如 `519674.js`）
   * 说明：返回 JavaScript 变量集合，包含基金名称 `fS_name`、费率 `fund_Rate`、最新股票重仓 `stockCodesNew`（直接带 `1.`/`0.` 市场前缀）、债券持仓、收益率曲线及历史净值数组，可通过正则提取各变量后 `json.loads` 解析。
2. **传统基金盘中估值（❌ 已逐步下线）**：
   * `http://fundgz.1234567.com.cn/js/{code}.js` 在 2026 年已普遍返回 `HTTP 301` 并跳转 `notfound.html`。
3. **天天基金 App 接口（⚠️ 风控限制）**：
   * 地址：`https://fundmobapi.eastmoney.com/FundMNewApi/FundMNFInfo`（参数：`Fcodes`、`plat=Android`、`appType=ttjj`、`product=EFund`、`Version`、`deviceid`）。
   * 实测说明：未携带完整客户端环境校验时，GET/POST 均返回 `HTTP 200` 但业务失败（`ErrCode: 61136403`, `"网络繁忙，请稍后重试！"`），不建议作为无认证公开接口依赖。

---

## 八、 风控机制、常见错误排查与工程最佳实践

### 8.1 常见错误与根因排查表
| 异常现象 / 返回码 | 真实原因 | 解决方案 |
| :--- | :--- | :--- |
| `push2ex` 返回 `rc=102, data=null` | 缺少必填参数 `sort`（或日期格式错误） | 补齐 `sort=fbt:asc` 或 `sort=zdp:desc` |
| `trends2/get` 抛出 `RemoteDisconnected` | 未传 `ut` 参数或单 IP 触发频控 | 补齐 `ut=fa5fd1943c7b386f172d6893dbfba10b` 并降低频率 |
| `datacenter` 返回 `code: 9501` | 使用了已下线的旧 `reportName` | 对照第 6.2 节替换为最新有效报表名 |
| `CompanySurvey` 响应打印乱码 | 服务端强行返回 gzip 压缩字节流 | 使用 `requests` 或检测 `0x1f 0x8b` 进行 `gzip.decompress` |
| `push2` 行情出现 `RemoteDisconnected` / `403` / `429` / `502` | 高并发、高频轮询、云主机机房 IP 或 TLS 指纹触发 WAF | 增加随机延时、减少并发、服务端缓存或切换代理 |
| 价格数值大 100 或 1000 倍 | `push2` 未传 `fltt=2`，或 `push2ex` 固有放大倍率 | `push2` 必传 `fltt=2`；`push2ex` 的 `p`/`ztp` 固定 `/ 1000` |

### 8.2 工程接入最佳实践
1. **统一服务端代理与缓存（尤其针对 App / 前端）**：切勿在移动端客户端中让每个用户设备直连东财接口。应由自有后端定时拉取并写入 Redis / 数据库缓存，历史 K 线与财报采用**增量同步**。
2. **严格频控与退避重试**：批量轮询时关闭多线程并发，请求间加入随机抖动延时（如 `1.5s ~ 3.0s`）；遇到 `RemoteDisconnected` 或 `502` 时采用指数退避重试。
3. **浏览器指纹对齐**：Python 脚本在高强度调用下建议改用 `curl_cffi` 模拟真实浏览器 TLS/JA3 指纹；若部署在公有云机房且需要稳定抓取，往往需配合动态住宅代理 IP。

### 8.3 通用接入代码参考

#### cURL 快速验证示例
```bash
# 1. 拉取沪深A股涨幅榜前 10
curl -s -A "Mozilla/5.0" -e "https://quote.eastmoney.com/" \
  "https://push2.eastmoney.com/api/qt/clist/get?pn=1&pz=10&po=1&np=1&ut=bd1d9ddb04089700cf9c27f6f7426281&fltt=2&invt=2&fid=f3&fs=m:0+t:6,m:0+t:80,m:1+t:2,m:1+t:23&fields=f12,f14,f2,f3,f6"

# 2. 拉取指定日期涨停池前 20
curl -s -A "Mozilla/5.0" -e "https://quote.eastmoney.com/" \
  "https://push2ex.eastmoney.com/getTopicZTPool?ut=7eea3edcaed734bea9cbfc24409ed989&dpt=wz.ztzt&Pageindex=0&pagesize=20&sort=fbt:asc&date=20261130"
```

#### Python 健壮请求与分页工具模板
```python
import gzip
import json
import time
import urllib.parse
import urllib.request


class EastmoneyClient:
    """东方财富公开 HTTP 接口基础客户端（含 gzip 处理与重试退避）。"""

    DEFAULT_HEADERS = {
        "User-Agent": (
            "Mozilla/5.0 (Windows NT 10.0; Win64; x64) "
            "AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36"
        ),
        "Referer": "https://quote.eastmoney.com/",
    }

    def get_json(self, url: str, params: dict | None = None, referer: str | None = None, retries: int = 2) -> dict:
        full_url = f"{url}?{urllib.parse.urlencode(params)}" if params else url
        headers = dict(self.DEFAULT_HEADERS)
        if referer:
            headers["Referer"] = referer

        for attempt in range(retries + 1):
            try:
                req = urllib.request.Request(full_url, headers=headers)
                with urllib.request.urlopen(req, timeout=12) as resp:
                    raw = resp.read()
                    if raw[:2] == b"\x1f\x8b":  # 兼容 emweb 强制 gzip 返回
                        raw = gzip.decompress(raw)
                    return json.loads(raw.decode("utf-8"))
            except Exception:
                if attempt >= retries:
                    raise
                time.sleep(1.0 * (attempt + 1))

    def get_zt_pool(self, trade_date: str) -> list[dict]:
        """拉取指定交易日全量涨停池，并自动完成单位换算。"""
        rows = []
        page = 0
        while True:
            js = self.get_json(
                "https://push2ex.eastmoney.com/getTopicZTPool",
                {
                    "ut": "7eea3edcaed734bea9cbfc24409ed989",
                    "dpt": "wz.ztzt",
                    "date": trade_date,
                    "sort": "fbt:asc",  # 必填，否则 rc=102
                    "Pageindex": page,
                    "pagesize": 300,
                },
            )
            if js.get("rc") != 0:
                raise RuntimeError(f"push2ex error: rc={js.get('rc')}")
            data = js.get("data") or {}
            pool = data.get("pool") or []
            for item in pool:
                rows.append({
                    "code": item["c"],
                    "name": item["n"],
                    "price": item["p"] / 1000.0,  # 放大 1000 倍还原
                    "pct_chg": item["zdp"],
                    "turnover_pct": item["hs"],
                    "amount_yuan": item["amount"],
                    "limit_count": item["lbc"],
                    "first_seal_time": f"{item['fbt']:06d}",
                    "last_seal_time": f"{item['lbt']:06d}",
                    "seal_fund_yuan": item["fund"],
                    "open_times": item["zbc"],
                    "industry": item.get("hybk"),
                })
            if not pool or len(rows) >= data.get("tc", 0):
                break
            page += 1
            time.sleep(0.3)
        return rows
```
