# AdBlocklist 构建与审计报告

> 构建时间: 2027-01-02 20:34:07 - 2027-01-02 20:34:18 (耗时: 11.09s)

## 一、总体概览

- 配置源总数: 39
- 启用源数量: 39
- 拉取成功数: 38
- 拉取失败数: 1
- 原始行总数: 1,329,877
- 规范化有效规则: 1,268,931
- 误判排除规则: 1,938
- 白名单规则总数: 116
- 剪枝与去重数量: 737,978

## 二、规则源明细状态

| 规则源 | 格式 | 区域 | 层级 | 状态 | 耗时(ms) | 原始行数 | 有效规则数 | 错误信息 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AWAvenue 秋风广告规则 | hosts | china | lite | 成功 | 13 | 2,056 | 2,014 | - |
| OISD (Small) | adblock | all | lite | 成功 | 936 | 71,042 | 70,928 | - |
| Peter Lowe's List | adblock | overseas | lite | 成功 | 629 | 3,593 | 3,568 | - |
| HaGeZi's Multi PRO | adblock | all | standard | 成功 | 62 | 239,977 | 239,572 | - |
| HaGeZi's DoH/VPN/Proxy Bypass | adblock | all | standard | 成功 | 65 | 15,442 | 15,365 | - |
| HaGeZi's Fake, Scam & Fraud | adblock | all | standard | 成功 | 22 | 9,705 | 9,691 | - |
| HaGeZi's Pop-up Ads | adblock | all | standard | 成功 | 44 | 74,979 | 74,943 | - |
| HaGeZi's Dynamic DNS (DynDNS) | adblock | all | standard | 成功 | 24 | 1,876 | 1,862 | - |
| HaGeZi's Badware File Hoster | adblock | all | standard | 成功 | 27 | 1,390 | 1,374 | - |
| HaGeZi's Native Tracker (Xiaomi) | adblock | china | standard | 成功 | 64 | 387 | 368 | - |
| HaGeZi's Native Tracker (Huawei) | adblock | china | standard | 成功 | 44 | 161 | 137 | - |
| HaGeZi's Native Tracker (Samsung) | adblock | all | standard | 成功 | 64 | 208 | 194 | - |
| HaGeZi's Native Tracker (LG webOS TV) | adblock | all | standard | 成功 | 64 | 477 | 463 | - |
| HaGeZi's Native Tracker (Windows & Office) | adblock | all | standard | 成功 | 64 | 413 | 344 | - |
| HaGeZi's Native Tracker (Amazon) | adblock | overseas | standard | 成功 | 71 | 386 | 372 | - |
| AdGuard DNS Filter | adblock | all | standard | 成功 | 116 | 214,033 | 213,105 | - |
| StevenBlack Unified Hosts | hosts | overseas | standard | 成功 | 39 | 92,755 | 85,869 | - |
| AdAway Default Blocklist | hosts | all | standard | 成功 | 116 | 10,606 | 6,518 | - |
| SmartTV Blocklist (AGH) | adblock | all | standard | 成功 | 158 | 292 | 150 | - |
| Game Console Adblock List | adblock | all | standard | 成功 | 24 | 90 | 17 | - |
| HaGeZi's Native Tracker (OPPO & Realme) | adblock | china | standard | 成功 | 64 | 526 | 512 | - |
| HaGeZi's Native Tracker (Vivo) | adblock | china | standard | 成功 | 77 | 313 | 299 | - |
| HaGeZi's Native Tracker (Apple) | adblock | all | standard | 成功 | 19 | 111 | 97 | - |
| CJX's Annoyance List | adblock | china | standard | 成功 | 44 | 1,854 | 162 | - |
| 乘风视频过滤规则 (xinggsf) | adblock | china | standard | 成功 | 64 | 182 | 27 | - |
| 乘风通用过滤规则 (xinggsf) | adblock | china | standard | 成功 | 64 | 1,254 | 136 | - |
| EasyList China | adblock | china | standard | 成功 | 128 | 17,739 | 5,859 | - |
| EasyPrivacy | adblock | all | standard | 成功 | 156 | 54,856 | 44,646 | - |
| Dan Pollock's hosts | hosts | overseas | standard | 成功 | 152 | 13,448 | 13,111 | - |
| 1024_hosts | hosts | china | standard | 成功 | 27 | 3,242 | 3,224 | - |
| HaGeZi's Native Tracker (TikTok) | adblock | all | standard | 成功 | 64 | 553 | 539 | - |
| HaGeZi's Native Tracker (Roku) | adblock | overseas | standard | 成功 | 64 | 68 | 54 | - |
| HaGeZi's The World's Most Abused TLDs (Spam TLDs) | adblock | all | full | 成功 | 70 | 144 | 127 | - |
| HaGeZi's Threat Intelligence Feeds (TIF Mini) | adblock | all | full | 成功 | 82 | 129,762 | 129,292 | - |
| OISD (Big) | adblock | overseas | full | 成功 | 1259 | 212,935 | 212,662 | - |
| anti-AD | domains | china | full | 成功 | 497 | 116,587 | 116,383 | - |
| URLhaus Malicious URL Blocklist | adblock | all | standard | 成功 | 300 | 22,367 | 3,186 | - |
| DandelionSprout's Anti-Malware List | hosts | all | standard | 成功 | 31 | 14,068 | 11,761 | - |
| Phishing Army Blocklist | domains | all | full | 失败 | 3455 | 0 | 0 | Invalid content-type: text/html |

## 三、9 类规则文件输出指标

| 规模版本 | 覆盖范围 | 输出文件名 | 规则总数 | 白名单数 | 阻断数 | 规则体积 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lite | china | `lite-china.txt` | 71,070 | 99 | 70,971 | 1.52 MB |
| lite | overseas | `lite-overseas.txt` | 72,629 | 99 | 72,530 | 1.55 MB |
| lite | all | `lite-all.txt` | 72,693 | 99 | 72,594 | 1.55 MB |
| standard | china | `standard-china.txt` | 387,302 | 123 | 387,179 | 8.62 MB |
| standard | overseas | `standard-overseas.txt` | 414,682 | 122 | 414,560 | 9.19 MB |
| standard | all | `standard-all.txt` | 415,911 | 123 | 415,788 | 9.21 MB |
| full | china | `full-china.txt` | 480,832 | 123 | 480,709 | 10.51 MB |
| full | overseas | `full-overseas.txt` | 523,225 | 122 | 523,103 | 11.49 MB |
| full | all | `full-all.txt` | 530,953 | 123 | 530,830 | 11.62 MB |
