# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-19 09:54:12 - 2026-12-19 09:54:24 (耗时: 12.27s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,465,148
- 规范化有效规则: 1,404,848
- 误判排除规则: 2,368
- 白名单规则总数: 116
- 剪枝与去重数量: 840,800

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 104 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1651 | 69,438 | 69,327 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 3140 | 3,601 | 3,576 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 87 | 235,899 | 235,500 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 46 | 15,447 | 15,370 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 66 | 9,648 | 9,634 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 122 | 71,582 | 71,550 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 92 | 1,901 | 1,887 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 67 | 1,397 | 1,381 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 97 | 378 | 359 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 92 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 119 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 115 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 123 | 415 | 345 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 103 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 66 | 207,548 | 206,624 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 92 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 203 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 148 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 123 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 94 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 113 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 120 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 92 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 38 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 67 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 109 | 17,981 | 6,082 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 151 | 54,767 | 44,614 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 217 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 124 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 127 | 555 | 541 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 91 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 153 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 500 | 126,014 | 125,541 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 2103 | 218,602 | 218,337 | - |
| anti-AD | domains | china | full | 成功 | 306 | 110,312 | 110,108 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 614 | 20,741 | 2,625 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 66 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 578 | 150,713 | 150,228 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,456 | 99 | 69,357 | 1.49 MB |
| lite | overseas | `lite-overseas.txt` | 71,032 | 99 | 70,933 | 1.52 MB |
| lite | all | `lite-all.txt` | 71,082 | 99 | 70,983 | 1.52 MB |
| standard | china | `standard-china.txt` | 380,055 | 123 | 379,932 | 8.46 MB |
| standard | overseas | `standard-overseas.txt` | 408,525 | 122 | 408,403 | 9.05 MB |
| standard | all | `standard-all.txt` | 409,758 | 123 | 409,635 | 9.07 MB |
| full | china | `full-china.txt` | 529,757 | 123 | 529,634 | 11.66 MB |
| full | overseas | `full-overseas.txt` | 556,366 | 122 | 556,244 | 12.25 MB |
| full | all | `full-all.txt` | 564,048 | 123 | 563,925 | 12.37 MB |
