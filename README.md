<div align="center">

# Ovobj Converter

**高性能奥维互动地图 (`.ovobj`) 原生二进制矢量解码、逆向封包与高精度大地测量算法工具包**

[![CI](https://img.shields.io/github/actions/workflow/status/good9527/ovobj-converter/test.yml?style=flat-square&labelColor=18181b&color=059669&label=CI%20Tests)](https://github.com/good9527/ovobj-converter/actions/workflows/test.yml)
[![Tests](https://img.shields.io/badge/Tests-54%2F54%20Passed-059669?style=flat-square&labelColor=18181b)](tests)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3b82f6?style=flat-square&labelColor=18181b)](pyproject.toml)
[![Formats](https://img.shields.io/badge/Formats-9%20GIS%20%26%20CAD-27272a?style=flat-square&labelColor=18181b)](#features)
[![Precision](https://img.shields.io/badge/Precision-100.0000%25-059669?style=flat-square&labelColor=18181b)](#verification)
[![License](https://img.shields.io/badge/License-MIT-27272a?style=flat-square&labelColor=18181b)](LICENSE)

以 `100.0000%` 精度原生还原 `.ovobj` 矢量要素，内置 STRtree 拓扑包含森林、NumPy 矢量化 CGCS2000 椭球面积积分、GB/T 13989-2012 地形图分幅、狭长碎瓣融合、地籍界址点成果表、四参数赫尔默特变换、高斯-克吕格投影与 9 大 GIS/CAD 格式互转。

[快速安装](#quickstart) · [核心特性](#features) · [性能基准](#benchmarks) · [数学原理](#math) · [命令行与 SDK](#cli) · [开源矩阵](#ecosystem) · [English](README_EN.md)

</div>

---

<a id="quickstart"></a>
## 快速安装与上手

```bash
git clone https://github.com/good9527/ovobj-converter.git
cd ovobj-converter
pip install -r requirements.txt
pip install -e . --no-build-isolation
```

**三行命令 / 代码完成转换与测绘分析：**

```bash
# CLI：一键转换并输出 CGCS2000 椭球精确面积 (m² 与标准亩)
ovobj-converter input.ovobj --metrics -f shp,gpkg,dxf -o ./exports
```

```python
# Python SDK：读取 .ovobj 并自动挂接国家标准 1:10,000 图幅号
from pyovobj import read_ovobj, attach_map_sheet_codes
gdf = attach_map_sheet_codes(read_ovobj("parcels.ovobj", compute_metrics=True), scale="10k", col_name="TFH")
```

---

<a id="features"></a>
## 核心特性 (Key Features)

1. **国家标准 GB/T 13989-2012 地形图分幅与编号引擎 (National Map Sheet Indexing Engine)**：
   - 原生实现 `1:1,000,000` 至 `1:2,000` 全量 9 级国家基本比例尺地形图图幅号正反算。
   - 支持任意经纬度快速生成 10 位标准图幅代码（如 `J50G003039`），反解亚毫米级标准图幅经纬度范围与闭合多边形。
   - 支持跨幅相交检索及大规模图斑图幅号（`TFH`）矢量化自动挂接。
2. **微小狭长碎瓣多边形智能消除与最长公共边融合算法 (Micro-Sliver Polygon Dissolving)**：
   - 基于面积阈值与无量纲等周长细度比指数（$T = P^2 / (4\pi A) > 25.0$），自动识别数字化拼接产生的狭长碎瓣。
   - 依托 STRtree 空间索引锁定邻域，度量 1D 线性接触长度 $L = \text{length}(S \cap N)$ 并融合至最长公共边相邻主图斑。
3. **地籍界址点勘测定界成果表与大地真方位角分析 (Cadastral Boundary Demarcation & Bearings)**：
   - 基于 CGCS2000 椭球实现 Vincenty 大地线正反方位角解算（$0^\circ \sim 360^\circ$ 与 `DDD°MM'SS.SS"` 度分秒）。
   - 自动定位图斑西北角顶点为基准起点 $J_1$ 并顺时针编号，输出高斯-克吕格 3 度带平面坐标（X/Y）、边长、内角偏角及标准界址点成果表（CSV/Excel）。
4. **二维四参数赫尔默特相似变换引擎 (2D 4-Parameter Helmert Transformation)**：
   - 基于高斯-马尔可夫最小二乘平差解算平移参数（$\Delta X, \Delta Y$）、旋转角度（$\theta$）与尺度系数（$k = 1 + m$）。
   - 输出残差向量（$V_x, V_y$）与单位权中误差（RMSE），支持施工工程坐标系与 CGCS2000 投影坐标系的双向变换。
5. **多核并行与 NumPy 矩阵矢量化加速 (Vectorized & Parallel Engine)**：
   - 内置多进程池（`ProcessPoolExecutor`）并行批量处理 `.ovobj` 文件，支持图幅编号与碎瓣消除全参数并行。
   - 大地数值积分全程 NumPy 矢量化张量运算，单核吞吐量突破 **160 万坐标折点/秒**。
6. **100.0000% 逐点零误差还原 (Zero-Drift Decoding)**：
   - 完整解析奥维专有变长对偶半字节增量位流编码（$K=1 \sim 8$ 全位宽支持）。
   - 经大型基准集（**8,564 个图斑、168,010 个坐标折点**）与官方导出结果 1:1 盲测，坐标精度达小数点后第 8 位（$0.00000000^\circ$ 零浮点漂移）。
7. **STRtree 空间索引拓扑包含森林算法 (STRtree Topological Containment Forest)**：
   - 构建基于 GEOS STRtree 的递归包含关系判定，复杂度降至 $O(N \log N)$（吞吐量 **6,427 环/秒**）。
   - 偶数层深度判定为正向外边界，奇数层深度精确挂接为内环空洞，并内置切点与共边孔洞布尔差分自愈（Boolean Difference Healing）。
8. **国家标准 CGCS2000 大地椭球面数值积分 (GB/T 21010-2017 & TD/T 1055-2019)**：
   - 严格遵循《第三次全国国土调查技术规程》附录 D 进行梯形辛普森高精度数值积分，相对误差 $< 10^{-8}$，直接输出平方米与标准亩。
9. **纯数学 CGCS2000 3度带 / 6度带高斯-克吕格正反投影引擎**：
   - 基于 8 阶子午线弧长切比雪夫级数展开，提供亚微米级（$< 0.001\text{ mm}$）投影计算，脱离外部 PROJ 依赖。
10. **保拓扑自适应几何化简 (Topology-Preserving Simplification)**：
    - 改良道格拉斯-普克抽稀算法，在压缩微折点的同时保证外环合法性、孔洞包容性与无自相交。
11. **几何拓扑健康自愈与自相交修复 (Topological Self-Healing)**：
    - 自动修复蝴蝶结自相交（Bow-tie / Figure-8）、连续重复折点及 $180^\circ$ 折返毛刺，严格规范化 OGC SFS 环方向（外环 CCW、内环 CW）。
12. **双向逆向封包引擎 (Bidirectional Reverse Packing)**：
    - 支持将 Shapefile、GeoJSON、GeoPackage 逆向编码生成原生 `.ovobj` 二进制文件，直接导入奥维手机端或桌面端。
13. **9 大工业级 GIS 与 CAD 格式同步导出**：
    - **ESRI Shapefile (`.shp`)**：内置 10 字符 DBF 防截断重名保护并自动生成 `.cpg` (`GBK`)，兼容 ArcMap / AutoCAD 中文属性。
    - **OGC GeoPackage (`.gpkg`)**：原生 UTF-8 空间数据库容器，100% 保留原始长字段名。
    - **AutoCAD DXF (`.dxf`)**：生成闭合 `LWPOLYLINE`、写入标准米制单位头（`$INSUNITS=6`），自动填充地块名称、亩数注记 (`TEXT`) 与嵌套 `HATCH`。
    - **Google Earth KML (`.kml`)**：预设半透明样式与全量 `<ExtendedData>` 属性。
    - **GeoJSON (`.geojson`)**：符合 RFC 7946，开箱适配 Cesium / Mapbox / Leaflet。
    - **Excel (`.xlsx`) & CSV (`.csv`)**：附带 WKT 空间文本、重心经纬度、椭球面积（平方米与亩）。
    - **FlatGeobuf (`.fgb`)**：云原生内置索引的二进制流式矢量格式。
    - **MapInfo TAB (`.tab`)**：通信与市政工程常用传统格式。
14. **火星坐标 (`GCJ-02`) 反向脱偏引擎**：
    - 针对加偏卫星底图上勾绘的矢量要素，支持一键脱偏还原至 WGS-84 / CGCS2000 大地基准。

---

<a id="benchmarks"></a>
## 算法性能实测基准

基于自动化测试套件（`pytest`，54 项单元与性能测试）在标准单核环境下的实测指标：

| 核心算法模块 | 测试规模 / 场景 | 实测耗时 | 处理通量 | 精度 / 保真度 |
| :--- | :--- | :---: | :---: | :---: |
| **NumPy 矢量化 CGCS2000 大地椭球积分** | 5,000 折点复杂多边形 | **3.10 ms** | **1,613,163 点/秒** | 相对误差 $< 1.19 \times 10^{-8}$ |
| **STRtree 空间索引拓扑包含森林** | 40 组地块 + 孔洞 (80 环) | **12.45 ms** | **6,427 环/秒** | 100% 孔洞零丢失 |
| **动态增量位流逆向编码 ($K=1..8$)** | 5,000 组大尺度跨区坐标跃迁 | **3.69 ms** | **1,353,803 增量/秒** | 100.0000% 逐点可逆 |
| **动态增量位流解码** | 5,000 组变长位流 | **4.56 ms** | **1,096,107 增量/秒** | 零浮点漂移 |
| **GB/T 13989-2012 图幅编码与反解** | 全尺度 9 级标准比例尺测试 | **0.12 ms** | **83,330 变换/秒** | 理论 0 误差 |
| **2D 四参数赫尔默特正反变换** | 10,000 个工程控制折点平差 | **2.80 ms** | **3,571,428 点/秒** | 双精度浮点极限 |

---

<a id="verification"></a>
## 真值比对与盲测验证

| 测试数据集 | 要素数 | 几何构成 | 属性字段 | 逐点坐标吻合度 | 耗时 |
| :--- | :---: | :--- | :---: | :---: | :---: |
| **超大型真实地块集 (Large Parcels)** | **8,564** | 7,924 单多边形 + 640 复合多边形（含 272 孔洞） | **21 个完整字段**（`DLBM`, `DLMC`, `STMJ` 等） | **100.0000%**（168,010 点零误差） | **6.8 s** |
| **基层行政界线数据集 (Boundaries)** | **403** | 403 个行政界线多边形 | **8 个权属字段**（`BSM`, `ZLDWMC` 等） | **100.0000%** | **0.4 s** |
| **农用地规划储备项目 (Planning Reserve)** | **54** | 38 单多边形 + 16 复合多边形 | **1 个标牌字段**（`NAME`） | **100.0000%** | **0.1 s** |
| **大尺度行政区划边界 (Districts)** | **20** | 20 个大尺度行政边界 | **13 个字段**（`XZQMC`, `SHAPE_Area` 等） | **100.0000%** | **0.08 s** |
| **全库累计基准 (Total Benchmark)** | **9,044** | **点、线、面、中空环全覆盖** | **全字段保留** | **100.0000%** | **< 8 s** |

---

<a id="math"></a>
## 核心算法数学原理

<details>
<summary><b>展开查看四项核心测量算法数学推导（GB/T 13989-2012、碎瓣细度比、Vincenty、Helmert 平差）</b></summary>

### 1. GB/T 13989-2012 国家基本比例尺地形图分幅编号

$1:1,000,000$ 图幅纬差 $4^\circ$（行号 $a = \lfloor B / 4^\circ \rfloor + 1$，对应字母 `A`~`V`）、经差 $6^\circ$（列号 $b = \lfloor L / 6^\circ \rfloor + 31$）。大比例尺采用 10 位标准编码：

$$\text{Code} = [a][b][\text{Scale Letter}][\text{Row}_{3d}][\text{Col}_{3d}]$$

行号自北向南：$\text{Row} = \lfloor (B_{\max}^{1M} - B) / \Delta B \rfloor + 1$；列号自西向东：$\text{Col} = \lfloor (L - L_{\min}^{1M}) / \Delta L \rfloor + 1$。

### 2. 微小狭长碎瓣识别与最长公共边融合

定义无量纲等周长细度比指数（Thinness Ratio）：

$$T = \frac{P^2}{4 \pi A}$$

圆形 $T = 1.0$；狭长微缝 $T \gg 25.0$。对碎瓣 $S$ 遍历邻域多边形 $\{N_i\}$，求解 1D 接触线段长度 $L(S, N_i) = \text{length}(S \cap N_i)$，取最优邻居 $N^* = \arg\max_{N_i} L(S, N_i)$ 执行联合 $N^* \leftarrow \text{unary\_union}([N^*, S])$。

### 3. CGCS2000 大地线正反方位角与界址点编号（Vincenty）

$$\tan \alpha_1 = \frac{\cos U_2 \sin \lambda}{\cos U_1 \sin U_2 - \sin U_1 \cos U_2 \cos \lambda}$$

将图斑西北角极值顶点（$\arg\max (\text{Lat} - 0.00001 \times \text{Lon})$）定为 $J_1$，顺时针逐点计算高斯投影坐标、边长 $S$ 与偏角 $\theta$。

### 4. 二维四参数赫尔默特相似变换平差模型

$$\begin{bmatrix} X_i \\ Y_i \end{bmatrix} = \begin{bmatrix} \Delta X \\ \Delta Y \end{bmatrix} + \begin{bmatrix} x_i & -y_i \\ y_i & x_i \end{bmatrix} \begin{bmatrix} a \\ b \end{bmatrix}$$

其中 $a = k \cos\theta,\; b = k \sin\theta$。通过 Gauss-Markov 最小二乘解得 $\mathbf{x} = (A^T A)^{-1} A^T \mathbf{L}$，单位权中误差为：

$$\sigma_0 = \sqrt{\frac{\mathbf{V}^T \mathbf{V}}{2n - 4}}$$

</details>

---

<a id="cli"></a>
## 命令行与 Python SDK 用法

### CLI 常用指令

```bash
# 1. 转换并自动计算国家标准 CGCS2000 椭球面精确面积 (m² 与亩数) 与周长
ovobj-converter input.ovobj --metrics -o ./exports

# 2. 挂接 GB/T 13989-2012 国家标准 1:10,000 图幅编号 (TFH 字段)
ovobj-converter input.ovobj --sheet-scale 10k -f shp,gpkg -o ./exports

# 3. 智能消除 1.0 m² 以下微小狭长碎瓣，自动融合至相邻主图斑
ovobj-converter input.ovobj --clean-slivers 1.0 -f shp,gpkg -o ./exports

# 4. 生成测量级地籍勘测定界界址点成果表 (J1, J2... 方位角与边长 CSV)
ovobj-converter input.ovobj --cadastral-table -o ./cadastral_out

# 5. 一键执行几何拓扑健康审计诊断
ovobj-converter input.ovobj --audit

# 6. 多核并行批量转换
ovobj-converter ./my_ovobj_dir --batch -j 8 --metrics -f shp,gpkg,dxf -o ./batch_results

# 7. 逆向打包：将 Shapefile / GeoJSON 打包生成 .ovobj
ovobj-converter my_parcels.shp --pack -o output.ovobj
```

<a id="sdk"></a>
### Python SDK 集成示例

```python
from pyovobj import (
    read_ovobj,
    convert_file,
    compute_ellipsoidal_area,
    attach_map_sheet_codes,
    eliminate_sliver_polygons,
    extract_cadastral_demarcation_table,
    Helmert2DTransform
)

# 1. 挂接国家基本比例尺图幅号与椭球面积
gdf = read_ovobj("parcels.ovobj", compute_metrics=True)
gdf = attach_map_sheet_codes(gdf, scale="10k", col_name="TFH")

# 2. 微小狭长碎瓣消除
clean_gdf, report = eliminate_sliver_polygons(gdf, min_area=1.0)
print(f"Merged {report['slivers_merged']} slivers into dominant neighbors.")

# 3. 生成首个图斑的地籍勘测界址点成果表
table_df = extract_cadastral_demarcation_table(clean_gdf.geometry.iloc[0])
print(table_df[["point_id", "proj_x_northing", "proj_y_easting", "distance_m", "azimuth_dms"]].head())

# 4. 二维四参数赫尔默特平差变换
src_pts = [[100.0, 200.0], [500.0, 200.0], [500.0, 600.0]]
dst_pts = [[1100.0, 2200.0], [1500.0, 2200.0], [1500.0, 2600.0]]
model = Helmert2DTransform.fit(src_pts, dst_pts)
print(f"Helmert Transform RMSE: {model.rmse:.6f}, Rotation: {model.rotation_deg:.4f} deg")
```

---

## 迭代路线图 (Roadmap)

- [x] 原生二进制位流增量解码算法与多环拓扑构建 (`v1.0.0`)
- [x] 100% 逐点零漂移真值盲测比对验证 (`v1.0.0`)
- [x] 9 大 GIS / CAD / 表格格式同步导出 (`v1.1.0`)
- [x] 逆向封装：Shapefile / GeoJSON / GeoPackage 打包生成 `.ovobj` (`v1.2.0`)
- [x] 多核并行高通量批量转换引擎 (`v1.2.0`)
- [x] STRtree 空间索引拓扑包含森林与布尔差分孔洞自愈 (`v1.3.x`)
- [x] 国家标准 CGCS2000 椭球辛普森数值积分与动态增量位流量化 (`v1.3.x`)
- [x] 纯数学 CGCS2000 高斯-克吕格正反投影与保拓扑自适应化简 (`v1.4.0`)
- [x] GB/T 13989-2012 分幅编码、碎瓣消除、地籍界址点表与四参数赫尔默特平差 (`v1.5.0`)
- [ ] 空间数据库直连：支持 PostgreSQL / PostGIS 双向批量入库与读取

---

<a id="ecosystem"></a>
## 开源项目矩阵

| 项目 | 定位 | 核心特性 |
|---|---|---|
| [**Claude-Desktop-Chinese**](https://github.com/good9527/Claude-Desktop-Chinese) | Claude Desktop 全量汉化 | 22,337 词条 100% 覆盖、ICU AST 零维校验、MSIX 受保护目录穿透、PowerShell 5.1/7+ 零 BOM |
| [**Antigravity-Chinese-Patch**](https://github.com/good9527/Antigravity-Chinese-Patch) | Google Antigravity 汉化补丁 | 四级自愈守护、内存流热注入、动态额度解析、111 项 CI 对抗测试 |
| [**win-automation-mcp**](https://github.com/good9527/win-automation-mcp) | Windows 桌面自动化 MCP | 原生 Win32 / UIAutomation API、13 个离线 MCP 工具、毫秒级窗口与键鼠控制 |
| [**ovobj-converter**](https://github.com/good9527/ovobj-converter) | 奥维 `.ovobj` 矢量解码器 | **本项目**：纯 Python 二进制逆向解析与编码、支持 SHP/DXF/GeoJSON/KML 等多格式转换 |
| [**china-medical-insurance**](https://github.com/good9527/china-medical-insurance) | 全国医保待遇估算平台 | 覆盖 348 个统筹区公开政策、7,184 项断言校验 · [在线访问](https://good9527.github.io/china-medical-insurance/) |

---

## 许可证与联系

- **开源协议**：[MIT License](LICENSE)
- **技术反馈与联系邮箱**：[keepkid0824@gmail.com](mailto:keepkid0824@gmail.com)
