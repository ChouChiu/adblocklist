# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-05 22:38:05 - 2026-12-05 22:38:17 (耗时: 11.80s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,438,851
- 规范化有效规则: 1,379,250
- 误判排除规则: 2,360
- 白名单规则总数: 116
- 剪枝与去重数量: 823,465

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 119 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1107 | 64,447 | 64,335 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 2964 | 3,599 | 3,574 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 96 | 234,823 | 234,422 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 45 | 16,418 | 16,341 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 27 | 10,550 | 10,536 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 112 | 71,820 | 71,788 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 45 | 1,959 | 1,945 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 20 | 1,427 | 1,411 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 120 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 120 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 118 | 213 | 199 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 20 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 44 | 420 | 349 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 118 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 107 | 200,065 | 199,144 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 42 | 87,439 | 80,561 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 140 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 140 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 29 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 119 | 549 | 535 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 119 | 319 | 305 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 118 | 113 | 99 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 29 | 1,853 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 119 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 30 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 121 | 17,858 | 5,959 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 127 | 54,709 | 44,585 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 223 | 13,444 | 13,111 | - |
| 1024_hosts | hosts | china | standard | 成功 | 51 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 119 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 119 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 31 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 118 | 133,894 | 133,423 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1484 | 213,704 | 213,443 | - |
| anti-AD | domains | china | full | 成功 | 202 | 108,789 | 108,584 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 328 | 19,812 | 2,343 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 28 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 503 | 146,766 | 146,284 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 64,463 | 99 | 64,364 | 1.39 MB |
| lite | overseas | `lite-overseas.txt` | 66,048 | 99 | 65,949 | 1.42 MB |
| lite | all | `lite-all.txt` | 66,097 | 99 | 65,998 | 1.42 MB |
| standard | china | `standard-china.txt` | 376,531 | 123 | 376,408 | 8.37 MB |
| standard | overseas | `standard-overseas.txt` | 398,613 | 122 | 398,491 | 8.83 MB |
| standard | all | `standard-all.txt` | 399,843 | 123 | 399,720 | 8.85 MB |
| full | china | `full-china.txt` | 526,101 | 123 | 525,978 | 11.54 MB |
| full | overseas | `full-overseas.txt` | 548,139 | 122 | 548,017 | 12.04 MB |
| full | all | `full-all.txt` | 555,785 | 123 | 555,662 | 12.17 MB |
