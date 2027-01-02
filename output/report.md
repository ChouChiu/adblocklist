# AdBlocklist 构建与审计报告

> 构建时间: 2027-01-02 11:10:08 - 2027-01-02 11:10:20 (耗时: 11.74s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,475,519
- 规范化有效规则: 1,414,072
- 误判排除规则: 2,390
- 白名单规则总数: 116
- 剪枝与去重数量: 841,210

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 65 | 2,056 | 2,014 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1496 | 70,892 | 70,778 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 1168 | 3,593 | 3,568 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 107 | 239,977 | 239,572 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 26 | 15,442 | 15,365 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 29 | 9,705 | 9,691 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 119 | 74,979 | 74,943 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 24 | 1,876 | 1,862 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 29 | 1,390 | 1,374 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 90 | 387 | 368 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 76 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 91 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 23 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 75 | 413 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 78 | 386 | 372 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 144 | 213,875 | 212,947 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 40 | 92,755 | 85,869 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 363 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 129 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 20 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 69 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 119 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 68 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 125 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 70 | 182 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 109 | 1,254 | 136 | - |
| EasyList China | adblock | china | standard | 成功 | 88 | 17,738 | 5,858 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 107 | 54,848 | 44,641 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 108 | 13,448 | 13,111 | - |
| 1024_hosts | hosts | china | standard | 成功 | 108 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 77 | 553 | 539 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 108 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 108 | 144 | 127 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 237 | 129,762 | 129,292 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1858 | 212,606 | 212,333 | - |
| anti-AD | domains | china | full | 成功 | 124 | 116,587 | 116,383 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 485 | 22,342 | 3,143 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 33 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 469 | 146,313 | 145,827 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 70,920 | 99 | 70,821 | 1.52 MB |
| lite | overseas | `lite-overseas.txt` | 72,479 | 99 | 72,380 | 1.55 MB |
| lite | all | `lite-all.txt` | 72,543 | 99 | 72,444 | 1.55 MB |
| standard | china | `standard-china.txt` | 387,095 | 123 | 386,972 | 8.62 MB |
| standard | overseas | `standard-overseas.txt` | 414,473 | 122 | 414,351 | 9.19 MB |
| standard | all | `standard-all.txt` | 415,704 | 123 | 415,581 | 9.21 MB |
| full | china | `full-china.txt` | 542,580 | 123 | 542,457 | 11.93 MB |
| full | overseas | `full-overseas.txt` | 565,134 | 122 | 565,012 | 12.43 MB |
| full | all | `full-all.txt` | 572,862 | 123 | 572,739 | 12.56 MB |
