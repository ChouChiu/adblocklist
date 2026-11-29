# AdBlocklist 构建与审计报告

> 构建时间: 2026-11-29 22:32:29 - 2026-11-29 22:32:40 (耗时: 10.42s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,474,647
- 规范化有效规则: 1,415,501
- 误判排除规则: 2,372
- 白名单规则总数: 116
- 剪枝与去重数量: 854,107

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 149 | 1,972 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1464 | 63,981 | 63,868 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 872 | 3,591 | 3,566 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 129 | 230,538 | 230,154 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 149 | 16,611 | 16,534 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 150 | 10,704 | 10,690 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 160 | 71,703 | 71,671 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 148 | 1,955 | 1,941 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 148 | 1,419 | 1,403 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 152 | 426 | 405 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 151 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 151 | 214 | 200 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 151 | 476 | 462 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 151 | 425 | 354 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 151 | 395 | 381 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 147 | 196,439 | 195,517 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 69 | 88,511 | 81,636 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 271 | 10,608 | 6,520 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 209 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 149 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 183 | 549 | 535 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 152 | 318 | 304 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 150 | 113 | 99 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 429 | 1,864 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 151 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 153 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 131 | 17,794 | 5,898 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 60 | 54,663 | 44,579 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 177 | 13,443 | 13,110 | - |
| 1024_hosts | hosts | china | standard | 成功 | 152 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 151 | 561 | 547 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 321 | 75 | 61 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 151 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 588 | 171,993 | 171,495 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1672 | 219,574 | 219,312 | - |
| anti-AD | domains | china | full | 成功 | 293 | 108,133 | 107,928 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 456 | 19,280 | 2,244 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 34 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 426 | 146,969 | 146,489 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 63,996 | 99 | 63,897 | 1.38 MB |
| lite | overseas | `lite-overseas.txt` | 65,574 | 99 | 65,475 | 1.41 MB |
| lite | all | `lite-all.txt` | 65,623 | 99 | 65,524 | 1.41 MB |
| standard | china | `standard-china.txt` | 366,813 | 123 | 366,690 | 8.17 MB |
| standard | overseas | `standard-overseas.txt` | 389,915 | 122 | 389,793 | 8.65 MB |
| standard | all | `standard-all.txt` | 391,154 | 123 | 391,031 | 8.67 MB |
| full | china | `full-china.txt` | 536,571 | 123 | 536,448 | 11.76 MB |
| full | overseas | `full-overseas.txt` | 553,802 | 122 | 553,680 | 12.16 MB |
| full | all | `full-all.txt` | 561,394 | 123 | 561,271 | 12.29 MB |
