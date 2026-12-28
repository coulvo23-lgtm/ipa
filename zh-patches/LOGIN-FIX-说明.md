# 登录修复说明（2026-12-28）

SideStore-zh.patch 末尾追加了 SideSign PR #13 的修复，解决 2026-12-25 后
Apple GrandSlam 登录报 -20970 的问题：
- cpd 增加 capp，请求头增加 X-Apple-Client-App-Name / X-Apple-I-Client-Bundle-Id /
  X-Apple-App-Info / X-Apple-I-SRL-NO / X-Xcode-Version
- 序列号为空时兜底 C02000000000
- X-MMe-Client-Info 中 <macOS; 规范为 <Mac OS X;

底包仍为 LiveContainer 3.8.15 + SideStore 0.7.0（2026-12-06）全中文版。

2026-12-28 晚间第三次触发编译（前两次 xcode-27 排队超时）。
