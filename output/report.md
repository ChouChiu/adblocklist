# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-19 19:36:03 - 2026-12-19 19:36:12 (耗时: 9.43s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,465,207
- 规范化有效规则: 1,404,876
- 误判排除规则: 2,370
- 白名单规则总数: 116
- 剪枝与去重数量: 840,967

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 57 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1220 | 69,436 | 69,325 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 739 | 3,601 | 3,576 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 51 | 235,881 | 235,483 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 21 | 15,451 | 15,374 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 32 | 9,655 | 9,641 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 32 | 71,626 | 71,594 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 18 | 1,901 | 1,887 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 21 | 1,397 | 1,381 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 71 | 378 | 359 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 51 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 38 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 66 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 37 | 415 | 345 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 66 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 66 | 207,679 | 206,755 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 37 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 409 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 230 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 14 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 39 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 37 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 51 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 51 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 71 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 77 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 296 | 17,981 | 6,082 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 292 | 54,768 | 44,614 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 134 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 51 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 37 | 555 | 541 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 20 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 36 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 208 | 125,834 | 125,361 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1337 | 218,921 | 218,655 | - |
| anti-AD | domains | china | full | 成功 | 366 | 110,312 | 110,108 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 417 | 20,803 | 2,658 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 17 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 811 | 150,404 | 149,918 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,454 | 99 | 69,355 | 1.49 MB |
| lite | overseas | `lite-overseas.txt` | 71,030 | 99 | 70,931 | 1.52 MB |
| lite | all | `lite-all.txt` | 71,080 | 99 | 70,981 | 1.52 MB |
| standard | china | `standard-china.txt` | 380,169 | 123 | 380,046 | 8.46 MB |
| standard | overseas | `standard-overseas.txt` | 408,685 | 122 | 408,563 | 9.06 MB |
| standard | all | `standard-all.txt` | 409,914 | 123 | 409,791 | 9.08 MB |
| full | china | `full-china.txt` | 529,602 | 123 | 529,479 | 11.66 MB |
| full | overseas | `full-overseas.txt` | 556,230 | 122 | 556,108 | 12.24 MB |
| full | all | `full-all.txt` | 563,909 | 123 | 563,786 | 12.37 MB |
