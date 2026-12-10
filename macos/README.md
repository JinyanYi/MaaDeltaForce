# macOS 与 iPhone 镜像

本目录用于真机手游适配。当前可在 Mac 上加载共享代码和 MaaFramework 资源，镜像控制与手游流程待实现。

## 开发环境

在仓库根目录创建环境并运行现有的离线检查。

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -X utf8 tools/ci_verify.py --mode ci
```

## 代码复用范围

- [制造逻辑](../agent/craft_service.py)里的工位定义、队列、配方匹配、价格和倒计时解析可直接调用。`get_720p_coords()` 使用 PC 布局坐标。
- [利润规划](../agent/profit_service.py)和[行情快照](../fetch_crafting_profits.py)可直接调用。macOS 用 `cryptography` 读取快照，保留现有的排名和备选配方逻辑。
- [配方目录](../config.yaml)和 [OCR 模型](../resource/model/ocr/)可共用。手游画面需要独立的识别区域、按钮和工位状态判定。
- [制造编排](../agent/actions.py)可沿用候选顺延、开工后确认倒计时再扣减队列、满仓暂停等流程。领取弹窗、滚动列表、核对补料价格和返回总览等动作要按手游重新验证。

首个实机验证从手动打开特勤处开始，用 MaaFramework 的 macOS 控制器验证横屏截图、点击与拖动。先用已有材料验证一个工位的领取、选配方和开工，再验证带金额上限的补料。镜像中断与长时间待机需要单独测试。
