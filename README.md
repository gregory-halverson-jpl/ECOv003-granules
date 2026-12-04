# ECOSTRESS Collection 3 Granule Utilities

[![CI](https://github.com/ECOSTRESS-Collection-3/ECOv003-granules/actions/workflows/ci.yml/badge.svg)](https://github.com/ECOSTRESS-Collection-3/ECOv003-granules/actions/workflows/ci.yml)

[Gregory H. Halverson](https://github.com/gregory-halverson-jpl) (they/them)<br>
[gregory.h.halverson@jpl.nasa.gov](mailto:gregory.h.halverson@jpl.nasa.gov)<br>
NASA Jet Propulsion Laboratory 329G

ECOv003-granules is a Python library for working with ECOSTRESS Collection 3 data products. It opens granule files, identifies the product type, and exposes the metadata, geometry, and raster layers through product-specific wrapper classes.

`open_granule(path)` supports either an extracted granule directory or a ZIP archive. It recognizes the Collection 3 `L1CT_RAD`, `L2T_LSTE`, `L2T_STARS`, `L3T_ETAUX`, `L3T_JET`, `L4T_ESI`, and `L4T_WUE` products, and raises an explicit error for unsupported products, missing paths, invalid path types, or malformed ZIP archives. Tiled granules expose available TIFF layer filenames and variables from either storage format; an empty granule has no discovered layers.

## ECOSTRESS Granules Data Layers

This document provides a detailed listing of the data layers available in the ECOSTRESS granules for various products, including L2T STARS, L3T ETAUX, L3T JET, L4T ESI, and L4T WUE.

### L2T STARS NDVI & Albedo Product

| **Name** | **Description** | **Type** | **Units** | **Fill Value** | **No Data Value** | **Valid Min** | **Valid Max** | **Scale Factor** |**Size** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | -- |
| NDVI | Normalized Difference Vegetation Index | float32 | Index | NaN | N/A | -1 | 1 | N/A | 12.96 mb |
| NDVI-UQ | NDVI Uncertainty | float32 | Index | NaN | N/A | -1 | 1 | N/A | 12.96 mb |
| NDVI-bias | NDVI Bias | float32 | Index | NaN | N/A | N/A | N/A | N/A | 12.96 mb |
| NDVI-bias-UQ | NDVI Bias Uncertainty | float32 | Index | NaN | N/A | N/A | N/A | N/A | 12.96 mb |
| albedo | Albedo | float32 | Ratio | NaN | N/A | 0 | 1 | N/A | 12.96 mb |
| albedo-UQ | Albedo Uncertainty | float32 | Ratio | NaN | N/A | 0 | 1 | N/A | 12.96 mb |
| albedo-bias | Albedo Bias | float32 | Ratio | NaN | N/A | N/A | N/A | N/A | 12.96 mb |
| albedo-bias-UQ | Albedo Bias Uncertainty | float32 | Ratio | NaN | N/A | N/A | N/A | N/A | 12.96 mb |

### L3T ETAUX Ecosystem Auxiliary Inputs Product

| **Name** | **Description** | **Type** | **Units** | **Fill Value** | **No Data Value** | **Valid Min** | **Valid Max** | **Scale Factor** |**Size** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | -- |
| Ta | Near-surface air temperature | float32 | $$^\circ\text{C}$$ | NaN | N/A | N/A | N/A | N/A | 9.83 MB |
| RH | Relative Humidity | float32 | Ratio | NaN | N/A | 0 | 1 | N/A | 9.83 MB |
| Rg | Global Radiation | float32 | $$\text{W m}^{-2}$$ | NaN | N/A | 0 | N/A | N/A | 9.83 MB |
| Rn | Net Radiation | float32 | $$\text{W m}^{-2}$$ | NaN | N/A | 0 | N/A | N/A | 9.83 MB |
| SM | Soil Moisture | float32 | Ratio | NaN | N/A | 0 | 1 | N/A | 9.83 MB |
| cloud | Cloud mask | uint8 | Mask | 255 | N/A | 0 | 1 | N/A | 2.46 MB |
| water | Water mask | uint8 | Mask | 255 | N/A | 0 | 1 | N/A | 2.46 MB |

### L3T JET Evapotranspiration Product

| **Name** | **Description** | **Type** | **Units** | **Fill Value** | **No Data Value** | **Valid Min** | **Valid Max** | **Scale Factor** |**Size** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | -- |
| PTJPLSMinst | PT-JPL-SM Instantaneous | float32 | $$\text{W m}^{-2}$$ | NaN | N/A | N/A | N/A | N/A | 9.83 MB |
| PTJPLSMdaily | PT-JPL-SM Daily | float32 | $$\text{mm day}^{-1}$$ | NaN | N/A | N/A | N/A | N/A | 9.83 MB |
| STICJPLinst | STIC-JPL Instantaneous | float32 | $$\text{W m}^{-2}$$ | NaN | N/A | N/A | N/A | N/A | 9.83 MB |
| STICJPLdaily | STIC-JPL Daily | float32 | $$\text{mm day}^{-1}$$ | NaN | N/A | N/A | N/A | N/A | 9.83 MB |
| BESSJPLdaily | BESS-JPL Daily | float32 | $$\text{mm day}^{-1}$$ | NaN | N/A | N/A | N/A | N/A | 9.83 MB |
| PMJPLdaily | PM-JPL (MOD16) Daily | float32 | $$\text{mm day}^{-1}$$ | NaN | N/A | N/A | N/A | N/A | 9.83 MB |
| ETdaily | Daily Evapotranspiration | float32 | $$\text{mm day}^{-1}$$ | NaN | N/A | N/A | N/A | N/A | 9.83 MB |
| ETuncertainty | Daily Evapotranspiration Uncertainty | float32 | $$\text{mm day}^{-1}$$ | NaN | N/A | N/A | N/A | N/A | 9.83 MB |
| PTJPLSMcanopy | PT-JPL-SM Canopy | float32 | proportion | NaN | N/A | N/A | N/A | N/A | 9.83 MB |
| STICJPLcanopy | STIC-JPL Canopy | float32 | proportion | NaN | N/A | N/A | N/A | N/A | 9.83 MB |
| PTJPLSMsoil | PT-JPL-SM Soil | float32 | proportion | NaN | N/A | N/A | N/A | N/A | 9.83 MB |
| PTJPLSMinterception | PT-JPL-SM Interception | float32 | proportion | NaN | N/A | N/A | N/A | N/A | 9.83 MB |
| cloud | Cloud mask | uint8 | Mask | 255 | N/A | 0 | 1 | N/A | 2.46 MB |
| water | Water mask | uint8 | Mask | 255 | N/A | 0 | 1 | N/A | 2.46 MB |

### L4T ESI Product

| **Name** | **Description** | **Type** | **Units** | **Fill Value** | **No Data Value** | **Valid Min** | **Valid Max** | **Scale Factor** |**Size** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | -- |
| ESI | Evaporative Stress Index | float32 | Ratio | NaN | N/A | 0 | 1 | N/A | 9.83 MB |
| PET | Potential Evapotranspiration | float32 | $$\text{mm day}^{-1}$$ | NaN | N/A | N/A | N/A | N/A | 9.83 MB |
| cloud | Cloud mask | uint8 | Mask | 255 | N/A | 0 | 1 | N/A | 2.46 MB |
| water | Water mask | uint8 | Mask | 255 | N/A | 0 | 1 | N/A | 2.46 MB |

### L4T WUE Product

| **Name** | **Description** | **Type** | **Units** | **Fill Value** | **No Data Value** | **Valid Min** | **Valid Max** | **Scale Factor** |**Size** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | -- |
| WUE | Water Use Efficiency | float32 | $$\text{g C kg}^{-1} \text{H}_2\text{O}$$ | NaN | N/A | 0 | 1 | N/A | 9.83 MB |
| GPP | Gross Primary Production | float32 | $$\mu\text{mol m}^{-2} \text{s}^{-1}$$ | NaN | N/A | N/A | N/A | N/A | 9.83 MB |
| cloud | Cloud mask | uint8 | Mask | 255 | N/A | 0 | 1 | N/A | 2.46 MB |
| water | Water mask | uint8 | Mask | 255 | N/A | 0 | 1 | N/A | 2.46 MB |

## Release History

| **Version** | **Date** | **Summary** |
| --- | --- | --- |
| **v1.14.0** | 2026-11-10 | Added `L3T_ETAUX` dispatch and `L1CT_RAD` prefix support in `open_granule`; enabled extracted directory support alongside ZIP archives in `ECOSTRESSTiledGranule`; added canonical `L2T_STARS` product reporting and fixed `L3TETAUX.RH` layer lookup; replaced custom `Timer` with `time.perf_counter()`; added comprehensive dispatch and storage unit tests. |
| **v1.13.0 – v1.13.2** | 2025-11-17 – 2026-04-28 | Added instantaneous STIC layer (`STICJPLinst`) to `L3T_JET` writer and documentation; updated CI matrix to Python 3.10–3.14. |
| **v1.12.0** | 2025-11-12 | Added instantaneous-to-daylight ET-to-LE scale factors in `L3T_JET` metadata and renamed `ETinstUncertainty` to `ETuncertainty`. |
| **v1.11.0** | 2025-10-07 | Added soil moisture (`SM`) output layer to `write_L3T_ETAUX`. |
| **v1.9.0 – v1.10.0** | 2025-10-01 | Removed water masking on `ETdaily` (`L3T_JET`) and meteorological/radiation inputs (`Ta`, `RH`, `Rn`, `Rg` in `L3T_ETAUX`); switched package version lookup to `importlib.metadata`. |
| **v1.6.0 – v1.8.0** | 2025-09-08 – 2025-09-12 | Removed `BuildID` from tiled granule filenames and stored it explicitly in `StandardMetadata`; simplified `generate_granule_name` API; updated `L2T_STARS` timestamps to date-only (`%Y%m%d`) format; prioritized `L3TETAUX` over legacy `L3T_MET`/`L3T_SEB`/`L3T_SM` exports. |
| **v1.4.0 – v1.5.0** | 2025-07-17 – 2025-07-18 | Added bias and bias-uncertainty layers (`NDVI-bias`, `NDVI-bias-UQ`, `albedo-bias`, `albedo-bias-UQ`) to `L2TSTARS`. |
| **v1.2.0 – v1.3.0** | 2025-05-13 – 2025-05-15 | Added individual model daily ET layers (`PTJPLSMdaily`, `STICJPLdaily`, `BESSJPLdaily`, `PMJPLdaily`) to `L3T_JET`; introduced `L3TETAUX` and `write_L3T_ETAUX`. |
| **v1.0.0 – v1.1.0** | 2025-05-06 | Added product writer functions (`write_L3T_JET`, `write_L3T_MET`, `write_L3T_SEB`, `write_L3T_SM`, `write_L4T_ESI`, `write_L4T_WUE`), product constants, `Ta` layer naming fix, and parameterized Collection `003` naming. |
| **v0.1.1** | 2025-03-11 | Initial Collection 3 release forked from `ECOv002-granules` with core granule reader classes and CI workflow. |

## Known Issues

* **Obsolete `include_COG` flag in `ECOSTRESSTiledGranule.add_layer` ([#17](https://github.com/ECOSTRESS-Collection-3/ECOv003-granules/issues/17)):** `add_layer` still accepts `include_COG: bool = True` and `include_geojpeg: bool = True` flags, even though GeoJPEG-only output was removed and passing `include_COG=False` results in a no-op.
* **Missing comma in `L1CTRAD.variables`:** In `ECOv003_granules/L1CTRAD.py`, `"data_quality_5"` is missing a trailing comma in the `variables` list literal, causing string concatenation into `"data_quality_5water"`.
* **Legacy `L1CT_RED` dispatch alias:** `open_granule` retains `"ECOv003_L1CT_RED"` alongside `"ECOv003_L1CT_RAD"` for backward compatibility with early Collection 3 test granules.
* **Unused `ECOv002-granules` dependency:** `pyproject.toml` still declares `ECOv002-granules` in `dependencies` despite no remaining imports in `ECOv003_granules`.