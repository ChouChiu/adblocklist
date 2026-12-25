# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-25 21:09:58 - 2026-12-25 21:10:06 (耗时: 7.81s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,469,901
- 规范化有效规则: 1,409,095
- 误判排除规则: 2,389
- 白名单规则总数: 116
- 剪枝与去重数量: 843,604

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 117 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1854 | 69,733 | 69,622 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 1046 | 3,592 | 3,567 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 76 | 240,761 | 240,353 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 112 | 15,437 | 15,360 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 94 | 9,667 | 9,653 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 229 | 72,926 | 72,893 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 128 | 1,906 | 1,892 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 88 | 1,392 | 1,376 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 94 | 379 | 360 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 110 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 109 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 23 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 28 | 415 | 345 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 104 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 88 | 208,779 | 207,851 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 62 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 355 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 126 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 29 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 91 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 128 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 99 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 76 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 88 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 88 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 101 | 17,667 | 5,766 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 222 | 54,808 | 44,632 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 283 | 13,447 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 124 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 87 | 555 | 541 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 104 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 95 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 335 | 124,310 | 123,834 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 2171 | 218,044 | 217,775 | - |
| anti-AD | domains | china | full | 成功 | 445 | 112,196 | 111,993 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 483 | 21,443 | 2,866 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 43 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 116 | 147,685 | 147,200 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,750 | 99 | 69,651 | 1.49 MB |
| lite | overseas | `lite-overseas.txt` | 71,321 | 99 | 71,222 | 1.52 MB |
| lite | all | `lite-all.txt` | 71,370 | 99 | 71,271 | 1.52 MB |
| standard | china | `standard-china.txt` | 384,555 | 123 | 384,432 | 8.55 MB |
| standard | overseas | `standard-overseas.txt` | 414,044 | 122 | 413,922 | 9.16 MB |
| standard | all | `standard-all.txt` | 415,262 | 123 | 415,139 | 9.18 MB |
| full | china | `full-china.txt` | 532,815 | 123 | 532,692 | 11.72 MB |
| full | overseas | `full-overseas.txt` | 557,710 | 122 | 557,588 | 12.27 MB |
| full | all | `full-all.txt` | 565,491 | 123 | 565,368 | 12.40 MB |
