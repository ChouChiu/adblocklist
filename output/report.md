# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-17 20:22:19 - 2026-12-17 20:22:30 (耗时: 10.71s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,465,267
- 规范化有效规则: 1,405,089
- 误判排除规则: 2,367
- 白名单规则总数: 116
- 剪枝与去重数量: 841,294

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 106 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1524 | 69,352 | 69,241 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 930 | 3,604 | 3,579 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 67 | 236,675 | 236,278 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 107 | 15,415 | 15,338 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 19 | 9,636 | 9,622 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 74 | 71,094 | 71,062 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 123 | 1,901 | 1,887 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 105 | 1,396 | 1,380 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 108 | 378 | 359 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 107 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 105 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 106 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 78 | 414 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 105 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 105 | 207,018 | 206,095 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 71 | 97,589 | 90,707 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 198 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 154 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 16 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 106 | 528 | 514 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 118 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 105 | 112 | 98 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 106 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 20 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 16 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 218 | 17,969 | 6,063 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 262 | 54,760 | 44,610 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 244 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 134 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 106 | 556 | 542 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 106 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 106 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 367 | 126,298 | 125,826 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1866 | 219,767 | 219,501 | - |
| anti-AD | domains | china | full | 成功 | 344 | 110,312 | 110,108 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 574 | 20,582 | 2,580 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 20 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 546 | 151,226 | 150,741 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,370 | 99 | 69,271 | 1.49 MB |
| lite | overseas | `lite-overseas.txt` | 70,949 | 99 | 70,850 | 1.52 MB |
| lite | all | `lite-all.txt` | 70,999 | 99 | 70,900 | 1.52 MB |
| standard | china | `standard-china.txt` | 380,082 | 123 | 379,959 | 8.46 MB |
| standard | overseas | `standard-overseas.txt` | 408,256 | 122 | 408,134 | 9.05 MB |
| standard | all | `standard-all.txt` | 409,486 | 123 | 409,363 | 9.06 MB |
| full | china | `full-china.txt` | 529,649 | 123 | 529,526 | 11.66 MB |
| full | overseas | `full-overseas.txt` | 556,116 | 122 | 555,994 | 12.24 MB |
| full | all | `full-all.txt` | 563,795 | 123 | 563,672 | 12.37 MB |
