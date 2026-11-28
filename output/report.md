# AdBlocklist 构建与审计报告

> 构建时间: 2026-11-28 22:24:50 - 2026-11-28 22:25:02 (耗时: 11.77s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,482,861
- 规范化有效规则: 1,423,746
- 误判排除规则: 2,382
- 白名单规则总数: 116
- 剪枝与去重数量: 865,405

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 57 | 1,972 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 942 | 63,724 | 63,611 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 595 | 3,587 | 3,562 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 92 | 238,617 | 238,226 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 36 | 16,643 | 16,566 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 35 | 10,712 | 10,698 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 56 | 71,390 | 71,358 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 26 | 1,956 | 1,942 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 16 | 1,409 | 1,393 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 162 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 57 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 46 | 214 | 200 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 57 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 21 | 425 | 354 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 46 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 108 | 196,123 | 195,201 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 46 | 88,511 | 81,636 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 268 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 57 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 11 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 65 | 549 | 535 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 109 | 318 | 304 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 38 | 113 | 99 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 108 | 1,864 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 57 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 38 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 111 | 17,783 | 5,887 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 116 | 54,660 | 44,579 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 359 | 13,444 | 13,111 | - |
| 1024_hosts | hosts | china | standard | 成功 | 109 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 57 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 56 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 56 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 293 | 171,382 | 170,884 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1152 | 219,317 | 219,055 | - |
| anti-AD | domains | china | full | 成功 | 318 | 110,219 | 110,011 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 294 | 19,226 | 2,228 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 33 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 396 | 146,812 | 146,332 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 63,739 | 99 | 63,640 | 1.38 MB |
| lite | overseas | `lite-overseas.txt` | 65,315 | 99 | 65,216 | 1.41 MB |
| lite | all | `lite-all.txt` | 65,364 | 99 | 65,265 | 1.41 MB |
| standard | china | `standard-china.txt` | 375,593 | 123 | 375,470 | 8.35 MB |
| standard | overseas | `standard-overseas.txt` | 385,413 | 122 | 385,291 | 8.56 MB |
| standard | all | `standard-all.txt` | 386,652 | 123 | 386,529 | 8.58 MB |
| full | china | `full-china.txt` | 537,190 | 123 | 537,067 | 11.77 MB |
| full | overseas | `full-overseas.txt` | 550,679 | 122 | 550,557 | 12.10 MB |
| full | all | `full-all.txt` | 558,341 | 123 | 558,218 | 12.23 MB |
