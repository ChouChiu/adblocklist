# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-22 11:06:10 - 2026-12-22 11:06:19 (耗时: 8.61s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,468,599
- 规范化有效规则: 1,407,899
- 误判排除规则: 2,377
- 白名单规则总数: 116
- 剪枝与去重数量: 843,176

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 74 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 978 | 69,303 | 69,192 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 642 | 3,601 | 3,576 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 69 | 239,493 | 239,091 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 32 | 15,473 | 15,396 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 32 | 9,704 | 9,690 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 56 | 72,330 | 72,298 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 26 | 1,906 | 1,892 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 26 | 1,395 | 1,379 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 56 | 379 | 360 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 168 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 30 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 34 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 73 | 415 | 345 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 40 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 119 | 208,685 | 207,761 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 48 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 240 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 89 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 73 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 73 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 108 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 25 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 57 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 73 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 25 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 120 | 18,009 | 6,109 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 132 | 54,779 | 44,618 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 314 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 89 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 29 | 555 | 541 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 28 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 56 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 54 | 125,361 | 124,885 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1343 | 217,194 | 216,927 | - |
| anti-AD | domains | china | full | 成功 | 339 | 111,219 | 111,017 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 377 | 21,261 | 2,761 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 73 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 341 | 149,328 | 148,842 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,320 | 99 | 69,221 | 1.48 MB |
| lite | overseas | `lite-overseas.txt` | 70,900 | 99 | 70,801 | 1.51 MB |
| lite | all | `lite-all.txt` | 70,949 | 99 | 70,850 | 1.51 MB |
| standard | china | `standard-china.txt` | 383,196 | 123 | 383,073 | 8.52 MB |
| standard | overseas | `standard-overseas.txt` | 411,600 | 122 | 411,478 | 9.11 MB |
| standard | all | `standard-all.txt` | 412,816 | 123 | 412,693 | 9.13 MB |
| full | china | `full-china.txt` | 532,262 | 123 | 532,139 | 11.71 MB |
| full | overseas | `full-overseas.txt` | 557,021 | 122 | 556,899 | 12.26 MB |
| full | all | `full-all.txt` | 564,723 | 123 | 564,600 | 12.39 MB |
