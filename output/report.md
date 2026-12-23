# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-23 21:07:46 - 2026-12-23 21:07:55 (耗时: 8.44s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,470,393
- 规范化有效规则: 1,409,631
- 误判排除规则: 2,385
- 白名单规则总数: 116
- 剪枝与去重数量: 844,916

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 11 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 2042 | 69,665 | 69,554 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 896 | 3,601 | 3,576 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 86 | 239,901 | 239,498 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 113 | 15,445 | 15,368 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 36 | 9,684 | 9,670 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 57 | 72,589 | 72,556 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 28 | 1,905 | 1,891 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 107 | 1,391 | 1,375 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 116 | 379 | 360 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 92 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 111 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 32 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 86 | 415 | 345 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 86 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 92 | 208,853 | 207,929 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 73 | 98,809 | 91,927 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 414 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 122 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 30 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 101 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 106 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 86 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 75 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 142 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 27 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 61 | 17,640 | 5,744 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 152 | 54,786 | 44,618 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 94 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 35 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 86 | 555 | 541 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 110 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 92 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 305 | 125,088 | 124,612 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 2252 | 218,008 | 217,738 | - |
| anti-AD | domains | china | full | 成功 | 275 | 112,196 | 111,993 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 477 | 21,429 | 2,875 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 34 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 160 | 148,654 | 148,169 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 69,682 | 99 | 69,583 | 1.49 MB |
| lite | overseas | `lite-overseas.txt` | 71,261 | 99 | 71,162 | 1.52 MB |
| lite | all | `lite-all.txt` | 71,310 | 99 | 71,211 | 1.52 MB |
| standard | china | `standard-china.txt` | 384,005 | 123 | 383,882 | 8.54 MB |
| standard | overseas | `standard-overseas.txt` | 412,822 | 122 | 412,700 | 9.14 MB |
| standard | all | `standard-all.txt` | 414,038 | 123 | 413,915 | 9.16 MB |
| full | china | `full-china.txt` | 532,076 | 123 | 531,953 | 11.71 MB |
| full | overseas | `full-overseas.txt` | 556,953 | 122 | 556,831 | 12.26 MB |
| full | all | `full-all.txt` | 564,715 | 123 | 564,592 | 12.39 MB |
