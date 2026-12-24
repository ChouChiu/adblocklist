# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-24 21:06:23 - 2026-12-24 21:06:32 (耗时: 9.09s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,471,312
- 规范化有效规则: 1,410,512
- 误判排除规则: 2,389
- 白名单规则总数: 116
- 剪枝与去重数量: 844,636

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 79 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1703 | 69,706 | 69,595 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 1162 | 3,601 | 3,576 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 136 | 240,965 | 240,557 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 86 | 15,442 | 15,365 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 80 | 9,679 | 9,665 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 357 | 72,798 | 72,765 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 81 | 1,906 | 1,892 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 80 | 1,391 | 1,375 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 147 | 379 | 360 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 110 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 109 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 86 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 72 | 415 | 345 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 112 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 144 | 209,221 | 208,296 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 61 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 559 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 118 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 80 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 103 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 92 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 116 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 97 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 120 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 100 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 53 | 17,655 | 5,756 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 69 | 54,790 | 44,620 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 148 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 109 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 114 | 555 | 541 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 95 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 147 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 371 | 124,867 | 124,391 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 2449 | 218,047 | 217,778 | - |
| anti-AD | domains | china | full | 成功 | 353 | 112,196 | 111,993 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 452 | 21,461 | 2,879 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 40 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 147 | 148,029 | 147,544 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,723 | 99 | 69,624 | 1.49 MB |
| lite | overseas | `lite-overseas.txt` | 71,302 | 99 | 71,203 | 1.52 MB |
| lite | all | `lite-all.txt` | 71,351 | 99 | 71,252 | 1.52 MB |
| standard | china | `standard-china.txt` | 385,032 | 123 | 384,909 | 8.56 MB |
| standard | overseas | `standard-overseas.txt` | 414,182 | 122 | 414,060 | 9.17 MB |
| standard | all | `standard-all.txt` | 415,399 | 123 | 415,276 | 9.19 MB |
| full | china | `full-china.txt` | 533,226 | 123 | 533,103 | 11.73 MB |
| full | overseas | `full-overseas.txt` | 558,101 | 122 | 557,979 | 12.28 MB |
| full | all | `full-all.txt` | 565,876 | 123 | 565,753 | 12.41 MB |
