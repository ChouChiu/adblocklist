# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-29 12:04:56 - 2026-12-29 12:05:04 (耗时: 7.71s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,480,720
- 规范化有效规则: 1,419,441
- 误判排除规则: 2,405
- 白名单规则总数: 116
- 剪枝与去重数量: 849,498

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 143 | 2,034 | 1,990 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1319 | 70,907 | 70,793 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 946 | 3,593 | 3,568 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 108 | 241,845 | 241,436 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 77 | 15,395 | 15,318 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 109 | 9,687 | 9,673 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 142 | 73,890 | 73,854 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 51 | 1,908 | 1,894 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 48 | 1,391 | 1,375 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 49 | 387 | 368 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 84 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 30 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 32 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 45 | 413 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 50 | 388 | 374 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 139 | 212,266 | 211,339 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 94 | 92,362 | 85,476 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 195 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 212 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 31 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 51 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 49 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 48 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 40 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 125 | 182 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 85 | 1,254 | 136 | - |
| EasyList China | adblock | china | standard | 成功 | 66 | 17,703 | 5,809 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 75 | 54,837 | 44,635 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 139 | 13,447 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 115 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 55 | 554 | 540 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 45 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 43 | 144 | 127 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 91 | 130,359 | 129,884 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1600 | 219,806 | 219,532 | - |
| anti-AD | domains | china | full | 成功 | 321 | 114,862 | 114,658 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 364 | 22,076 | 3,066 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 79 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 398 | 147,014 | 146,527 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 70,927 | 99 | 70,828 | 1.52 MB |
| lite | overseas | `lite-overseas.txt` | 72,494 | 99 | 72,395 | 1.55 MB |
| lite | all | `lite-all.txt` | 72,549 | 99 | 72,450 | 1.55 MB |
| standard | china | `standard-china.txt` | 386,124 | 123 | 386,001 | 8.59 MB |
| standard | overseas | `standard-overseas.txt` | 412,194 | 122 | 412,072 | 9.13 MB |
| standard | all | `standard-all.txt` | 413,415 | 123 | 413,292 | 9.15 MB |
| full | china | `full-china.txt` | 539,500 | 123 | 539,377 | 11.87 MB |
| full | overseas | `full-overseas.txt` | 562,234 | 122 | 562,112 | 12.37 MB |
| full | all | `full-all.txt` | 569,943 | 123 | 569,820 | 12.50 MB |
