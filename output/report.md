# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-04 13:51:59 - 2026-12-04 13:52:08 (耗时: 9.19s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,446,150
- 规范化有效规则: 1,386,655
- 误判排除规则: 2,357
- 白名单规则总数: 116
- 剪枝与去重数量: 830,116

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 48 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1215 | 64,126 | 64,014 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 3235 | 3,595 | 3,570 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 115 | 230,120 | 229,727 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 116 | 16,468 | 16,391 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 55 | 10,657 | 10,643 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 86 | 71,812 | 71,780 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 37 | 1,959 | 1,945 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 35 | 1,428 | 1,412 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 91 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 86 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 79 | 214 | 200 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 42 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 86 | 425 | 354 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 96 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 155 | 199,594 | 198,673 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 91 | 87,439 | 80,561 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 415 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 258 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 119 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 94 | 549 | 535 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 98 | 318 | 304 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 92 | 113 | 99 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 116 | 1,864 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 117 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 96 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 402 | 17,844 | 5,945 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 267 | 54,686 | 44,584 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 191 | 13,444 | 13,111 | - |
| 1024_hosts | hosts | china | standard | 成功 | 115 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 86 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 91 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 60 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 399 | 148,383 | 147,906 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1468 | 213,330 | 213,071 | - |
| anti-AD | domains | china | full | 成功 | 638 | 108,153 | 107,949 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 451 | 19,690 | 2,311 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 47 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 597 | 146,078 | 145,596 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 64,142 | 99 | 64,043 | 1.39 MB |
| lite | overseas | `lite-overseas.txt` | 65,725 | 99 | 65,626 | 1.42 MB |
| lite | all | `lite-all.txt` | 65,774 | 99 | 65,675 | 1.42 MB |
| standard | china | `standard-china.txt` | 371,724 | 123 | 371,601 | 8.28 MB |
| standard | overseas | `standard-overseas.txt` | 393,705 | 122 | 393,583 | 8.74 MB |
| standard | all | `standard-all.txt` | 394,941 | 123 | 394,818 | 8.75 MB |
| full | china | `full-china.txt` | 528,727 | 123 | 528,604 | 11.59 MB |
| full | overseas | `full-overseas.txt` | 548,870 | 122 | 548,748 | 12.05 MB |
| full | all | `full-all.txt` | 556,539 | 123 | 556,416 | 12.18 MB |
