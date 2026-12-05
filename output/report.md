# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-05 13:01:40 - 2026-12-05 13:01:51 (耗时: 10.80s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,438,968
- 规范化有效规则: 1,379,368
- 误判排除规则: 2,360
- 白名单规则总数: 116
- 剪枝与去重数量: 823,908

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 118 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1555 | 64,400 | 64,288 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 3120 | 3,598 | 3,573 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 82 | 234,939 | 234,538 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 36 | 16,425 | 16,348 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 33 | 10,561 | 10,547 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 66 | 71,738 | 71,706 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 29 | 1,960 | 1,946 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 29 | 1,409 | 1,393 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 101 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 84 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 84 | 213 | 199 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 31 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 84 | 420 | 349 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 24 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 254 | 199,950 | 199,029 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 63 | 87,439 | 80,561 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 178 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 260 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 23 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 93 | 549 | 535 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 93 | 319 | 305 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 84 | 113 | 99 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 84 | 1,853 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 96 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 84 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 83 | 17,857 | 5,958 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 87 | 54,708 | 44,585 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 302 | 13,444 | 13,111 | - |
| 1024_hosts | hosts | china | standard | 成功 | 94 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 84 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 84 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 92 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 58 | 133,586 | 133,115 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1683 | 214,028 | 213,767 | - |
| anti-AD | domains | china | full | 成功 | 289 | 108,789 | 108,584 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 631 | 19,812 | 2,343 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 29 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 409 | 146,997 | 146,515 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 64,416 | 99 | 64,317 | 1.39 MB |
| lite | overseas | `lite-overseas.txt` | 66,000 | 99 | 65,901 | 1.42 MB |
| lite | all | `lite-all.txt` | 66,049 | 99 | 65,950 | 1.42 MB |
| standard | china | `standard-china.txt` | 376,610 | 123 | 376,487 | 8.38 MB |
| standard | overseas | `standard-overseas.txt` | 398,689 | 122 | 398,567 | 8.83 MB |
| standard | all | `standard-all.txt` | 399,918 | 123 | 399,795 | 8.85 MB |
| full | china | `full-china.txt` | 525,942 | 123 | 525,819 | 11.54 MB |
| full | overseas | `full-overseas.txt` | 547,815 | 122 | 547,693 | 12.04 MB |
| full | all | `full-all.txt` | 555,460 | 123 | 555,337 | 12.17 MB |
