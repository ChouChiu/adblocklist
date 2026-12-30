# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-30 11:37:23 - 2026-12-30 11:37:34 (耗时: 10.90s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 38
- 拉取失败数: 1
- 原始行总数: 1,335,640
- 规范化有效规则: 1,274,753
- 误判排除规则: 1,951
- 白名单规则总数: 116
- 剪枝与去重数量: 744,776

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 4 | 2,034 | 1,990 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1024 | 71,180 | 71,066 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 783 | 3,593 | 3,568 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 57 | 242,160 | 241,751 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 19 | 15,392 | 15,315 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 34 | 9,700 | 9,686 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 33 | 74,160 | 74,124 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 26 | 1,908 | 1,894 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 23 | 1,390 | 1,374 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 36 | 387 | 368 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 59 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 57 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 47 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 22 | 413 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 36 | 388 | 374 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 109 | 212,688 | 211,760 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 46 | 92,362 | 85,476 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 170 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 91 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 16 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 61 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 71 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 47 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 21 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 57 | 182 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 59 | 1,254 | 136 | - |
| EasyList China | adblock | china | standard | 成功 | 36 | 17,715 | 5,820 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 47 | 54,839 | 44,635 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 107 | 13,447 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 114 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 34 | 554 | 540 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 45 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 45 | 144 | 127 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 186 | 130,317 | 129,842 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1393 | 220,370 | 220,097 | - |
| anti-AD | domains | china | full | 成功 | 198 | 114,862 | 114,658 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 260 | 22,185 | 3,083 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 37 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 失败 | 3266 | 0 | 0 | Invalid content-type: text/html |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 71,195 | 99 | 71,096 | 1.53 MB |
| lite | overseas | `lite-overseas.txt` | 72,767 | 99 | 72,668 | 1.56 MB |
| lite | all | `lite-all.txt` | 72,817 | 99 | 72,718 | 1.56 MB |
| standard | china | `standard-china.txt` | 386,691 | 123 | 386,568 | 8.60 MB |
| standard | overseas | `standard-overseas.txt` | 412,967 | 122 | 412,845 | 9.15 MB |
| standard | all | `standard-all.txt` | 414,184 | 123 | 414,061 | 9.17 MB |
| full | china | `full-china.txt` | 479,597 | 123 | 479,474 | 10.48 MB |
| full | overseas | `full-overseas.txt` | 522,267 | 122 | 522,145 | 11.47 MB |
| full | all | `full-all.txt` | 529,977 | 123 | 529,854 | 11.60 MB |
