# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-06 22:40:56 - 2026-12-06 22:41:05 (耗时: 9.63s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,441,074
- 规范化有效规则: 1,381,470
- 误判排除规则: 2,367
- 白名单规则总数: 116
- 剪枝与去重数量: 824,077

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 7 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 939 | 64,693 | 64,581 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 737 | 3,600 | 3,575 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 82 | 234,978 | 234,577 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 28 | 16,436 | 16,359 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 29 | 10,514 | 10,500 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 126 | 72,110 | 72,078 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 59 | 1,961 | 1,947 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 29 | 1,430 | 1,414 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 59 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 49 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 59 | 213 | 199 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 29 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 29 | 420 | 349 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 33 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 122 | 200,413 | 199,492 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 49 | 87,439 | 80,561 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 201 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 143 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 33 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 83 | 549 | 535 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 58 | 319 | 305 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 28 | 113 | 99 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 19 | 1,853 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 82 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 81 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 129 | 17,870 | 5,971 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 137 | 54,711 | 44,585 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 141 | 13,444 | 13,111 | - |
| 1024_hosts | hosts | china | standard | 成功 | 81 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 48 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 57 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 57 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 57 | 134,756 | 134,285 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1167 | 214,060 | 213,796 | - |
| anti-AD | domains | china | full | 成功 | 314 | 108,789 | 108,584 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 329 | 19,805 | 2,339 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 25 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 672 | 146,737 | 146,254 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 64,709 | 99 | 64,610 | 1.40 MB |
| lite | overseas | `lite-overseas.txt` | 66,295 | 99 | 66,196 | 1.43 MB |
| lite | all | `lite-all.txt` | 66,344 | 99 | 66,245 | 1.43 MB |
| standard | china | `standard-china.txt` | 376,901 | 123 | 376,778 | 8.38 MB |
| standard | overseas | `standard-overseas.txt` | 399,236 | 122 | 399,114 | 8.84 MB |
| standard | all | `standard-all.txt` | 400,466 | 123 | 400,343 | 8.86 MB |
| full | china | `full-china.txt` | 527,799 | 123 | 527,676 | 11.58 MB |
| full | overseas | `full-overseas.txt` | 549,754 | 122 | 549,632 | 12.07 MB |
| full | all | `full-all.txt` | 557,393 | 123 | 557,270 | 12.20 MB |
