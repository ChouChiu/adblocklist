# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-27 10:59:04 - 2026-12-27 10:59:15 (耗时: 10.86s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,471,994
- 规范化有效规则: 1,410,949
- 误判排除规则: 2,389
- 白名单规则总数: 116
- 剪枝与去重数量: 844,133

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 255 | 1,998 | 1,954 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1672 | 70,098 | 69,984 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 1230 | 3,592 | 3,567 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 47 | 239,358 | 238,954 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 14 | 15,412 | 15,335 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 35 | 9,689 | 9,675 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 53 | 73,415 | 73,379 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 27 | 1,906 | 1,892 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 35 | 1,391 | 1,375 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 197 | 378 | 359 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 195 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 35 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 183 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 162 | 413 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 109 | 388 | 374 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 66 | 209,432 | 208,504 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 33 | 92,885 | 86,001 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 275 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 106 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 90 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 240 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 218 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 161 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 189 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 161 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 178 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 68 | 17,681 | 5,787 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 104 | 54,826 | 44,635 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 84 | 13,447 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 286 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 262 | 554 | 540 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 191 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 108 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 628 | 130,836 | 130,361 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1962 | 218,719 | 218,447 | - |
| anti-AD | domains | china | full | 成功 | 387 | 113,047 | 112,850 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 462 | 21,808 | 3,001 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 17 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 225 | 147,130 | 146,643 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 70,113 | 99 | 70,014 | 1.50 MB |
| lite | overseas | `lite-overseas.txt` | 71,683 | 99 | 71,584 | 1.53 MB |
| lite | all | `lite-all.txt` | 71,733 | 99 | 71,634 | 1.53 MB |
| standard | china | `standard-china.txt` | 383,414 | 123 | 383,291 | 8.53 MB |
| standard | overseas | `standard-overseas.txt` | 409,477 | 122 | 409,355 | 9.07 MB |
| standard | all | `standard-all.txt` | 410,699 | 123 | 410,576 | 9.09 MB |
| full | china | `full-china.txt` | 536,386 | 123 | 536,263 | 11.79 MB |
| full | overseas | `full-overseas.txt` | 559,103 | 122 | 558,981 | 12.29 MB |
| full | all | `full-all.txt` | 566,816 | 123 | 566,693 | 12.42 MB |
