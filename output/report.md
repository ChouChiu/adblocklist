# AdBlocklist 构建与审计报告

> 构建时间: 2027-01-01 21:59:54 - 2027-01-01 22:00:02 (耗时: 7.97s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,476,934
- 规范化有效规则: 1,415,479
- 误判排除规则: 2,390
- 白名单规则总数: 116
- 剪枝与去重数量: 842,930

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 9 | 2,056 | 2,014 | - |
| OISD (Small) | adblock | all | lite | 成功 | 991 | 70,712 | 70,598 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 665 | 3,593 | 3,568 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 68 | 241,776 | 241,371 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 69 | 15,441 | 15,364 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 44 | 9,688 | 9,674 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 206 | 74,816 | 74,780 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 70 | 1,876 | 1,862 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 34 | 1,391 | 1,375 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 26 | 387 | 368 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 30 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 31 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 26 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 29 | 413 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 27 | 388 | 374 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 307 | 213,640 | 212,712 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 58 | 92,755 | 85,869 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 368 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 201 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 32 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 25 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 28 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 29 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 29 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 81 | 182 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 74 | 1,254 | 136 | - |
| EasyList China | adblock | china | standard | 成功 | 317 | 17,724 | 5,844 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 377 | 54,843 | 44,638 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 74 | 13,447 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 79 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 30 | 554 | 540 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 40 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 82 | 144 | 127 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 62 | 130,203 | 129,733 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1192 | 212,357 | 212,084 | - |
| anti-AD | domains | china | full | 成功 | 220 | 116,283 | 116,079 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 166 | 22,359 | 3,150 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 36 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 393 | 146,636 | 146,150 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 70,740 | 99 | 70,641 | 1.52 MB |
| lite | overseas | `lite-overseas.txt` | 72,299 | 99 | 72,200 | 1.54 MB |
| lite | all | `lite-all.txt` | 72,363 | 99 | 72,264 | 1.55 MB |
| standard | china | `standard-china.txt` | 386,735 | 123 | 386,612 | 8.61 MB |
| standard | overseas | `standard-overseas.txt` | 413,967 | 122 | 413,845 | 9.18 MB |
| standard | all | `standard-all.txt` | 415,196 | 123 | 415,073 | 9.20 MB |
| full | china | `full-china.txt` | 542,339 | 123 | 542,216 | 11.92 MB |
| full | overseas | `full-overseas.txt` | 564,813 | 122 | 564,691 | 12.42 MB |
| full | all | `full-all.txt` | 572,549 | 123 | 572,426 | 12.55 MB |
