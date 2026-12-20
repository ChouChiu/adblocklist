# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-20 19:50:34 - 2026-12-20 19:50:44 (耗时: 10.86s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,464,300
- 规范化有效规则: 1,403,664
- 误判排除规则: 2,367
- 白名单规则总数: 116
- 剪枝与去重数量: 839,374

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 104 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1551 | 68,921 | 68,810 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 786 | 3,601 | 3,576 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 133 | 237,000 | 236,602 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 71 | 15,454 | 15,377 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 52 | 9,672 | 9,658 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 111 | 71,958 | 71,926 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 46 | 1,903 | 1,889 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 91 | 1,396 | 1,380 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 94 | 379 | 360 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 66 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 124 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 60 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 80 | 415 | 345 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 111 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 171 | 208,019 | 207,095 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 118 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 488 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 239 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 45 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 95 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 111 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 102 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 133 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 269 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 111 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 450 | 17,993 | 6,093 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 331 | 54,771 | 44,615 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 233 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 124 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 84 | 555 | 541 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 90 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 42 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 123 | 125,118 | 124,646 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 3369 | 216,794 | 216,528 | - |
| anti-AD | domains | china | full | 成功 | 610 | 111,219 | 111,017 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 528 | 21,151 | 2,701 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 50 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 494 | 149,772 | 149,286 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 68,938 | 99 | 68,839 | 1.48 MB |
| lite | overseas | `lite-overseas.txt` | 70,518 | 99 | 70,419 | 1.51 MB |
| lite | all | `lite-all.txt` | 70,567 | 99 | 70,468 | 1.51 MB |
| standard | china | `standard-china.txt` | 381,419 | 123 | 381,296 | 8.49 MB |
| standard | overseas | `standard-overseas.txt` | 410,049 | 122 | 409,927 | 9.08 MB |
| standard | all | `standard-all.txt` | 411,274 | 123 | 411,151 | 9.10 MB |
| full | china | `full-china.txt` | 530,124 | 123 | 530,001 | 11.67 MB |
| full | overseas | `full-overseas.txt` | 556,601 | 122 | 556,479 | 12.25 MB |
| full | all | `full-all.txt` | 564,290 | 123 | 564,167 | 12.38 MB |
