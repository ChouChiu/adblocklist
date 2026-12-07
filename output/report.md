# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-07 14:49:25 - 2026-12-07 14:49:35 (耗时: 9.92s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,427,378
- 规范化有效规则: 1,367,717
- 误判排除规则: 2,356
- 白名单规则总数: 116
- 剪枝与去重数量: 822,941

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 103 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1459 | 64,894 | 64,782 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 810 | 3,600 | 3,575 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 172 | 219,649 | 219,264 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 80 | 16,427 | 16,350 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 82 | 10,515 | 10,501 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 142 | 72,228 | 72,196 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 143 | 1,960 | 1,946 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 58 | 1,430 | 1,414 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 116 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 109 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 65 | 213 | 199 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 56 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 92 | 420 | 349 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 143 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 198 | 200,684 | 199,763 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 131 | 87,439 | 80,561 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 259 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 83 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 143 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 143 | 549 | 535 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 143 | 319 | 305 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 93 | 113 | 99 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 100 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 171 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 99 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 243 | 17,881 | 5,982 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 261 | 54,711 | 44,584 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 437 | 13,444 | 13,111 | - |
| 1024_hosts | hosts | china | standard | 成功 | 143 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 61 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 143 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 61 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 586 | 135,118 | 134,647 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1703 | 214,415 | 214,149 | - |
| anti-AD | domains | china | full | 成功 | 657 | 108,789 | 108,584 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 611 | 19,912 | 2,377 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 133 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 679 | 146,953 | 146,470 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 64,910 | 99 | 64,811 | 1.40 MB |
| lite | overseas | `lite-overseas.txt` | 66,496 | 99 | 66,397 | 1.43 MB |
| lite | all | `lite-all.txt` | 66,545 | 99 | 66,446 | 1.43 MB |
| standard | china | `standard-china.txt` | 362,460 | 123 | 362,337 | 8.01 MB |
| standard | overseas | `standard-overseas.txt` | 384,984 | 122 | 384,862 | 8.48 MB |
| standard | all | `standard-all.txt` | 386,249 | 123 | 386,126 | 8.50 MB |
| full | china | `full-china.txt` | 514,366 | 123 | 514,243 | 11.23 MB |
| full | overseas | `full-overseas.txt` | 537,114 | 122 | 536,992 | 11.74 MB |
| full | all | `full-all.txt` | 544,776 | 123 | 544,653 | 11.87 MB |
