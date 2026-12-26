# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-26 10:50:53 - 2026-12-26 10:51:03 (耗时: 9.60s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,472,987
- 规范化有效规则: 1,412,146
- 误判排除规则: 2,388
- 白名单规则总数: 116
- 剪枝与去重数量: 846,150

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 70 | 1,998 | 1,954 | - |
| OISD (Small) | adblock | all | lite | 成功 | 990 | 69,831 | 69,717 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 730 | 3,592 | 3,567 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 69 | 241,455 | 241,053 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 31 | 15,416 | 15,339 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 38 | 9,684 | 9,670 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 54 | 73,115 | 73,079 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 23 | 1,906 | 1,892 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 33 | 1,392 | 1,376 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 76 | 378 | 359 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 35 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 29 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 26 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 26 | 413 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 26 | 388 | 374 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 125 | 209,006 | 208,078 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 60 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 184 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 243 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 35 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 69 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 69 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 69 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 26 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 69 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 69 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 97 | 17,677 | 5,776 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 112 | 54,817 | 44,635 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 125 | 13,447 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 69 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 23 | 554 | 540 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 69 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 69 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 199 | 124,798 | 124,322 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1283 | 218,438 | 218,166 | - |
| anti-AD | domains | china | full | 成功 | 287 | 113,047 | 112,850 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 207 | 21,589 | 2,979 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 33 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 523 | 147,646 | 147,161 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,855 | 99 | 69,756 | 1.50 MB |
| lite | overseas | `lite-overseas.txt` | 71,416 | 99 | 71,317 | 1.53 MB |
| lite | all | `lite-all.txt` | 71,475 | 99 | 71,376 | 1.53 MB |
| standard | china | `standard-china.txt` | 385,316 | 123 | 385,193 | 8.57 MB |
| standard | overseas | `standard-overseas.txt` | 415,049 | 122 | 414,927 | 9.18 MB |
| standard | all | `standard-all.txt` | 416,268 | 123 | 416,145 | 9.20 MB |
| full | china | `full-china.txt` | 533,498 | 123 | 533,375 | 11.73 MB |
| full | overseas | `full-overseas.txt` | 558,287 | 122 | 558,165 | 12.28 MB |
| full | all | `full-all.txt` | 565,996 | 123 | 565,873 | 12.40 MB |
