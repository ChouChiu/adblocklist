# AdBlocklist 构建与审计报告

> 构建时间: 2026-11-29 13:00:36 - 2026-11-29 13:00:48 (耗时: 11.49s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,482,436
- 规范化有效规则: 1,423,287
- 误判排除规则: 2,375
- 白名单规则总数: 116
- 剪枝与去重数量: 863,693

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 79 | 1,972 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1192 | 63,919 | 63,806 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 3447 | 3,590 | 3,565 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 134 | 238,880 | 238,493 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 65 | 16,617 | 16,540 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 47 | 10,712 | 10,698 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 70 | 71,595 | 71,563 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 48 | 1,955 | 1,941 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 30 | 1,419 | 1,403 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 79 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 79 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 36 | 214 | 200 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 43 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 35 | 425 | 354 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 35 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 149 | 196,333 | 195,411 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 79 | 88,511 | 81,636 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 401 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 236 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 35 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 79 | 549 | 535 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 107 | 318 | 304 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 50 | 113 | 99 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 53 | 1,864 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 149 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 79 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 336 | 17,793 | 5,897 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 365 | 54,663 | 44,579 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 151 | 13,443 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 43 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 61 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 40 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 31 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 169 | 172,195 | 171,697 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1414 | 219,266 | 219,004 | - |
| anti-AD | domains | china | full | 成功 | 474 | 108,133 | 107,928 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 484 | 19,280 | 2,244 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 51 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 645 | 146,786 | 146,306 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 63,934 | 99 | 63,835 | 1.38 MB |
| lite | overseas | `lite-overseas.txt` | 65,511 | 99 | 65,412 | 1.41 MB |
| lite | all | `lite-all.txt` | 65,560 | 99 | 65,461 | 1.41 MB |
| standard | china | `standard-china.txt` | 375,970 | 123 | 375,847 | 8.36 MB |
| standard | overseas | `standard-overseas.txt` | 386,078 | 122 | 385,956 | 8.57 MB |
| standard | all | `standard-all.txt` | 387,318 | 123 | 387,195 | 8.59 MB |
| full | china | `full-china.txt` | 538,559 | 123 | 538,436 | 11.79 MB |
| full | overseas | `full-overseas.txt` | 551,942 | 122 | 551,820 | 12.12 MB |
| full | all | `full-all.txt` | 559,594 | 123 | 559,471 | 12.25 MB |
