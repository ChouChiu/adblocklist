# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-22 21:15:36 - 2026-12-22 21:15:47 (耗时: 10.26s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,468,795
- 规范化有效规则: 1,408,088
- 误判排除规则: 2,379
- 白名单规则总数: 116
- 剪枝与去重数量: 842,752

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 8 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1009 | 69,376 | 69,265 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 806 | 3,601 | 3,576 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 76 | 239,335 | 238,932 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 37 | 15,481 | 15,404 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 64 | 9,704 | 9,690 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 61 | 72,374 | 72,342 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 29 | 1,906 | 1,892 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 27 | 1,394 | 1,378 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 27 | 379 | 360 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 30 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 31 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 36 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 63 | 415 | 345 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 23 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 205 | 208,845 | 207,921 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 53 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 154 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 187 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 36 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 37 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 82 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 32 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 38 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 31 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 32 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 81 | 18,012 | 6,112 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 168 | 54,779 | 44,618 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 196 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 34 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 26 | 555 | 541 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 25 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 22 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 62 | 125,202 | 124,726 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1398 | 217,722 | 217,454 | - |
| anti-AD | domains | china | full | 成功 | 528 | 111,219 | 111,017 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 208 | 21,320 | 2,814 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 41 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 571 | 148,967 | 148,482 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,393 | 99 | 69,294 | 1.49 MB |
| lite | overseas | `lite-overseas.txt` | 70,972 | 99 | 70,873 | 1.52 MB |
| lite | all | `lite-all.txt` | 71,021 | 99 | 70,922 | 1.52 MB |
| standard | china | `standard-china.txt` | 383,267 | 123 | 383,144 | 8.53 MB |
| standard | overseas | `standard-overseas.txt` | 411,716 | 122 | 411,594 | 9.12 MB |
| standard | all | `standard-all.txt` | 412,932 | 123 | 412,809 | 9.14 MB |
| full | china | `full-china.txt` | 532,722 | 123 | 532,599 | 11.72 MB |
| full | overseas | `full-overseas.txt` | 557,630 | 122 | 557,508 | 12.27 MB |
| full | all | `full-all.txt` | 565,336 | 123 | 565,213 | 12.40 MB |
