# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-02 13:38:39 - 2026-12-02 13:38:49 (耗时: 9.84s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,457,640
- 规范化有效规则: 1,398,425
- 误判排除规则: 2,361
- 白名单规则总数: 116
- 剪枝与去重数量: 841,674

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 57 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1073 | 63,683 | 63,571 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 820 | 3,597 | 3,572 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 74 | 224,029 | 223,654 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 32 | 16,436 | 16,359 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 18 | 10,707 | 10,693 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 77 | 71,534 | 71,502 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 31 | 1,957 | 1,943 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 26 | 1,424 | 1,408 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 77 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 77 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 77 | 214 | 200 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 140 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 27 | 425 | 354 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 77 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 139 | 199,422 | 198,500 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 51 | 87,447 | 80,569 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 600 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 322 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 77 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 103 | 549 | 535 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 77 | 318 | 304 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 77 | 113 | 99 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 51 | 1,864 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 104 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 140 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 456 | 17,826 | 5,927 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 479 | 54,670 | 44,580 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 268 | 13,444 | 13,111 | - |
| 1024_hosts | hosts | china | standard | 成功 | 35 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 28 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 73 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 77 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 102 | 167,079 | 166,583 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1601 | 212,470 | 212,207 | - |
| anti-AD | domains | china | full | 成功 | 440 | 108,133 | 107,928 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 336 | 19,378 | 2,274 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 26 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 567 | 147,060 | 146,578 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 63,699 | 99 | 63,600 | 1.38 MB |
| lite | overseas | `lite-overseas.txt` | 65,276 | 99 | 65,177 | 1.41 MB |
| lite | all | `lite-all.txt` | 65,325 | 99 | 65,226 | 1.41 MB |
| standard | china | `standard-china.txt` | 366,190 | 123 | 366,067 | 8.17 MB |
| standard | overseas | `standard-overseas.txt` | 388,510 | 122 | 388,388 | 8.63 MB |
| standard | all | `standard-all.txt` | 389,751 | 123 | 389,628 | 8.65 MB |
| full | china | `full-china.txt` | 531,986 | 123 | 531,863 | 11.65 MB |
| full | overseas | `full-overseas.txt` | 548,479 | 122 | 548,357 | 12.04 MB |
| full | all | `full-all.txt` | 556,751 | 123 | 556,628 | 12.18 MB |
