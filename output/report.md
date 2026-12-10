# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-10 19:19:54 - 2026-12-10 19:20:06 (耗时: 11.94s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,446,255
- 规范化有效规则: 1,386,382
- 误判排除规则: 2,371
- 白名单规则总数: 116
- 剪枝与去重数量: 824,776

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 122 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1228 | 64,219 | 64,108 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 2933 | 3,602 | 3,577 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 75 | 234,517 | 234,119 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 22 | 15,813 | 15,736 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 23 | 10,052 | 10,038 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 121 | 70,504 | 70,472 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 76 | 1,919 | 1,905 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 18 | 1,418 | 1,402 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 75 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 75 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 30 | 213 | 199 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 17 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 17 | 420 | 349 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 16 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 110 | 202,945 | 202,023 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 46 | 94,510 | 87,632 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 164 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 122 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 75 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 75 | 528 | 514 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 74 | 319 | 305 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 19 | 112 | 98 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 120 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 121 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 76 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 130 | 17,913 | 6,007 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 129 | 54,728 | 44,595 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 323 | 13,444 | 13,111 | - |
| 1024_hosts | hosts | china | standard | 成功 | 121 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 74 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 15 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 75 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 115 | 129,324 | 128,852 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1601 | 213,032 | 212,768 | - |
| anti-AD | domains | china | full | 成功 | 555 | 110,038 | 109,829 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 389 | 20,180 | 2,463 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 28 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 883 | 150,790 | 150,306 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 64,237 | 99 | 64,138 | 1.37 MB |
| lite | overseas | `lite-overseas.txt` | 65,814 | 99 | 65,715 | 1.40 MB |
| lite | all | `lite-all.txt` | 65,864 | 99 | 65,765 | 1.40 MB |
| standard | china | `standard-china.txt` | 378,049 | 123 | 377,926 | 8.40 MB |
| standard | overseas | `standard-overseas.txt` | 403,849 | 122 | 403,727 | 8.94 MB |
| standard | all | `standard-all.txt` | 405,126 | 123 | 405,003 | 8.96 MB |
| full | china | `full-china.txt` | 528,737 | 123 | 528,614 | 11.62 MB |
| full | overseas | `full-overseas.txt` | 553,893 | 122 | 553,771 | 12.18 MB |
| full | all | `full-all.txt` | 561,606 | 123 | 561,483 | 12.31 MB |
