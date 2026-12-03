# Excel 数据可视化 · 第二章图表复现（Python）

用 Python / Matplotlib 复现《Excel数据可视化——从图表到数据大屏》第二章的图表模板，并附一个 Plotly Dash 动态大屏。

全部图表在 notebook 中直接以代码绘制（不依赖 Excel），配图输出已保存在 `.ipynb` 文件内，**在 GitHub 上点开 notebook 即可同时看到代码和成品图**，无需运行。

## 目录

```
.
├── notebooks/
│   ├── 二章（1）.ipynb        # 20 个单元格 / 17 张图：渐变柱、对比柱、层叠柱、蝴蝶图等
│   ├── 二章（2）.ipynb        # 16 个单元格 / 14 张图：跑道图、仪表盘、圆环、滑珠图等
│   └── 可视化动态大屏.ipynb    # Plotly Dash 动态大屏（年份逐节生长的动画折线）
├── figures/                   # 从 notebook 输出中导出的预览图
├── requirements.txt
└── README.md
```

## 效果预览

| 区域销量渐变柱形图 | 多系列柱形图 | 目标完成率圆环图 |
|---|---|---|
| ![](figures/fig01_区域销量渐变柱.png) | ![](figures/fig02_商品销售多系列.png) | ![](figures/fig03_目标完成率圆环.png) |

| 部门人数跑道图 | 运营指数仪表盘 |
|---|---|
| ![](figures/fig04_部门人数跑道图.png) | ![](figures/fig05_运营指数仪表盘.png) |

| 月度销量渐变柱形图 | 达成率滑珠图 |
|---|---|
| ![](figures/fig06_月度销量渐变柱.png) | ![](figures/fig07_达成率滑珠图.png) |

## 怎么查看

1. **看代码 + 看图**：直接点开 `notebooks/` 下的 `.ipynb`，GitHub 会渲染成带输出的网页；
2. **图显示不全时**：把仓库地址粘到 nbviewer（https://nbviewer.org）打开同一文件，渲染更完整；
3. **想自己跑**：按下面的步骤装依赖，用 Jupyter 打开 notebook 逐格运行。

## 运行方式

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
jupyter lab        # 或者 jupyter notebook
```

`二章（1）`、`二章（2）` 的图表数据都写在代码里，不依赖外部文件，装好 matplotlib 就能跑。
中文字体统一使用 **Microsoft YaHei**（macOS 可改成 `PingFang SC` 或 `Heiti SC`），否则中文会显示成方框。

### 动态大屏

`可视化动态大屏.ipynb` 用 Dash 起一个本地服务，运行后浏览器打开 `http://127.0.0.1:8050` 可看到逐年生长的动画折线。

它需要同目录下有一份 `体育机构数年度数据.csv`（含「指标」列和形如 `2024年` 的年份列，目标指标为 `体育系统机构数 (个)`）。原始数据未随仓库分发，请自行准备后放到 notebook 同级目录，否则会报 `FileNotFoundError`。

## 说明

- 图表版式参考《Excel数据可视化——从图表到数据大屏》（郭宏远）第二章的 30 种模板，代码为本人用 Matplotlib 重新实现，用于学习与交流；
- 不含原书 PDF、原始数据与截图，请勿将本仓库内容用于商业用途；
- 生成图片的 Python 环境：Python 3.10、matplotlib 3.10、numpy、pandas。
