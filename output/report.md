# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-28 12:51:46 - 2026-12-28 12:51:54 (耗时: 8.22s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,475,241
- 规范化有效规则: 1,414,014
- 误判排除规则: 2,395
- 白名单规则总数: 116
- 剪枝与去重数量: 846,354

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 103 | 1,998 | 1,954 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1389 | 70,722 | 70,608 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 884 | 3,592 | 3,567 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 98 | 240,244 | 239,839 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 52 | 15,399 | 15,322 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 52 | 9,689 | 9,675 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 100 | 73,689 | 73,653 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 26 | 1,908 | 1,894 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 73 | 1,391 | 1,375 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 68 | 378 | 359 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 80 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 214 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 103 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 65 | 413 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 111 | 388 | 374 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 128 | 210,340 | 209,412 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 103 | 92,885 | 86,001 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 536 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 462 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 105 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 109 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 110 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 118 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 103 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 114 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 71 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 540 | 17,690 | 5,796 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 559 | 54,827 | 44,635 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 392 | 13,447 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 128 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 108 | 554 | 540 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 103 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 103 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 345 | 130,551 | 130,076 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1683 | 219,456 | 219,182 | - |
| anti-AD | domains | china | full | 成功 | 386 | 113,047 | 112,850 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 323 | 22,046 | 3,061 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 62 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 440 | 146,996 | 146,509 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 70,737 | 99 | 70,638 | 1.52 MB |
| lite | overseas | `lite-overseas.txt` | 72,307 | 99 | 72,208 | 1.55 MB |
| lite | all | `lite-all.txt` | 72,357 | 99 | 72,258 | 1.55 MB |
| standard | china | `standard-china.txt` | 384,170 | 123 | 384,047 | 8.54 MB |
| standard | overseas | `standard-overseas.txt` | 410,365 | 122 | 410,243 | 9.09 MB |
| standard | all | `standard-all.txt` | 411,584 | 123 | 411,461 | 9.11 MB |
| full | china | `full-china.txt` | 537,189 | 123 | 537,066 | 11.81 MB |
| full | overseas | `full-overseas.txt` | 559,945 | 122 | 559,823 | 12.31 MB |
| full | all | `full-all.txt` | 567,660 | 123 | 567,537 | 12.44 MB |
