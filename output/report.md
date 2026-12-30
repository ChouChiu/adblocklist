# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-30 21:52:50 - 2026-12-30 21:53:00 (耗时: 10.02s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,482,978
- 规范化有效规则: 1,421,596
- 误判排除规则: 2,400
- 白名单规则总数: 116
- 剪枝与去重数量: 850,212

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 70 | 2,056 | 2,014 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1247 | 71,309 | 71,195 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 868 | 3,593 | 3,568 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 111 | 242,294 | 241,884 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 68 | 15,436 | 15,359 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 126 | 9,691 | 9,677 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 87 | 74,217 | 74,181 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 28 | 1,908 | 1,894 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 49 | 1,390 | 1,374 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 37 | 387 | 368 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 87 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 87 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 42 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 111 | 413 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 28 | 388 | 374 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 238 | 212,852 | 211,924 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 68 | 92,362 | 85,476 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 239 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 239 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 89 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 111 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 101 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 35 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 91 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 99 | 182 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 46 | 1,254 | 136 | - |
| EasyList China | adblock | china | standard | 成功 | 162 | 17,717 | 5,822 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 166 | 54,839 | 44,635 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 146 | 13,447 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 140 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 35 | 554 | 540 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 33 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 119 | 144 | 127 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 334 | 130,234 | 129,759 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1492 | 220,412 | 220,139 | - |
| anti-AD | domains | china | full | 成功 | 501 | 114,862 | 114,658 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 450 | 22,213 | 3,101 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 59 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 359 | 146,808 | 146,322 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 71,335 | 99 | 71,236 | 1.53 MB |
| lite | overseas | `lite-overseas.txt` | 72,896 | 99 | 72,797 | 1.56 MB |
| lite | all | `lite-all.txt` | 72,957 | 99 | 72,858 | 1.56 MB |
| standard | china | `standard-china.txt` | 387,012 | 123 | 386,889 | 8.61 MB |
| standard | overseas | `standard-overseas.txt` | 413,314 | 122 | 413,192 | 9.16 MB |
| standard | all | `standard-all.txt` | 414,539 | 123 | 414,416 | 9.18 MB |
| full | china | `full-china.txt` | 540,807 | 123 | 540,684 | 11.90 MB |
| full | overseas | `full-overseas.txt` | 563,672 | 122 | 563,550 | 12.40 MB |
| full | all | `full-all.txt` | 571,384 | 123 | 571,261 | 12.53 MB |
