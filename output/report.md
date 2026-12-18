# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-18 10:23:09 - 2026-12-18 10:23:21 (耗时: 12.18s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,465,797
- 规范化有效规则: 1,405,558
- 误判排除规则: 2,369
- 白名单规则总数: 116
- 剪枝与去重数量: 841,624

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 75 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1561 | 69,246 | 69,135 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 3360 | 3,606 | 3,581 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 74 | 236,511 | 236,112 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 29 | 15,457 | 15,380 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 75 | 9,640 | 9,626 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 176 | 71,373 | 71,341 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 120 | 1,901 | 1,887 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 118 | 1,395 | 1,379 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 120 | 378 | 359 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 87 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 120 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 75 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 87 | 414 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 120 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 115 | 207,253 | 206,330 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 57 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 398 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 120 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 27 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 120 | 528 | 514 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 86 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 125 | 112 | 98 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 74 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 121 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 119 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 86 | 17,977 | 6,071 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 117 | 54,761 | 44,610 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 121 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 119 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 120 | 556 | 542 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 74 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 119 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 318 | 126,381 | 125,907 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1939 | 218,573 | 218,308 | - |
| anti-AD | domains | china | full | 成功 | 391 | 110,312 | 110,108 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 703 | 20,657 | 2,598 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 32 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 429 | 151,272 | 150,787 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,264 | 99 | 69,165 | 1.48 MB |
| lite | overseas | `lite-overseas.txt` | 70,845 | 99 | 70,746 | 1.51 MB |
| lite | all | `lite-all.txt` | 70,895 | 99 | 70,796 | 1.52 MB |
| standard | china | `standard-china.txt` | 379,920 | 123 | 379,797 | 8.46 MB |
| standard | overseas | `standard-overseas.txt` | 407,982 | 122 | 407,860 | 9.04 MB |
| standard | all | `standard-all.txt` | 409,212 | 123 | 409,089 | 9.06 MB |
| full | china | `full-china.txt` | 529,557 | 123 | 529,434 | 11.66 MB |
| full | overseas | `full-overseas.txt` | 556,253 | 122 | 556,131 | 12.25 MB |
| full | all | `full-all.txt` | 563,934 | 123 | 563,811 | 12.38 MB |
