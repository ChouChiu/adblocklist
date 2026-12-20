# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-20 09:57:54 - 2026-12-20 09:58:02 (耗时: 7.97s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,463,574
- 规范化有效规则: 1,403,083
- 误判排除规则: 2,367
- 白名单规则总数: 116
- 剪枝与去重数量: 838,991

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 92 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 2044 | 68,847 | 68,736 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 1293 | 3,601 | 3,576 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 91 | 236,888 | 236,490 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 42 | 15,443 | 15,366 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 30 | 9,668 | 9,654 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 117 | 71,862 | 71,830 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 248 | 1,903 | 1,889 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 92 | 1,397 | 1,381 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 102 | 379 | 360 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 92 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 92 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 92 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 92 | 415 | 345 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 92 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 82 | 207,896 | 206,972 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 67 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 379 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 135 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 92 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 148 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 100 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 92 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 117 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 102 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 124 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 92 | 17,990 | 6,090 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 108 | 54,769 | 44,614 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 83 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 142 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 114 | 555 | 541 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 92 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 94 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 238 | 125,145 | 124,673 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 2481 | 216,640 | 216,374 | - |
| anti-AD | domains | china | full | 成功 | 299 | 111,219 | 111,017 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 419 | 20,980 | 2,674 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 38 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 132 | 149,768 | 149,282 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 68,864 | 99 | 68,765 | 1.47 MB |
| lite | overseas | `lite-overseas.txt` | 70,444 | 99 | 70,345 | 1.50 MB |
| lite | all | `lite-all.txt` | 70,493 | 99 | 70,394 | 1.50 MB |
| standard | china | `standard-china.txt` | 381,239 | 123 | 381,116 | 8.48 MB |
| standard | overseas | `standard-overseas.txt` | 409,842 | 122 | 409,720 | 9.08 MB |
| standard | all | `standard-all.txt` | 411,068 | 123 | 410,945 | 9.10 MB |
| full | china | `full-china.txt` | 529,971 | 123 | 529,848 | 11.67 MB |
| full | overseas | `full-overseas.txt` | 556,404 | 122 | 556,282 | 12.24 MB |
| full | all | `full-all.txt` | 564,092 | 123 | 563,969 | 12.37 MB |
