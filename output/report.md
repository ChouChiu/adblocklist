# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-04 23:01:51 - 2026-12-04 23:01:59 (耗时: 8.69s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,434,300
- 规范化有效规则: 1,374,808
- 误判排除规则: 2,355
- 白名单规则总数: 116
- 剪枝与去重数量: 818,733

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 21 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1304 | 64,189 | 64,077 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 964 | 3,595 | 3,570 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 578 | 229,769 | 229,376 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 176 | 16,430 | 16,353 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 86 | 10,601 | 10,587 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 370 | 71,736 | 71,704 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 107 | 1,960 | 1,946 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 65 | 1,409 | 1,393 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 153 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 59 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 63 | 213 | 199 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 62 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 58 | 420 | 349 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 59 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 209 | 199,731 | 198,810 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 137 | 87,439 | 80,561 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 292 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 127 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 118 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 126 | 549 | 535 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 94 | 319 | 305 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 58 | 113 | 99 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 58 | 1,864 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 95 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 57 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 189 | 17,847 | 5,948 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 214 | 54,685 | 44,584 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 220 | 13,444 | 13,111 | - |
| 1024_hosts | hosts | china | standard | 成功 | 59 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 55 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 59 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 60 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 420 | 135,763 | 135,291 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1626 | 213,533 | 213,271 | - |
| anti-AD | domains | china | full | 成功 | 522 | 108,153 | 107,949 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 550 | 19,690 | 2,311 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 95 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 543 | 146,987 | 146,505 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 64,205 | 99 | 64,106 | 1.39 MB |
| lite | overseas | `lite-overseas.txt` | 65,788 | 99 | 65,689 | 1.42 MB |
| lite | all | `lite-all.txt` | 65,837 | 99 | 65,738 | 1.42 MB |
| standard | china | `standard-china.txt` | 371,389 | 123 | 371,266 | 8.28 MB |
| standard | overseas | `standard-overseas.txt` | 393,483 | 122 | 393,361 | 8.73 MB |
| standard | all | `standard-all.txt` | 394,720 | 123 | 394,597 | 8.75 MB |
| full | china | `full-china.txt` | 523,410 | 123 | 523,287 | 11.50 MB |
| full | overseas | `full-overseas.txt` | 548,405 | 122 | 548,283 | 12.05 MB |
| full | all | `full-all.txt` | 556,075 | 123 | 555,952 | 12.18 MB |
