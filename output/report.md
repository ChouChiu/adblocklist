# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-12 19:21:55 - 2026-12-12 19:22:04 (耗时: 8.36s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,444,713
- 规范化有效规则: 1,384,732
- 误判排除规则: 2,374
- 白名单规则总数: 116
- 剪枝与去重数量: 825,952

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 66 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 2116 | 64,500 | 64,389 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 1059 | 3,596 | 3,571 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 85 | 233,643 | 233,245 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 47 | 15,883 | 15,806 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 36 | 9,969 | 9,955 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 121 | 71,047 | 71,015 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 26 | 1,919 | 1,905 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 49 | 1,405 | 1,389 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 28 | 378 | 359 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 32 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 29 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 29 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 31 | 414 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 35 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 116 | 203,690 | 202,767 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 60 | 94,510 | 87,632 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 453 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 103 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 121 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 29 | 528 | 514 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 27 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 26 | 112 | 98 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 104 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 121 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 121 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 134 | 17,925 | 6,019 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 123 | 54,736 | 44,600 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 124 | 13,449 | 13,112 | - |
| 1024_hosts | hosts | china | standard | 成功 | 85 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 134 | 556 | 542 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 31 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 103 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 197 | 125,813 | 125,340 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 2356 | 214,029 | 213,763 | - |
| anti-AD | domains | china | full | 成功 | 329 | 111,114 | 110,907 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 426 | 20,320 | 2,503 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 38 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 1145 | 149,940 | 149,454 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 64,518 | 99 | 64,419 | 1.37 MB |
| lite | overseas | `lite-overseas.txt` | 66,094 | 99 | 65,995 | 1.40 MB |
| lite | all | `lite-all.txt` | 66,144 | 99 | 66,045 | 1.40 MB |
| standard | china | `standard-china.txt` | 378,360 | 123 | 378,237 | 8.41 MB |
| standard | overseas | `standard-overseas.txt` | 404,724 | 122 | 404,602 | 8.96 MB |
| standard | all | `standard-all.txt` | 405,950 | 123 | 405,827 | 8.98 MB |
| full | china | `full-china.txt` | 525,581 | 123 | 525,458 | 11.56 MB |
| full | overseas | `full-overseas.txt` | 551,114 | 122 | 550,992 | 12.13 MB |
| full | all | `full-all.txt` | 558,780 | 123 | 558,657 | 12.26 MB |
