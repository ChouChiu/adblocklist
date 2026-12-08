# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-08 04:51:25 - 2026-12-08 04:51:34 (耗时: 8.94s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,422,491
- 规范化有效规则: 1,362,818
- 误判排除规则: 2,327
- 白名单规则总数: 116
- 剪枝与去重数量: 807,951

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 74 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1233 | 65,207 | 65,095 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 826 | 3,600 | 3,575 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 133 | 219,334 | 218,979 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 54 | 15,806 | 15,729 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 61 | 10,117 | 10,103 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 66 | 69,718 | 69,686 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 33 | 1,917 | 1,903 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 40 | 1,417 | 1,401 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 73 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 59 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 75 | 213 | 199 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 137 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 162 | 420 | 349 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 153 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 153 | 201,987 | 201,066 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 88 | 87,439 | 80,561 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 405 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 269 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 140 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 89 | 528 | 514 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 88 | 319 | 305 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 55 | 113 | 99 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 45 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 107 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 39 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 314 | 17,887 | 5,988 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 316 | 54,711 | 44,584 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 417 | 13,444 | 13,111 | - |
| 1024_hosts | hosts | china | standard | 成功 | 106 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 88 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 66 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 33 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 370 | 129,565 | 129,094 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1742 | 216,011 | 215,745 | - |
| anti-AD | domains | china | full | 成功 | 194 | 108,789 | 108,584 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 305 | 19,963 | 2,386 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 44 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 390 | 148,271 | 147,788 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 65,223 | 99 | 65,124 | 1.41 MB |
| lite | overseas | `lite-overseas.txt` | 66,808 | 99 | 66,709 | 1.44 MB |
| lite | all | `lite-all.txt` | 66,857 | 99 | 66,758 | 1.44 MB |
| standard | china | `standard-china.txt` | 363,872 | 123 | 363,749 | 8.13 MB |
| standard | overseas | `standard-overseas.txt` | 387,539 | 122 | 387,417 | 8.62 MB |
| standard | all | `standard-all.txt` | 388,837 | 123 | 388,714 | 8.64 MB |
| full | china | `full-china.txt` | 516,261 | 123 | 516,138 | 11.36 MB |
| full | overseas | `full-overseas.txt` | 547,135 | 122 | 547,013 | 12.02 MB |
| full | all | `full-all.txt` | 554,867 | 123 | 554,744 | 12.15 MB |
