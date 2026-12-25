# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-25 11:23:00 - 2026-12-25 11:23:09 (耗时: 9.38s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,471,348
- 规范化有效规则: 1,410,569
- 误判排除规则: 2,391
- 白名单规则总数: 116
- 剪枝与去重数量: 844,701

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 107 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1749 | 69,754 | 69,642 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 1161 | 3,601 | 3,576 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 64 | 240,879 | 240,471 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 73 | 15,431 | 15,354 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 30 | 9,672 | 9,658 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 166 | 72,890 | 72,857 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 78 | 1,906 | 1,892 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 95 | 1,392 | 1,376 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 67 | 379 | 360 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 76 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 68 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 114 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 80 | 415 | 345 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 74 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 312 | 209,410 | 208,485 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 53 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 256 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 120 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 77 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 69 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 73 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 79 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 27 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 28 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 80 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 268 | 17,664 | 5,763 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 250 | 54,804 | 44,629 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 102 | 13,447 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 102 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 92 | 555 | 541 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 76 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 122 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 255 | 124,646 | 124,170 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1693 | 218,157 | 217,887 | - |
| anti-AD | domains | china | full | 成功 | 315 | 112,196 | 111,993 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 462 | 21,431 | 2,879 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 35 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 525 | 147,960 | 147,475 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,770 | 99 | 69,671 | 1.49 MB |
| lite | overseas | `lite-overseas.txt` | 71,349 | 99 | 71,250 | 1.52 MB |
| lite | all | `lite-all.txt` | 71,398 | 99 | 71,299 | 1.52 MB |
| standard | china | `standard-china.txt` | 385,080 | 123 | 384,957 | 8.57 MB |
| standard | overseas | `standard-overseas.txt` | 414,519 | 122 | 414,397 | 9.18 MB |
| standard | all | `standard-all.txt` | 415,736 | 123 | 415,613 | 9.19 MB |
| full | china | `full-china.txt` | 533,310 | 123 | 533,187 | 11.73 MB |
| full | overseas | `full-overseas.txt` | 558,091 | 122 | 557,969 | 12.28 MB |
| full | all | `full-all.txt` | 565,868 | 123 | 565,745 | 12.41 MB |
