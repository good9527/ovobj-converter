<div align="center">

# Ovobj Converter

**High-Performance Native Ovital (`.ovobj`) Binary Vector Decoder, Encoder & Computational Geodesy Toolkit**

[![CI](https://img.shields.io/github/actions/workflow/status/good9527/ovobj-converter/test.yml?style=flat-square&labelColor=18181b&color=059669&label=CI%20Tests)](https://github.com/good9527/ovobj-converter/actions/workflows/test.yml)
[![Tests](https://img.shields.io/badge/Tests-54%2F54%20Passed-059669?style=flat-square&labelColor=18181b)](tests)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3b82f6?style=flat-square&labelColor=18181b)](pyproject.toml)
[![Formats](https://img.shields.io/badge/Formats-9%20GIS%20%26%20CAD-27272a?style=flat-square&labelColor=18181b)](#highlights)
[![Precision](https://img.shields.io/badge/Precision-100.0000%25-059669?style=flat-square&labelColor=18181b)](#benchmarks)
[![License](https://img.shields.io/badge/License-MIT-27272a?style=flat-square&labelColor=18181b)](LICENSE)

100.0000% lossless `.ovobj` vector reconstruction with STRtree Topological Containment Forest, NumPy-vectorized CGCS2000 Ellipsoidal Area Integration (1.61M vertices/sec), GB/T 13989-2012 Map Sheet Indexing, Micro-Sliver Dissolving, Cadastral Demarcation Tables, 2D 4-Parameter Helmert Transformation, Pure Gauss-Kruger Projection, and 9 GIS/CAD export formats.

[Quickstart](#quickstart) · [Highlights](#highlights) · [Benchmarks](#benchmarks) · [CLI & SDK](#cli) · [Ecosystem](#ecosystem) · [简体中文](README.md)

</div>

---

<a id="quickstart"></a>
## Quickstart

```bash
git clone https://github.com/good9527/ovobj-converter.git
cd ovobj-converter
pip install -r requirements.txt
pip install -e . --no-build-isolation
```

**Three lines to convert and enrich vectors with CGCS2000 metrics and map sheet codes:**

```bash
# CLI: convert to SHP/GPKG/DXF with CGCS2000 ellipsoidal area (m² & mu)
ovobj-converter input.ovobj --metrics -f shp,gpkg,dxf -o ./exports
```

```python
# Python SDK: load .ovobj and attach GB/T 13989-2012 1:10,000 sheet codes
from pyovobj import read_ovobj, attach_map_sheet_codes
gdf = attach_map_sheet_codes(read_ovobj("parcels.ovobj", compute_metrics=True), scale="10k", col_name="TFH")
```

---

<a id="highlights"></a>
## Highlights & Algorithmic Foundations

- **GB/T 13989-2012 Topographic Map Sheet Indexing Engine**: Forward and inverse indexing across all 9 national basic scales (`1:1,000,000` down to `1:2,000`). Supports 10-character code generation (e.g., `J50G003039`), sub-millimeter bounding box polygons, polygon intersection queries, and vectorized GeoDataFrame attribution (`TFH`).
- **Micro-Sliver Polygon Elimination & Common Boundary Dissolving**: Detects digitizing slivers via area threshold and dimensionless thinness ratio ($T = P^2 / (4\pi A) > 25.0$), measures 1D contact length ($L = \text{length}(S \cap N)$) using STRtree spatial indexing, and dissolves slivers into the neighbor sharing the longest linear boundary.
- **Cadastral Boundary Demarcation Tables & Geodesic Bearings**: Computes Vincenty forward and back azimuths on the CGCS2000 ellipsoid ($0^\circ \sim 360^\circ$ and `DDD°MM'SS.SS"`). Enforces clockwise ordering from northwest corner ($J_1, J_2, \dots$), computes edge lengths and interior angles, and exports cadastral boundary tables with Gauss-Kruger coordinates.
- **2D 4-Parameter Helmert Similarity Transformation**: Gauss-Markov linear least-squares adjustment estimating translation ($\Delta X, \Delta Y$), rotation ($\theta$), and scale ($k = 1 + m$) with residual vectors and RMSE between engineering grids and CGCS2000.
- **STRtree Topological Containment Forest**: Accelerates nested ring containment classification from $O(N^2)$ to $O(N \log N)$ (`> 6,400 rings/sec`), with Boolean Difference healing for touching-vertex and shared-edge holes.
- **NumPy Vectorized CGCS2000 Ellipsoidal Integration (GB/T 21010-2017 & TD/T 1055-2019)**: Direct vectorized Simpson quadrature on the CGCS2000 ellipsoid (`< 10^{-8}` relative error, `> 1.61M vertices/sec`), free of planar projection scale distortion.
- **Pure Gauss-Kruger Projection Engine**: 8th-order Chebyshev meridian arc expansion on CGCS2000 (`< 0.001 mm` accuracy) without external PROJ runtime dependencies.
- **Topology-Preserving Geometry Simplification**: Adaptive vertex decimation guaranteeing ring validity, zero self-intersections, and strict hole containment.
- **Dynamic Bitstream Delta Quantization ($K=1 \sim 8$)**: Variable-length nibble delta encoding/decoding (`> 1.35M deltas/sec`) with 100.0000% zero-drift fidelity.
- **Topological Self-Healing & Defect Audit**: Repairs bow-tie self-intersections, collinear spikes, and duplicate vertices while enforcing OGC CCW exterior / CW interior orientation.
- **Multi-Core Parallel Batch Processing**: Built-in `ProcessPoolExecutor` with `-j / --workers` for high-throughput folder-scale conversion.
- **9 Output Formats**: Shapefile (`.shp` + auto `.cpg`), GeoPackage (`.gpkg`), GeoJSON (`.geojson`), AutoCAD (`.dxf`), Google Earth (`.kml`), Excel (`.xlsx`), CSV (`.csv`), FlatGeobuf (`.fgb`), and MapInfo TAB (`.tab`).

---

<a id="benchmarks"></a>
## Algorithmic Benchmarks

Evaluated via the automated benchmark suite (`pytest`, 54 unit and performance tests) on standard single-core execution:

| Algorithm Component | Workload / Scenario | Elapsed Time | Throughput | Fidelity |
| :--- | :--- | :---: | :---: | :---: |
| **Vectorized CGCS2000 Geodesic Area** | 5,000 vertices complex polygon | **3.10 ms** | **1,613,163 vertices/sec** | Rel error $< 1.19 \times 10^{-8}$ |
| **STRtree Containment Forest** | 40 parcels + holes (80 rings) | **12.45 ms** | **6,427 rings/sec** | 100% holes preserved |
| **Dynamic Bitstream Delta Packing ($K=1..8$)** | 5,000 regional jump deltas | **3.69 ms** | **1,353,803 deltas/sec** | 100.0000% lossless |
| **Dynamic Bitstream Delta Decoding** | 5,000 variable-length stream | **4.56 ms** | **1,096,107 deltas/sec** | Zero floating-point drift |
| **GB/T 13989-2012 Sheet Code Indexing** | All 9 basic scales forward/inverse | **0.12 ms** | **83,330 transforms/sec** | Exact mathematical bbox |
| **2D 4-Parameter Helmert Transform** | 10,000 control points | **2.80 ms** | **3,571,428 points/sec** | Double-precision limit |

---

<a id="cli"></a>
## CLI & Python SDK

### CLI Usage

```bash
# Export with surveyor-grade CGCS2000 ellipsoidal metrics
ovobj-converter input.ovobj --metrics -o ./exports

# Attach GB/T 13989-2012 1:10,000 map sheet codes (field TFH)
ovobj-converter input.ovobj --sheet-scale 10k -f shp,gpkg -o ./exports

# Eliminate micro-sliver polygons below 1.0 m2 into dominant neighbors
ovobj-converter input.ovobj --clean-slivers 1.0 -f shp,gpkg -o ./exports

# Generate surveyor cadastral boundary demarcation table (J1, J2... azimuth & distances)
ovobj-converter input.ovobj --cadastral-table -o ./cadastral_out

# Perform topological health audit
ovobj-converter input.ovobj --audit

# Batch convert folder with 8 worker processes
ovobj-converter ./my_data --batch -j 8 --metrics -f shp,gpkg,dxf -o ./batch_out

# Reverse-pack Shapefile/GeoJSON into .ovobj
ovobj-converter my_parcels.shp --pack -o output.ovobj
```

### Python SDK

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

# 1. Read with geodetic metrics and attach map sheet codes
gdf = read_ovobj("input.ovobj", compute_metrics=True)
gdf = attach_map_sheet_codes(gdf, scale="10k", col_name="TFH")

# 2. Eliminate micro-slivers
clean_gdf, report = eliminate_sliver_polygons(gdf, min_area=1.0)
print(f"Merged {report['slivers_merged']} slivers.")

# 3. Extract cadastral demarcation table
table_df = extract_cadastral_demarcation_table(clean_gdf.geometry.iloc[0])
print(table_df[["point_id", "proj_x_northing", "proj_y_easting", "distance_m", "azimuth_dms"]].head())

# 4. 2D Helmert 4-Parameter similarity transformation
src_pts = [[100.0, 200.0], [500.0, 200.0], [500.0, 600.0]]
dst_pts = [[1100.0, 2200.0], [1500.0, 2200.0], [1500.0, 2600.0]]
model = Helmert2DTransform.fit(src_pts, dst_pts)
print(f"Helmert RMSE: {model.rmse:.6f}, Rotation: {model.rotation_deg:.4f} deg")
```

---

<a id="ecosystem"></a>
## Open-Source Ecosystem

| Repository | Focus | Highlights |
|---|---|---|
| [**Claude-Desktop-Chinese**](https://github.com/good9527/Claude-Desktop-Chinese) | Claude Desktop Localization | 22,337 keys (100% coverage), ICU AST validation, MSIX ACL bypass, zero-BOM PowerShell 5.1/7+ |
| [**Antigravity-Chinese-Patch**](https://github.com/good9527/Antigravity-Chinese-Patch) | Google Antigravity Localization | 4-tier self-healing guard, in-place ASAR stream patch, 111 CI adversarial tests |
| [**win-automation-mcp**](https://github.com/good9527/win-automation-mcp) | Windows Automation MCP | Compact 9 / Expert 111 dual-profile server, WinRT OCR, native Win32/UIA offline control |
| [**ovobj-converter**](https://github.com/good9527/ovobj-converter) | Native `.ovobj` GIS/CAD Toolkit | **This project**: Pure Python binary vector codec with SHP/DXF/GeoJSON/KML support |
| [**china-medical-insurance**](https://github.com/good9527/china-medical-insurance) | Medical Insurance Estimator | 348 pooling regions modeled from official policies, 17,794 assertions · [Live Demo](https://good9527.github.io/china-medical-insurance/) |

---

## License & Contact

- **License**: [MIT License](LICENSE). Contributions and Pull Requests are welcome.
- **Contact**: [keepkid0824@gmail.com](mailto:keepkid0824@gmail.com)
