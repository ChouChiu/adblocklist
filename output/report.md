# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-03 17:55:57 - 2026-12-03 17:56:08 (耗时: 11.05s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,458,078
- 规范化有效规则: 1,398,766
- 误判排除规则: 2,355
- 白名单规则总数: 116
- 剪枝与去重数量: 842,875

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 87 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1502 | 63,943 | 63,831 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 980 | 3,600 | 3,575 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 557 | 224,091 | 223,716 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 31 | 16,396 | 16,319 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 85 | 10,666 | 10,652 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 127 | 71,684 | 71,652 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 76 | 1,958 | 1,944 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 27 | 1,428 | 1,412 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 101 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 110 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 99 | 214 | 200 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 74 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 85 | 425 | 354 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 79 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 282 | 199,291 | 198,370 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 45 | 87,439 | 80,561 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 180 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 50 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 25 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 74 | 549 | 535 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 101 | 318 | 304 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 103 | 113 | 99 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 78 | 1,864 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 103 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 79 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 93 | 17,836 | 5,937 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 122 | 54,678 | 44,583 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 105 | 13,444 | 13,111 | - |
| 1024_hosts | hosts | china | standard | 成功 | 96 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 87 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 122 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 97 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 335 | 167,149 | 166,655 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1892 | 212,768 | 212,507 | - |
| anti-AD | domains | china | full | 成功 | 503 | 108,153 | 107,949 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 574 | 19,479 | 2,277 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 38 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 516 | 146,731 | 146,249 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 63,959 | 99 | 63,860 | 1.38 MB |
| lite | overseas | `lite-overseas.txt` | 65,545 | 99 | 65,446 | 1.41 MB |
| lite | all | `lite-all.txt` | 65,594 | 99 | 65,495 | 1.41 MB |
| standard | china | `standard-china.txt` | 365,824 | 123 | 365,701 | 8.17 MB |
| standard | overseas | `standard-overseas.txt` | 387,685 | 122 | 387,563 | 8.62 MB |
| standard | all | `standard-all.txt` | 388,925 | 123 | 388,802 | 8.64 MB |
| full | china | `full-china.txt` | 531,046 | 123 | 530,923 | 11.63 MB |
| full | overseas | `full-overseas.txt` | 548,222 | 122 | 548,100 | 12.04 MB |
| full | all | `full-all.txt` | 555,891 | 123 | 555,768 | 12.17 MB |
