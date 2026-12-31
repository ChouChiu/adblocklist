# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-31 21:44:26 - 2026-12-31 21:44:33 (耗时: 7.38s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,484,899
- 规范化有效规则: 1,423,477
- 误判排除规则: 2,401
- 白名单规则总数: 116
- 剪枝与去重数量: 851,264

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 47 | 2,056 | 2,014 | - |
| OISD (Small) | adblock | all | lite | 成功 | 950 | 71,573 | 71,459 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 671 | 3,593 | 3,568 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 46 | 242,410 | 241,999 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 47 | 15,434 | 15,357 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 16 | 9,702 | 9,688 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 32 | 74,312 | 74,276 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 7 | 1,908 | 1,894 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 52 | 1,389 | 1,373 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 47 | 387 | 368 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 52 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 47 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 28 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 47 | 413 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 10 | 388 | 374 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 52 | 213,265 | 212,337 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 28 | 92,755 | 85,869 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 194 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 34 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 52 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 47 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 54 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 72 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 17 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 47 | 182 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 14 | 1,254 | 136 | - |
| EasyList China | adblock | china | standard | 成功 | 64 | 17,725 | 5,830 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 55 | 54,841 | 44,636 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 95 | 13,447 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 19 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 46 | 554 | 540 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 46 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 46 | 144 | 127 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 23 | 130,412 | 129,937 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1318 | 220,842 | 220,569 | - |
| anti-AD | domains | china | full | 成功 | 236 | 114,862 | 114,658 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 384 | 22,282 | 3,132 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 45 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 337 | 146,753 | 146,267 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 71,599 | 99 | 71,500 | 1.54 MB |
| lite | overseas | `lite-overseas.txt` | 73,160 | 99 | 73,061 | 1.56 MB |
| lite | all | `lite-all.txt` | 73,221 | 99 | 73,122 | 1.57 MB |
| standard | china | `standard-china.txt` | 387,458 | 123 | 387,335 | 8.62 MB |
| standard | overseas | `standard-overseas.txt` | 413,859 | 122 | 413,737 | 9.17 MB |
| standard | all | `standard-all.txt` | 415,084 | 123 | 414,961 | 9.19 MB |
| full | china | `full-china.txt` | 541,615 | 123 | 541,492 | 11.91 MB |
| full | overseas | `full-overseas.txt` | 564,500 | 122 | 564,378 | 12.42 MB |
| full | all | `full-all.txt` | 572,213 | 123 | 572,090 | 12.55 MB |
