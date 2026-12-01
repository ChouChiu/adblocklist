# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-01 06:32:33 - 2026-12-01 06:32:45 (耗时: 11.61s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,464,887
- 规范化有效规则: 1,405,687
- 误判排除规则: 2,356
- 白名单规则总数: 116
- 剪枝与去重数量: 843,554

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 99 | 1,972 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1535 | 63,295 | 63,182 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 1005 | 3,591 | 3,566 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 98 | 227,310 | 226,942 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 29 | 16,599 | 16,522 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 26 | 10,699 | 10,685 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 117 | 71,797 | 71,765 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 25 | 1,955 | 1,941 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 99 | 1,422 | 1,406 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 124 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 108 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 108 | 214 | 200 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 17 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 98 | 425 | 354 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 98 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 79 | 198,969 | 198,047 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 44 | 87,447 | 80,569 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 177 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 279 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 98 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 117 | 549 | 535 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 107 | 318 | 304 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 98 | 113 | 99 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 98 | 1,864 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 129 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 11 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 100 | 17,811 | 5,913 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 112 | 54,664 | 44,580 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 115 | 13,444 | 13,111 | - |
| 1024_hosts | hosts | china | standard | 成功 | 115 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 22 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 105 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 96 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 453 | 171,306 | 170,808 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1886 | 212,826 | 212,564 | - |
| anti-AD | domains | china | full | 成功 | 246 | 108,133 | 107,928 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 606 | 19,364 | 2,263 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 29 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 496 | 146,909 | 146,429 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 63,310 | 99 | 63,211 | 1.37 MB |
| lite | overseas | `lite-overseas.txt` | 64,889 | 99 | 64,790 | 1.40 MB |
| lite | all | `lite-all.txt` | 64,938 | 99 | 64,839 | 1.40 MB |
| standard | china | `standard-china.txt` | 365,830 | 123 | 365,707 | 8.17 MB |
| standard | overseas | `standard-overseas.txt` | 388,312 | 122 | 388,190 | 8.63 MB |
| standard | all | `standard-all.txt` | 389,549 | 123 | 389,426 | 8.65 MB |
| full | china | `full-china.txt` | 536,569 | 123 | 536,446 | 11.76 MB |
| full | overseas | `full-overseas.txt` | 553,975 | 122 | 553,853 | 12.16 MB |
| full | all | `full-all.txt` | 562,133 | 123 | 562,010 | 12.30 MB |
