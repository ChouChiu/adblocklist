# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-09 01:43:06 - 2026-12-09 01:43:17 (耗时: 11.42s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,439,425
- 规范化有效规则: 1,379,684
- 误判排除规则: 2,376
- 白名单规则总数: 116
- 剪枝与去重数量: 822,287

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 98 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1539 | 65,331 | 65,219 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 2986 | 3,600 | 3,575 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 78 | 231,096 | 230,697 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 122 | 15,808 | 15,731 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 28 | 10,122 | 10,108 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 204 | 70,009 | 69,977 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 28 | 1,917 | 1,903 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 23 | 1,417 | 1,401 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 126 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 97 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 22 | 213 | 199 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 20 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 126 | 420 | 349 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 97 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 97 | 202,303 | 201,381 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 120 | 87,439 | 80,561 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 182 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 123 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 122 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 125 | 528 | 514 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 96 | 319 | 305 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 96 | 113 | 99 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 120 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 119 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 15 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 124 | 17,899 | 5,994 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 112 | 54,718 | 44,589 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 122 | 13,444 | 13,111 | - |
| 1024_hosts | hosts | china | standard | 成功 | 119 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 23 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 96 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 129 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 381 | 130,598 | 130,126 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 2189 | 217,470 | 217,202 | - |
| anti-AD | domains | china | full | 成功 | 256 | 110,038 | 109,829 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 601 | 20,010 | 2,425 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 26 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 480 | 148,898 | 148,415 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 65,347 | 99 | 65,248 | 1.41 MB |
| lite | overseas | `lite-overseas.txt` | 66,932 | 99 | 66,833 | 1.44 MB |
| lite | all | `lite-all.txt` | 66,981 | 99 | 66,882 | 1.44 MB |
| standard | china | `standard-china.txt` | 374,368 | 123 | 374,245 | 8.33 MB |
| standard | overseas | `standard-overseas.txt` | 397,693 | 122 | 397,571 | 8.81 MB |
| standard | all | `standard-all.txt` | 398,979 | 123 | 398,856 | 8.84 MB |
| full | china | `full-china.txt` | 526,695 | 123 | 526,572 | 11.57 MB |
| full | overseas | `full-overseas.txt` | 549,695 | 122 | 549,573 | 12.08 MB |
| full | all | `full-all.txt` | 557,397 | 123 | 557,274 | 12.21 MB |
