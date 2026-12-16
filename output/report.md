# AdBlocklist 构建与审计报告

> 构建时间: 2026-12-16 15:09:15 - 2026-12-16 15:09:24 (耗时: 9.00s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 39
- 拉取失败数: 0
- 原始行总数: 1,460,404
- 规范化有效规则: 1,400,210
- 误判排除规则: 2,367
- 白名单规则总数: 116
- 剪枝与去重数量: 837,868

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 83 | 1,970 | 1,926 | - |
| OISD (Small) | adblock | all | lite | 成功 | 1170 | 68,854 | 68,743 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 876 | 3,603 | 3,578 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 98 | 237,083 | 236,686 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 57 | 15,286 | 15,209 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 58 | 9,730 | 9,716 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 71 | 70,996 | 70,964 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 34 | 1,901 | 1,887 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 45 | 1,397 | 1,381 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 44 | 378 | 359 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 34 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 42 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 33 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 41 | 414 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 49 | 389 | 375 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 336 | 206,541 | 205,618 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 79 | 97,589 | 90,707 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 360 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 106 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 104 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 47 | 528 | 514 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 107 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 33 | 112 | 98 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 72 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 104 | 181 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 59 | 1,249 | 135 | - |
| EasyList China | adblock | china | standard | 成功 | 161 | 17,962 | 6,055 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 175 | 54,743 | 44,605 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 265 | 13,450 | 13,113 | - |
| 1024_hosts | hosts | china | standard | 成功 | 104 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 40 | 556 | 542 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 36 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 34 | 145 | 128 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 103 | 125,868 | 125,396 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1386 | 217,770 | 217,504 | - |
| anti-AD | domains | china | full | 成功 | 598 | 109,507 | 109,303 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 457 | 20,564 | 2,535 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 54 | 13,990 | 11,692 | - |
| Phishing Army Blocklist | domains | all | full | 成功 | 743 | 150,337 | 149,852 | - |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 68,872 | 99 | 68,773 | 1.48 MB |
| lite | overseas | `lite-overseas.txt` | 70,449 | 99 | 70,350 | 1.51 MB |
| lite | all | `lite-all.txt` | 70,499 | 99 | 70,400 | 1.51 MB |
| standard | china | `standard-china.txt` | 380,081 | 123 | 379,958 | 8.46 MB |
| standard | overseas | `standard-overseas.txt` | 407,746 | 122 | 407,624 | 9.04 MB |
| standard | all | `standard-all.txt` | 408,977 | 123 | 408,854 | 9.05 MB |
| full | china | `full-china.txt` | 528,136 | 123 | 528,013 | 11.63 MB |
| full | overseas | `full-overseas.txt` | 554,661 | 122 | 554,539 | 12.21 MB |
| full | all | `full-all.txt` | 562,342 | 123 | 562,219 | 12.34 MB |
