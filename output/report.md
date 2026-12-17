# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-17 10:49:42 - 2026-12-17 10:49:53 (耗时: 11.19s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,464,460
- 规范化有效规则: 1,404,309
- 误判排除规则: 2,368
- 白名单规则总数: 116
- 剪枝与去重数量: 840,730

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 145 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1516 | 69,355 | 69,244 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 770 | 3,602 | 3,577 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 124 | 236,675 | 236,278 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 46 | 15,415 | 15,338 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 57 | 9,636 | 9,622 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 72 | 71,094 | 71,062 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 42 | 1,901 | 1,887 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 32 | 1,396 | 1,380 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 143 | 378 | 359 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 99 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 143 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 41 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 99 | 414 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 55 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 142 | 206,854 | 205,931 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 129 | 97,589 | 90,707 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 304 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 143 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 142 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 143 | 528 | 514 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 143 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 35 | 112 | 98 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 143 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 143 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 37 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 324 | 17,966 | 6,060 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 162 | 54,750 | 44,608 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 407 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 143 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 143 | 556 | 542 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 34 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 43 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 98 | 126,298 | 125,826 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1505 | 218,986 | 218,720 | - |
| anti-AD | domains | china | full | 成功 | 403 | 110,312 | 110,108 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 490 | 20,532 | 2,550 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 49 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 573 | 151,426 | 150,940 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,373 | 99 | 69,274 | 1.49 MB |
| lite | overseas | `lite-overseas.txt` | 70,950 | 99 | 70,851 | 1.52 MB |
| lite | all | `lite-all.txt` | 71,000 | 99 | 70,901 | 1.52 MB |
| standard | china | `standard-china.txt` | 379,896 | 123 | 379,773 | 8.45 MB |
| standard | overseas | `standard-overseas.txt` | 408,068 | 122 | 407,946 | 9.04 MB |
| standard | all | `standard-all.txt` | 409,298 | 123 | 409,175 | 9.06 MB |
| full | china | `full-china.txt` | 529,345 | 123 | 529,222 | 11.65 MB |
| full | overseas | `full-overseas.txt` | 555,904 | 122 | 555,782 | 12.24 MB |
| full | all | `full-all.txt` | 563,579 | 123 | 563,456 | 12.36 MB |
