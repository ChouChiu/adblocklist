# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-13 18:53:54 - 2026-12-13 18:54:02 (耗时: 8.56s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,445,718
- 规范化有效规则: 1,385,683
- 误判排除规则: 2,374
- 白名单规则总数: 116
- 剪枝与去重数量: 826,680

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 84 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 973 | 64,730 | 64,619 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 593 | 3,596 | 3,571 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 83 | 233,823 | 233,425 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 38 | 15,876 | 15,799 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 36 | 9,950 | 9,936 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 59 | 71,372 | 71,340 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 29 | 1,919 | 1,905 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 83 | 1,405 | 1,389 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 84 | 378 | 359 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 84 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 84 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 59 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 59 | 414 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 65 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 254 | 204,048 | 203,125 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 57 | 94,510 | 87,632 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 405 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 148 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 27 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 84 | 528 | 514 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 65 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 84 | 112 | 98 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 27 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 84 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 22 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 147 | 17,933 | 6,027 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 159 | 54,735 | 44,599 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 255 | 13,449 | 13,112 | - |
| 1024_hosts | hosts | china | standard | 成功 | 25 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 84 | 556 | 542 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 83 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 58 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 49 | 125,815 | 125,342 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1472 | 214,023 | 213,757 | - |
| anti-AD | domains | china | full | 成功 | 306 | 111,114 | 110,907 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 200 | 20,384 | 2,513 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 36 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 385 | 149,811 | 149,325 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 64,748 | 99 | 64,649 | 1.38 MB |
| lite | overseas | `lite-overseas.txt` | 66,324 | 99 | 66,225 | 1.41 MB |
| lite | all | `lite-all.txt` | 66,374 | 99 | 66,275 | 1.41 MB |
| standard | china | `standard-china.txt` | 378,613 | 123 | 378,490 | 8.42 MB |
| standard | overseas | `standard-overseas.txt` | 405,074 | 122 | 404,952 | 8.97 MB |
| standard | all | `standard-all.txt` | 406,301 | 123 | 406,178 | 8.99 MB |
| full | china | `full-china.txt` | 525,835 | 123 | 525,712 | 11.57 MB |
| full | overseas | `full-overseas.txt` | 551,336 | 122 | 551,214 | 12.13 MB |
| full | all | `full-all.txt` | 559,003 | 123 | 558,880 | 12.26 MB |
