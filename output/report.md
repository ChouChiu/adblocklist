# AdBlocklist 构建与审计报告

> 构建时间: 2026-11-30 14:59:12 - 2026-11-30 14:59:20 (耗时: 8.78s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,467,341
- 规范化有效规则: 1,408,184
- 误判排除规则: 2,356
- 白名单规则总数: 116
- 剪枝与去重数量: 848,807

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 64 | 1,972 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1163 | 63,239 | 63,126 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 722 | 3,591 | 3,566 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 58 | 224,436 | 224,068 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 29 | 16,634 | 16,557 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 24 | 10,711 | 10,697 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 64 | 71,668 | 71,636 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 24 | 1,954 | 1,940 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 30 | 1,422 | 1,406 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 64 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 72 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 30 | 214 | 200 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 64 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 14 | 425 | 354 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 30 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 113 | 195,712 | 194,790 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 61 | 88,511 | 81,636 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 295 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 122 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 38 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 64 | 549 | 535 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 64 | 318 | 304 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 14 | 113 | 99 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 17 | 1,864 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 64 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 65 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 116 | 17,804 | 5,906 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 121 | 54,661 | 44,579 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 185 | 13,443 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 65 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 64 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 64 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 64 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 324 | 171,669 | 171,171 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1189 | 219,957 | 219,695 | - |
| anti-AD | domains | china | full | 成功 | 373 | 108,133 | 107,928 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 437 | 19,326 | 2,263 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 33 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 626 | 147,124 | 146,644 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 63,254 | 99 | 63,155 | 1.37 MB |
| lite | overseas | `lite-overseas.txt` | 64,832 | 99 | 64,733 | 1.39 MB |
| lite | all | `lite-all.txt` | 64,881 | 99 | 64,782 | 1.40 MB |
| standard | china | `standard-china.txt` | 362,874 | 123 | 362,751 | 8.09 MB |
| standard | overseas | `standard-overseas.txt` | 386,275 | 122 | 386,153 | 8.58 MB |
| standard | all | `standard-all.txt` | 387,512 | 123 | 387,389 | 8.60 MB |
| full | china | `full-china.txt` | 533,563 | 123 | 533,440 | 11.68 MB |
| full | overseas | `full-overseas.txt` | 551,706 | 122 | 551,584 | 12.11 MB |
| full | all | `full-all.txt` | 559,377 | 123 | 559,254 | 12.23 MB |
