# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-21 22:51:58 - 2026-12-21 22:52:05 (耗时: 7.30s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,468,671
- 规范化有效规则: 1,407,984
- 误判排除规则: 2,379
- 白名单规则总数: 116
- 剪枝与去重数量: 842,747

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 43 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1210 | 69,101 | 68,990 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 740 | 3,601 | 3,576 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 140 | 240,158 | 239,751 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 72 | 15,452 | 15,375 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 47 | 9,686 | 9,672 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 108 | 72,168 | 72,136 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 167 | 1,906 | 1,892 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 49 | 1,395 | 1,379 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 110 | 379 | 360 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 93 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 32 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 114 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 125 | 415 | 345 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 68 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 166 | 208,497 | 207,573 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 110 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 447 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 210 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 125 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 110 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 123 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 85 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 118 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 33 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 126 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 355 | 18,003 | 6,103 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 369 | 54,772 | 44,616 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 184 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 125 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 87 | 555 | 541 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 30 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 40 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 93 | 125,586 | 125,113 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1484 | 217,077 | 216,810 | - |
| anti-AD | domains | china | full | 成功 | 732 | 111,219 | 111,017 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 472 | 21,234 | 2,744 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 56 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 762 | 149,258 | 148,772 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,118 | 99 | 69,019 | 1.48 MB |
| lite | overseas | `lite-overseas.txt` | 70,698 | 99 | 70,599 | 1.51 MB |
| lite | all | `lite-all.txt` | 70,747 | 99 | 70,648 | 1.51 MB |
| standard | china | `standard-china.txt` | 383,470 | 123 | 383,347 | 8.53 MB |
| standard | overseas | `standard-overseas.txt` | 411,623 | 122 | 411,501 | 9.11 MB |
| standard | all | `standard-all.txt` | 412,836 | 123 | 412,713 | 9.13 MB |
| full | china | `full-china.txt` | 532,715 | 123 | 532,592 | 11.72 MB |
| full | overseas | `full-overseas.txt` | 557,536 | 122 | 557,414 | 12.27 MB |
| full | all | `full-all.txt` | 565,237 | 123 | 565,114 | 12.40 MB |
