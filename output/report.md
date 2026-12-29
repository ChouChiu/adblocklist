# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-29 00:30:12 - 2026-12-29 00:30:20 (耗时: 8.21s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,477,880
- 规范化有效规则: 1,416,648
- 误判排除规则: 2,399
- 白名单规则总数: 116
- 剪枝与去重数量: 846,989

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 9 | 2,034 | 1,990 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1093 | 70,694 | 70,580 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 853 | 3,592 | 3,567 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 68 | 241,687 | 241,279 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 38 | 15,396 | 15,319 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 32 | 9,690 | 9,676 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 55 | 73,818 | 73,782 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 31 | 1,908 | 1,894 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 25 | 1,391 | 1,375 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 27 | 387 | 368 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 55 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 24 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 29 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 55 | 413 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 29 | 388 | 374 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 72 | 212,064 | 211,137 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 54 | 92,362 | 85,476 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 277 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 102 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 59 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 93 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 56 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 30 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 32 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 75 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 57 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 167 | 17,695 | 5,801 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 156 | 54,827 | 44,635 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 433 | 13,447 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 73 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 73 | 554 | 540 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 25 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 38 | 144 | 127 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 49 | 130,366 | 129,891 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1325 | 219,488 | 219,213 | - |
| anti-AD | domains | china | full | 成功 | 164 | 113,047 | 112,850 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 478 | 22,046 | 3,061 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 40 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 369 | 146,996 | 146,509 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 70,714 | 99 | 70,615 | 1.52 MB |
| lite | overseas | `lite-overseas.txt` | 72,280 | 99 | 72,181 | 1.55 MB |
| lite | all | `lite-all.txt` | 72,335 | 99 | 72,236 | 1.55 MB |
| standard | china | `standard-china.txt` | 385,887 | 123 | 385,764 | 8.58 MB |
| standard | overseas | `standard-overseas.txt` | 411,926 | 122 | 411,804 | 9.13 MB |
| standard | all | `standard-all.txt` | 413,146 | 123 | 413,023 | 9.15 MB |
| full | china | `full-china.txt` | 539,171 | 123 | 539,048 | 11.86 MB |
| full | overseas | `full-overseas.txt` | 561,943 | 122 | 561,821 | 12.36 MB |
| full | all | `full-all.txt` | 569,659 | 123 | 569,536 | 12.49 MB |
