# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-27 20:27:16 - 2026-12-27 20:27:27 (耗时: 11.52s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 28
- 拉取失败数: 11
- 原始行总数: 1,317,700
- 规范化有效规则: 1,258,584
- 误判排除规则: 1,852
- 白名单规则总数: 116
- 剪枝与去重数量: 731,887

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 2156 | 1,998 | 1,954 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1603 | 70,229 | 70,115 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 1087 | 3,592 | 3,567 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 87 | 239,289 | 238,884 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 失败 | 3049 | 0 | 0 | HTTP 503 Backend.max_conn reached |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 3902 | 9,677 | 9,663 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 61 | 73,461 | 73,425 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 失败 | 3051 | 0 | 0 | HTTP 503 Backend.max_conn reached |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 663 | 1,391 | 1,375 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 3306 | 378 | 359 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 3752 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 失败 | 3049 | 0 | 0 | HTTP 503 Backend.max_conn reached |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 798 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 1006 | 413 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 失败 | 3049 | 0 | 0 | HTTP 503 Backend.max_conn reached |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 237 | 209,602 | 208,674 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 65 | 92,885 | 86,001 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 278 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 390 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 3681 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 770 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 失败 | 3049 | 0 | 0 | HTTP 503 Backend.max_conn reached |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 失败 | 3051 | 0 | 0 | HTTP 503 Backend.max_conn reached |
| CJX's Annoyance List | adblock | china | standard | 成功 | 949 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 失败 | 3049 | 0 | 0 | HTTP 503 Backend.max_conn reached |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 失败 | 3048 | 0 | 0 | HTTP 503 Backend.max_conn reached |
| EasyList China | adblock | china | standard | 成功 | 1729 | 17,682 | 5,788 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 1932 | 54,826 | 44,635 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 105 | 13,447 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 失败 | 3052 | 0 | 0 | HTTP 503 Backend.max_conn reached |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 失败 | 3053 | 0 | 0 | HTTP 503 Backend.max_conn reached |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 3726 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 3714 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 失败 | 3054 | 0 | 0 | HTTP 503 Backend.max_conn reached |
| OISD (Big) | adblock | overseas | full | 成功 | 1875 | 218,798 | 218,525 | - |
| anti-AD | domains | china | full | 成功 | 378 | 113,047 | 112,850 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 554 | 21,828 | 3,030 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 50 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 732 | 146,870 | 146,383 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 70,244 | 99 | 70,145 | 1.50 MB |
| lite | overseas | `lite-overseas.txt` | 71,814 | 99 | 71,715 | 1.53 MB |
| lite | all | `lite-all.txt` | 71,864 | 99 | 71,765 | 1.53 MB |
| standard | china | `standard-china.txt` | 366,434 | 122 | 366,312 | 8.21 MB |
| standard | overseas | `standard-overseas.txt` | 393,882 | 122 | 393,760 | 8.78 MB |
| standard | all | `standard-all.txt` | 393,826 | 122 | 393,704 | 8.78 MB |
| full | china | `full-china.txt` | 482,075 | 122 | 481,953 | 10.74 MB |
| full | overseas | `full-overseas.txt` | 519,952 | 122 | 519,830 | 11.55 MB |
| full | all | `full-all.txt` | 526,697 | 122 | 526,575 | 11.66 MB |
