# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-09 17:42:11 - 2026-12-09 17:42:21 (耗时: 10.01s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,449,434
- 规范化有效规则: 1,389,689
- 误判排除规则: 2,373
- 白名单规则总数: 116
- 剪枝与去重数量: 830,325

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 31 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1100 | 65,558 | 65,446 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 700 | 3,601 | 3,576 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 108 | 233,323 | 232,925 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 46 | 15,810 | 15,733 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 44 | 10,089 | 10,075 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 67 | 70,193 | 70,161 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 32 | 1,919 | 1,905 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 37 | 1,418 | 1,402 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 68 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 68 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 37 | 213 | 199 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 46 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 68 | 420 | 349 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 35 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 306 | 202,569 | 201,647 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 62 | 94,510 | 87,632 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 494 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 68 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 68 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 46 | 528 | 514 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 35 | 319 | 305 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 84 | 113 | 99 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 74 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 50 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 30 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 179 | 17,908 | 6,003 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 375 | 54,720 | 44,590 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 262 | 13,444 | 13,111 | - |
| 1024_hosts | hosts | china | standard | 成功 | 107 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 35 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 68 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 68 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 253 | 127,549 | 127,077 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1469 | 219,058 | 218,793 | - |
| anti-AD | domains | china | full | 成功 | 493 | 110,038 | 109,829 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 332 | 20,023 | 2,432 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 41 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 621 | 150,396 | 149,912 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 65,574 | 99 | 65,475 | 1.42 MB |
| lite | overseas | `lite-overseas.txt` | 67,159 | 99 | 67,060 | 1.45 MB |
| lite | all | `lite-all.txt` | 67,208 | 99 | 67,109 | 1.45 MB |
| standard | china | `standard-china.txt` | 376,827 | 123 | 376,704 | 8.38 MB |
| standard | overseas | `standard-overseas.txt` | 402,601 | 122 | 402,479 | 8.92 MB |
| standard | all | `standard-all.txt` | 403,887 | 123 | 403,764 | 8.94 MB |
| full | china | `full-china.txt` | 526,506 | 123 | 526,383 | 11.57 MB |
| full | overseas | `full-overseas.txt` | 551,657 | 122 | 551,535 | 12.13 MB |
| full | all | `full-all.txt` | 559,364 | 123 | 559,241 | 12.26 MB |
