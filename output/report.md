# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-14 20:31:36 - 2026-12-14 20:31:45 (耗时: 9.74s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,452,751
- 规范化有效规则: 1,392,697
- 误判排除规则: 2,370
- 白名单规则总数: 116
- 剪枝与去重数量: 831,608

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 105 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1871 | 64,949 | 64,838 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 1238 | 3,603 | 3,578 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 251 | 237,158 | 236,761 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 32 | 15,729 | 15,652 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 32 | 9,901 | 9,887 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 219 | 71,374 | 71,342 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 27 | 1,916 | 1,902 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 31 | 1,404 | 1,388 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 125 | 378 | 359 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 101 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 122 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 154 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 109 | 414 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 25 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 99 | 205,885 | 204,962 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 59 | 97,589 | 90,707 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 366 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 463 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 24 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 107 | 528 | 514 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 136 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 108 | 112 | 98 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 123 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 119 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 116 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 411 | 17,945 | 6,038 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 382 | 54,734 | 44,601 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 140 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 104 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 109 | 556 | 542 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 100 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 105 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 284 | 125,147 | 124,674 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 2479 | 214,751 | 214,485 | - |
| anti-AD | domains | china | full | 成功 | 409 | 109,507 | 109,303 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 581 | 20,392 | 2,500 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 100 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 235 | 150,092 | 149,606 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 64,967 | 99 | 64,868 | 1.38 MB |
| lite | overseas | `lite-overseas.txt` | 66,547 | 99 | 66,448 | 1.41 MB |
| lite | all | `lite-all.txt` | 66,597 | 99 | 66,498 | 1.41 MB |
| standard | china | `standard-china.txt` | 380,753 | 123 | 380,630 | 8.47 MB |
| standard | overseas | `standard-overseas.txt` | 409,030 | 122 | 408,908 | 9.06 MB |
| standard | all | `standard-all.txt` | 410,258 | 123 | 410,135 | 9.08 MB |
| full | china | `full-china.txt` | 527,904 | 123 | 527,781 | 11.62 MB |
| full | overseas | `full-overseas.txt` | 553,424 | 122 | 553,302 | 12.19 MB |
| full | all | `full-all.txt` | 561,089 | 123 | 560,966 | 12.31 MB |
