# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-29 22:02:50 - 2026-12-29 22:02:59 (耗时: 8.57s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,481,456
- 规范化有效规则: 1,420,145
- 误判排除规则: 2,405
- 白名单规则总数: 116
- 剪枝与去重数量: 849,728

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 94 | 2,034 | 1,990 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1231 | 71,056 | 70,942 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 925 | 3,593 | 3,568 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 94 | 241,924 | 241,515 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 67 | 15,390 | 15,313 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 59 | 9,686 | 9,672 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 109 | 73,997 | 73,961 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 44 | 1,908 | 1,894 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 123 | 1,391 | 1,375 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 33 | 387 | 368 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 49 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 34 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 39 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 45 | 413 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 51 | 388 | 374 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 334 | 212,452 | 211,524 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 114 | 92,362 | 85,476 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 416 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 334 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 58 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 36 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 50 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 45 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 37 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 105 | 182 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 41 | 1,254 | 136 | - |
| EasyList China | adblock | china | standard | 成功 | 170 | 17,707 | 5,813 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 179 | 54,838 | 44,635 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 403 | 13,447 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 101 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 33 | 554 | 540 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 28 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 51 | 144 | 127 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 84 | 130,247 | 129,772 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1779 | 220,114 | 219,840 | - |
| anti-AD | domains | china | full | 成功 | 169 | 114,862 | 114,658 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 361 | 22,116 | 3,076 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 81 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 683 | 146,994 | 146,507 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 71,071 | 99 | 70,972 | 1.52 MB |
| lite | overseas | `lite-overseas.txt` | 72,643 | 99 | 72,544 | 1.55 MB |
| lite | all | `lite-all.txt` | 72,693 | 99 | 72,594 | 1.55 MB |
| standard | china | `standard-china.txt` | 386,330 | 123 | 386,207 | 8.59 MB |
| standard | overseas | `standard-overseas.txt` | 412,453 | 122 | 412,331 | 9.14 MB |
| standard | all | `standard-all.txt` | 413,671 | 123 | 413,548 | 9.16 MB |
| full | china | `full-china.txt` | 539,846 | 123 | 539,723 | 11.87 MB |
| full | overseas | `full-overseas.txt` | 562,708 | 122 | 562,586 | 12.38 MB |
| full | all | `full-all.txt` | 570,417 | 123 | 570,294 | 12.51 MB |
