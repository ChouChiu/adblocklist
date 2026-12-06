# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-06 12:58:06 - 2026-12-06 12:58:18 (耗时: 12.05s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,439,975
- 规范化有效规则: 1,380,371
- 误判排除规则: 2,367
- 白名单规则总数: 116
- 剪枝与去重数量: 823,963

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 115 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1657 | 64,654 | 64,542 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 3207 | 3,600 | 3,575 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 72 | 235,061 | 234,660 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 115 | 16,442 | 16,365 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 21 | 10,510 | 10,496 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 298 | 72,035 | 72,003 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 92 | 1,961 | 1,947 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 22 | 1,429 | 1,413 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 115 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 115 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 119 | 213 | 199 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 87 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 115 | 420 | 349 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 115 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 114 | 200,293 | 199,372 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 39 | 87,439 | 80,561 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 502 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 425 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 371 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 114 | 549 | 535 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 114 | 319 | 305 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 77 | 113 | 99 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 310 | 1,853 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 126 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 114 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 342 | 17,869 | 5,970 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 416 | 54,711 | 44,585 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 132 | 13,444 | 13,111 | - |
| 1024_hosts | hosts | china | standard | 成功 | 130 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 80 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 116 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 319 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 442 | 133,863 | 133,392 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1690 | 214,066 | 213,802 | - |
| anti-AD | domains | china | full | 成功 | 496 | 108,789 | 108,584 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 677 | 19,805 | 2,339 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 79 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 708 | 146,676 | 146,193 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 64,670 | 99 | 64,571 | 1.40 MB |
| lite | overseas | `lite-overseas.txt` | 66,256 | 99 | 66,157 | 1.43 MB |
| lite | all | `lite-all.txt` | 66,305 | 99 | 66,206 | 1.43 MB |
| standard | china | `standard-china.txt` | 376,918 | 123 | 376,795 | 8.38 MB |
| standard | overseas | `standard-overseas.txt` | 399,221 | 122 | 399,099 | 8.84 MB |
| standard | all | `standard-all.txt` | 400,451 | 123 | 400,328 | 8.86 MB |
| full | china | `full-china.txt` | 526,845 | 123 | 526,722 | 11.56 MB |
| full | overseas | `full-overseas.txt` | 548,769 | 122 | 548,647 | 12.05 MB |
| full | all | `full-all.txt` | 556,408 | 123 | 556,285 | 12.18 MB |
