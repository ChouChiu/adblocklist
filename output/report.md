# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-21 11:35:45 - 2026-12-21 11:35:52 (耗时: 7.35s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,469,141
- 规范化有效规则: 1,408,512
- 误判排除规则: 2,378
- 白名单规则总数: 116
- 剪枝与去重数量: 843,937

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 62 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1446 | 69,133 | 69,022 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 825 | 3,601 | 3,576 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 108 | 240,735 | 240,328 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 229 | 15,454 | 15,377 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 50 | 9,685 | 9,671 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 111 | 72,163 | 72,131 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 116 | 1,906 | 1,892 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 83 | 1,396 | 1,380 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 115 | 379 | 360 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 75 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 115 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 88 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 78 | 415 | 345 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 36 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 115 | 208,299 | 207,375 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 109 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 425 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 333 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 86 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 74 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 89 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 34 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 43 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 115 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 42 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 408 | 18,003 | 6,103 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 456 | 54,772 | 44,616 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 425 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 115 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 42 | 555 | 541 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 68 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 115 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 538 | 125,649 | 125,176 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1614 | 216,918 | 216,652 | - |
| anti-AD | domains | china | full | 成功 | 1102 | 111,219 | 111,017 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 269 | 21,160 | 2,727 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 59 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 511 | 149,490 | 149,004 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,150 | 99 | 69,051 | 1.48 MB |
| lite | overseas | `lite-overseas.txt` | 70,730 | 99 | 70,631 | 1.51 MB |
| lite | all | `lite-all.txt` | 70,779 | 99 | 70,680 | 1.51 MB |
| standard | china | `standard-china.txt` | 383,461 | 123 | 383,338 | 8.53 MB |
| standard | overseas | `standard-overseas.txt` | 411,584 | 122 | 411,462 | 9.12 MB |
| standard | all | `standard-all.txt` | 412,799 | 123 | 412,676 | 9.13 MB |
| full | china | `full-china.txt` | 532,172 | 123 | 532,049 | 11.71 MB |
| full | overseas | `full-overseas.txt` | 556,873 | 122 | 556,751 | 12.26 MB |
| full | all | `full-all.txt` | 564,575 | 123 | 564,452 | 12.38 MB |
