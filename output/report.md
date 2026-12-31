# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-31 11:58:38 - 2026-12-31 11:58:46 (耗时: 7.58s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 20
- 拉取失败数: 19
- 原始行总数: 1,004,956
- 规范化有效规则: 944,871
- 误判排除规则: 1,390
- 白名单规则总数: 116
- 剪枝与去重数量: 495,119

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 54 | 2,056 | 2,014 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1022 | 71,435 | 71,321 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 873 | 3,593 | 3,568 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 失败 | 15 | 0 | 0 | HTTP 404 Not Found |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 失败 | 16 | 0 | 0 | HTTP 404 Not Found |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 失败 | 15 | 0 | 0 | HTTP 404 Not Found |
| HaGeZi's Pop-up Ads | adblock | all | standard | 失败 | 19 | 0 | 0 | HTTP 404 Not Found |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 失败 | 19 | 0 | 0 | HTTP 404 Not Found |
| HaGeZi's Badware File Hoster | adblock | all | standard | 失败 | 23 | 0 | 0 | HTTP 404 Not Found |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 失败 | 22 | 0 | 0 | HTTP 404 Not Found |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 失败 | 22 | 0 | 0 | HTTP 404 Not Found |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 失败 | 24 | 0 | 0 | HTTP 404 Not Found |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 失败 | 35 | 0 | 0 | HTTP 404 Not Found |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 失败 | 15 | 0 | 0 | HTTP 404 Not Found |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 失败 | 22 | 0 | 0 | HTTP 404 Not Found |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 259 | 213,087 | 212,159 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 33 | 92,198 | 85,313 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 358 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 34 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 55 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 失败 | 22 | 0 | 0 | HTTP 404 Not Found |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 失败 | 33 | 0 | 0 | HTTP 404 Not Found |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 失败 | 16 | 0 | 0 | HTTP 404 Not Found |
| CJX's Annoyance List | adblock | china | standard | 成功 | 28 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 41 | 182 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 20 | 1,254 | 136 | - |
| EasyList China | adblock | china | standard | 成功 | 217 | 17,725 | 5,830 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 265 | 54,840 | 44,636 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 118 | 13,447 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 73 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 失败 | 27 | 0 | 0 | HTTP 404 Not Found |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 失败 | 32 | 0 | 0 | HTTP 404 Not Found |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 失败 | 28 | 0 | 0 | HTTP 404 Not Found |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 失败 | 23 | 0 | 0 | HTTP 404 Not Found |
| OISD (Big) | adblock | overseas | full | 成功 | 1053 | 220,807 | 220,534 | - |
| anti-AD | domains | china | full | 成功 | 282 | 114,862 | 114,658 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 306 | 22,189 | 3,090 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 20 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 243 | 147,129 | 146,643 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 71,461 | 99 | 71,362 | 1.53 MB |
| lite | overseas | `lite-overseas.txt` | 73,022 | 99 | 72,923 | 1.56 MB |
| lite | all | `lite-all.txt` | 73,083 | 99 | 72,984 | 1.56 MB |
| standard | china | `standard-china.txt` | 244,481 | 123 | 244,358 | 5.55 MB |
| standard | overseas | `standard-overseas.txt` | 278,394 | 122 | 278,272 | 6.25 MB |
| standard | all | `standard-all.txt` | 280,132 | 123 | 280,009 | 6.28 MB |
| full | china | `full-china.txt` | 378,881 | 123 | 378,758 | 8.50 MB |
| full | overseas | `full-overseas.txt` | 441,201 | 122 | 441,079 | 9.80 MB |
| full | all | `full-all.txt` | 449,752 | 123 | 449,629 | 9.94 MB |
