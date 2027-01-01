# AdBlocklist 构建与审计报告

> 构建时间: 2027-01-01 12:16:59 - 2027-01-01 12:17:07 (耗时: 8.24s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,478,618
- 规范化有效规则: 1,417,207
- 误判排除规则: 2,401
- 白名单规则总数: 116
- 剪枝与去重数量: 843,581

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 14 | 2,056 | 2,014 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1387 | 70,705 | 70,591 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 798 | 3,593 | 3,568 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 106 | 242,648 | 242,237 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 55 | 15,440 | 15,363 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 120 | 9,691 | 9,677 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 119 | 74,688 | 74,652 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 37 | 1,907 | 1,893 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 42 | 1,391 | 1,375 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 106 | 387 | 368 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 203 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 39 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 41 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 106 | 413 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 129 | 388 | 374 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 167 | 213,514 | 212,586 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 89 | 92,755 | 85,869 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 446 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 308 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 40 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 97 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 92 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 115 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 43 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 121 | 182 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 106 | 1,254 | 136 | - |
| EasyList China | adblock | china | standard | 成功 | 334 | 17,737 | 5,842 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 351 | 54,842 | 44,637 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 167 | 13,447 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 106 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 95 | 554 | 540 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 42 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 44 | 144 | 127 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 498 | 131,246 | 130,771 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1409 | 212,266 | 211,993 | - |
| anti-AD | domains | china | full | 成功 | 727 | 116,283 | 116,079 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 498 | 22,296 | 3,157 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 55 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 446 | 146,775 | 146,289 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 70,733 | 99 | 70,634 | 1.52 MB |
| lite | overseas | `lite-overseas.txt` | 72,293 | 99 | 72,194 | 1.54 MB |
| lite | all | `lite-all.txt` | 72,356 | 99 | 72,257 | 1.55 MB |
| standard | china | `standard-china.txt` | 387,636 | 123 | 387,513 | 8.62 MB |
| standard | overseas | `standard-overseas.txt` | 414,789 | 122 | 414,667 | 9.19 MB |
| standard | all | `standard-all.txt` | 416,017 | 123 | 415,894 | 9.21 MB |
| full | china | `full-china.txt` | 543,298 | 123 | 543,175 | 11.94 MB |
| full | overseas | `full-overseas.txt` | 565,901 | 122 | 565,779 | 12.44 MB |
| full | all | `full-all.txt` | 573,626 | 123 | 573,503 | 12.57 MB |
