# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-26 19:58:02 - 2026-12-26 19:58:11 (耗时: 9.43s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,473,092
- 规范化有效规则: 1,412,103
- 误判排除规则: 2,389
- 白名单规则总数: 116
- 剪枝与去重数量: 846,013

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 11 | 1,998 | 1,954 | - |
| OISD (Small) | adblock | all | lite | 成功 | 985 | 69,981 | 69,867 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 797 | 3,592 | 3,567 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 59 | 241,385 | 240,982 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 41 | 15,412 | 15,335 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 31 | 9,678 | 9,664 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 44 | 73,161 | 73,125 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 27 | 1,906 | 1,892 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 22 | 1,392 | 1,376 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 28 | 378 | 359 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 66 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 66 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 66 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 28 | 413 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 128 | 388 | 374 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 86 | 209,175 | 208,247 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 65 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 130 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 154 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 65 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 46 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 65 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 65 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 65 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 65 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 33 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 68 | 17,679 | 5,778 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 159 | 54,818 | 44,635 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 173 | 13,447 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 31 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 26 | 554 | 540 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 29 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 65 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 287 | 124,613 | 124,137 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1307 | 218,430 | 218,158 | - |
| anti-AD | domains | china | full | 成功 | 192 | 113,047 | 112,850 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 236 | 21,748 | 2,992 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 37 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 442 | 147,497 | 147,012 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,996 | 99 | 69,897 | 1.50 MB |
| lite | overseas | `lite-overseas.txt` | 71,566 | 99 | 71,467 | 1.53 MB |
| lite | all | `lite-all.txt` | 71,616 | 99 | 71,517 | 1.53 MB |
| standard | china | `standard-china.txt` | 385,386 | 123 | 385,263 | 8.57 MB |
| standard | overseas | `standard-overseas.txt` | 415,140 | 122 | 415,018 | 9.18 MB |
| standard | all | `standard-all.txt` | 416,356 | 123 | 416,233 | 9.20 MB |
| full | china | `full-china.txt` | 533,524 | 123 | 533,401 | 11.73 MB |
| full | overseas | `full-overseas.txt` | 558,382 | 122 | 558,260 | 12.28 MB |
| full | all | `full-all.txt` | 566,090 | 123 | 565,967 | 12.41 MB |
