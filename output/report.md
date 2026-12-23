# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-23 11:14:38 - 2026-12-23 11:14:48 (耗时: 9.39s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,469,996
- 规范化有效规则: 1,409,258
- 误判排除规则: 2,382
- 白名单规则总数: 116
- 剪枝与去重数量: 843,936

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 8 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1518 | 69,605 | 69,494 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 1062 | 3,601 | 3,576 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 57 | 239,613 | 239,210 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 106 | 15,468 | 15,391 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 35 | 9,695 | 9,681 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 42 | 72,483 | 72,451 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 75 | 1,904 | 1,890 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 95 | 1,392 | 1,376 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 101 | 379 | 360 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 98 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 23 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 75 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 113 | 415 | 345 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 21 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 86 | 208,691 | 207,767 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 45 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 333 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 152 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 20 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 97 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 109 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 79 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 111 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 129 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 92 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 128 | 17,637 | 5,741 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 129 | 54,780 | 44,617 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 125 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 125 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 109 | 555 | 541 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 23 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 103 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 242 | 125,260 | 124,784 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1703 | 217,755 | 217,486 | - |
| anti-AD | domains | china | full | 成功 | 418 | 112,196 | 111,993 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 642 | 21,384 | 2,847 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 33 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 550 | 148,974 | 148,489 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,622 | 99 | 69,523 | 1.49 MB |
| lite | overseas | `lite-overseas.txt` | 71,201 | 99 | 71,102 | 1.52 MB |
| lite | all | `lite-all.txt` | 71,250 | 99 | 71,151 | 1.52 MB |
| standard | china | `standard-china.txt` | 383,545 | 123 | 383,422 | 8.53 MB |
| standard | overseas | `standard-overseas.txt` | 412,304 | 122 | 412,182 | 9.13 MB |
| standard | all | `standard-all.txt` | 413,520 | 123 | 413,397 | 9.15 MB |
| full | china | `full-china.txt` | 532,801 | 123 | 532,678 | 11.72 MB |
| full | overseas | `full-overseas.txt` | 557,564 | 122 | 557,442 | 12.27 MB |
| full | all | `full-all.txt` | 565,322 | 123 | 565,199 | 12.40 MB |
