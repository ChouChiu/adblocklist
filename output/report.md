# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-16 22:56:13 - 2026-12-16 22:56:23 (耗时: 10.85s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,461,727
- 规范化有效规则: 1,401,530
- 误判排除规则: 2,367
- 白名单规则总数: 116
- 剪枝与去重数量: 838,524

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 15 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 940 | 69,102 | 68,991 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 597 | 3,602 | 3,577 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 103 | 236,647 | 236,250 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 68 | 15,267 | 15,190 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 120 | 9,671 | 9,657 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 117 | 70,963 | 70,931 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 23 | 1,901 | 1,887 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 23 | 1,397 | 1,381 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 120 | 378 | 359 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 119 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 67 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 40 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 44 | 414 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 33 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 150 | 206,666 | 205,743 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 66 | 97,589 | 90,707 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 352 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 37 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 20 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 40 | 528 | 514 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 33 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 67 | 112 | 98 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 68 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 67 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 20 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 122 | 17,962 | 6,055 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 119 | 54,748 | 44,607 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 277 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 119 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 67 | 556 | 542 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 119 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 67 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 113 | 125,501 | 125,029 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1171 | 218,802 | 218,536 | - |
| anti-AD | domains | china | full | 成功 | 293 | 109,507 | 109,303 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 230 | 20,564 | 2,535 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 33 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 331 | 151,165 | 150,680 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,120 | 99 | 69,021 | 1.48 MB |
| lite | overseas | `lite-overseas.txt` | 70,697 | 99 | 70,598 | 1.51 MB |
| lite | all | `lite-all.txt` | 70,747 | 99 | 70,648 | 1.51 MB |
| standard | china | `standard-china.txt` | 379,708 | 123 | 379,585 | 8.45 MB |
| standard | overseas | `standard-overseas.txt` | 407,505 | 122 | 407,383 | 9.03 MB |
| standard | all | `standard-all.txt` | 408,735 | 123 | 408,612 | 9.05 MB |
| full | china | `full-china.txt` | 528,744 | 123 | 528,621 | 11.64 MB |
| full | overseas | `full-overseas.txt` | 555,326 | 122 | 555,204 | 12.22 MB |
| full | all | `full-all.txt` | 563,006 | 123 | 562,883 | 12.35 MB |
