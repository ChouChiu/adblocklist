# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-18 20:22:36 - 2026-12-18 20:22:46 (耗时: 9.88s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,465,722
- 规范化有效规则: 1,405,489
- 误判排除规则: 2,369
- 白名单规则总数: 116
- 剪枝与去重数量: 841,372

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 8 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1496 | 69,236 | 69,125 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 897 | 3,601 | 3,576 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 70 | 236,511 | 236,112 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 73 | 15,457 | 15,380 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 26 | 9,640 | 9,626 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 196 | 71,373 | 71,341 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 28 | 1,901 | 1,887 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 29 | 1,395 | 1,379 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 103 | 378 | 359 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 80 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 113 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 102 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 73 | 414 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 73 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 98 | 207,353 | 206,429 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 54 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 354 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 102 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 21 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 77 | 528 | 514 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 74 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 102 | 112 | 98 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 77 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 102 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 22 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 86 | 17,979 | 6,073 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 102 | 54,762 | 44,610 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 195 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 28 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 72 | 556 | 542 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 69 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 102 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 377 | 126,381 | 125,907 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1855 | 218,846 | 218,581 | - |
| anti-AD | domains | china | full | 成功 | 246 | 110,312 | 110,108 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 575 | 20,665 | 2,614 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 35 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 557 | 150,828 | 150,343 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,254 | 99 | 69,155 | 1.48 MB |
| lite | overseas | `lite-overseas.txt` | 70,830 | 99 | 70,731 | 1.51 MB |
| lite | all | `lite-all.txt` | 70,880 | 99 | 70,781 | 1.51 MB |
| standard | china | `standard-china.txt` | 380,033 | 123 | 379,910 | 8.46 MB |
| standard | overseas | `standard-overseas.txt` | 408,098 | 122 | 407,976 | 9.04 MB |
| standard | all | `standard-all.txt` | 409,328 | 123 | 409,205 | 9.06 MB |
| full | china | `full-china.txt` | 529,814 | 123 | 529,691 | 11.66 MB |
| full | overseas | `full-overseas.txt` | 556,436 | 122 | 556,314 | 12.25 MB |
| full | all | `full-all.txt` | 564,117 | 123 | 563,994 | 12.37 MB |
