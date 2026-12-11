# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-11 20:33:21 - 2026-12-11 20:33:29 (耗时: 8.48s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,448,732
- 规范化有效规则: 1,388,789
- 误判排除规则: 2,375
- 白名单规则总数: 116
- 剪枝与去重数量: 826,674

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 108 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1101 | 64,284 | 64,173 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 590 | 3,596 | 3,571 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 65 | 234,984 | 234,587 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 74 | 15,819 | 15,742 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 24 | 10,014 | 10,000 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 43 | 70,704 | 70,672 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 11 | 1,919 | 1,905 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 12 | 1,418 | 1,402 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 74 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 74 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 12 | 213 | 199 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 12 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 74 | 420 | 349 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 74 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 84 | 203,399 | 202,477 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 71 | 94,510 | 87,632 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 210 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 74 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 24 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 74 | 528 | 514 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 74 | 319 | 305 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 74 | 112 | 98 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 74 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 84 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 18 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 38 | 17,919 | 6,013 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 73 | 54,731 | 44,597 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 107 | 13,449 | 13,112 | - |
| 1024_hosts | hosts | china | standard | 成功 | 74 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 73 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 74 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 25 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 209 | 128,523 | 128,050 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1418 | 213,881 | 213,614 | - |
| anti-AD | domains | china | full | 成功 | 479 | 111,114 | 110,907 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 174 | 20,252 | 2,471 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 24 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 260 | 150,909 | 150,425 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 64,302 | 99 | 64,203 | 1.37 MB |
| lite | overseas | `lite-overseas.txt` | 65,878 | 99 | 65,779 | 1.40 MB |
| lite | all | `lite-all.txt` | 65,928 | 99 | 65,829 | 1.40 MB |
| standard | china | `standard-china.txt` | 378,741 | 123 | 378,618 | 8.42 MB |
| standard | overseas | `standard-overseas.txt` | 404,676 | 122 | 404,554 | 8.96 MB |
| standard | all | `standard-all.txt` | 405,953 | 123 | 405,830 | 8.98 MB |
| full | china | `full-china.txt` | 529,107 | 123 | 528,984 | 11.63 MB |
| full | overseas | `full-overseas.txt` | 554,404 | 122 | 554,282 | 12.19 MB |
| full | all | `full-all.txt` | 562,115 | 123 | 561,992 | 12.32 MB |
