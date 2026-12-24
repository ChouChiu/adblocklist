# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-24 11:14:05 - 2026-12-24 11:14:16 (耗时: 10.47s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,471,014
- 规范化有效规则: 1,410,223
- 误判排除规则: 2,385
- 白名单规则总数: 116
- 剪枝与去重数量: 845,240

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 119 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1638 | 69,659 | 69,548 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 1237 | 3,601 | 3,576 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 119 | 240,137 | 239,731 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 77 | 15,449 | 15,372 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 16 | 9,681 | 9,667 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 89 | 72,718 | 72,685 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 92 | 1,904 | 1,890 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 69 | 1,391 | 1,375 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 96 | 379 | 360 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 96 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 82 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 71 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 119 | 415 | 345 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 75 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 48 | 209,065 | 208,140 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 29 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 171 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 119 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 13 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 119 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 162 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 82 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 71 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 67 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 90 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 144 | 17,649 | 5,752 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 141 | 54,790 | 44,620 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 237 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 119 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 80 | 555 | 541 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 89 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 103 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 287 | 125,112 | 124,636 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1965 | 218,163 | 217,895 | - |
| anti-AD | domains | china | full | 成功 | 125 | 112,196 | 111,993 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 629 | 21,442 | 2,864 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 20 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 620 | 148,499 | 148,014 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,676 | 99 | 69,577 | 1.49 MB |
| lite | overseas | `lite-overseas.txt` | 71,255 | 99 | 71,156 | 1.52 MB |
| lite | all | `lite-all.txt` | 71,304 | 99 | 71,205 | 1.52 MB |
| standard | china | `standard-china.txt` | 384,261 | 123 | 384,138 | 8.55 MB |
| standard | overseas | `standard-overseas.txt` | 413,361 | 122 | 413,239 | 9.15 MB |
| standard | all | `standard-all.txt` | 414,578 | 123 | 414,455 | 9.17 MB |
| full | china | `full-china.txt` | 532,350 | 123 | 532,227 | 11.72 MB |
| full | overseas | `full-overseas.txt` | 557,206 | 122 | 557,084 | 12.27 MB |
| full | all | `full-all.txt` | 564,983 | 123 | 564,860 | 12.39 MB |
