# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-16 00:04:54 - 2026-12-16 00:05:03 (耗时: 9.93s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,461,860
- 规范化有效规则: 1,401,831
- 误判排除规则: 2,367
- 白名单规则总数: 116
- 剪枝与去重数量: 838,388

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 14 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1215 | 68,843 | 68,732 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 882 | 3,603 | 3,578 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 127 | 238,423 | 238,026 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 47 | 15,308 | 15,231 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 40 | 9,790 | 9,776 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 71 | 70,897 | 70,865 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 44 | 1,901 | 1,887 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 36 | 1,399 | 1,383 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 107 | 378 | 359 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 47 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 47 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 34 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 35 | 414 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 53 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 138 | 206,274 | 205,351 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 97 | 97,589 | 90,707 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 224 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 107 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 41 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 83 | 528 | 514 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 74 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 56 | 112 | 98 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 139 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 33 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 59 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 166 | 17,952 | 6,045 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 173 | 54,738 | 44,602 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 138 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 107 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 161 | 556 | 542 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 31 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 38 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 106 | 126,896 | 126,423 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1494 | 217,386 | 217,120 | - |
| anti-AD | domains | china | full | 成功 | 452 | 109,507 | 109,303 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 418 | 20,352 | 2,487 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 49 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 503 | 150,329 | 149,844 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 68,861 | 99 | 68,762 | 1.48 MB |
| lite | overseas | `lite-overseas.txt` | 70,438 | 99 | 70,339 | 1.51 MB |
| lite | all | `lite-all.txt` | 70,488 | 99 | 70,389 | 1.51 MB |
| standard | china | `standard-china.txt` | 381,118 | 123 | 380,995 | 8.48 MB |
| standard | overseas | `standard-overseas.txt` | 408,516 | 122 | 408,394 | 9.05 MB |
| standard | all | `standard-all.txt` | 409,744 | 123 | 409,621 | 9.07 MB |
| full | china | `full-china.txt` | 529,447 | 123 | 529,324 | 11.65 MB |
| full | overseas | `full-overseas.txt` | 555,769 | 122 | 555,647 | 12.23 MB |
| full | all | `full-all.txt` | 563,443 | 123 | 563,320 | 12.36 MB |
