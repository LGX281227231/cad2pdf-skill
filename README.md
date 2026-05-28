# CAD2PDF v2.0

CAD图纸转矢量PDF —— 自动按图框拆页，完整渲染中文、标注、填充。

## 功能

- 📐 ezdxf原生渲染引擎，HATCH填充/尺寸标注/块引用完整保留
- ✂️ 自动检测粉紫色图框，每框一页PDF
- 🔍 自动检测大样图区域，独立页面
- 🈶 天正MBCS编码自动解码（`\M+5CDE2` → "外"）
- 📏 DIMENSION标注位置自动修复
- 🔢 索引圆圈编号SHX丢失时自动补绘
- 🎨 黑白输出，不同材质用不同灰度区分

## 安装

```bash
# Python依赖
pip install ezdxf matplotlib

# DWG支持（可选）
# 安装 ODA File Converter
```

## 使用

```bash
# DXF转PDF
python3 scripts/dxf2pdf.py 图纸.dxf 输出.pdf --paper A3 --dpi 300

# DWG转PDF（需要ODA File Converter）
bash cad2pdf.sh 图纸.dwg 输出.pdf

# Shell封装
bash cad2pdf.sh 图纸.dxf 输出.pdf --paper A2
```

## 参数

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `--paper` | 纸张大小 (A0~A4) | A3 |
| `--dpi` | 输出分辨率 | 300 |

## 技术架构

```
输入DXF → 预处理(MBCS解码/DIM修复/字体替换/编号补全)
       → 页面检测(粉紫色图框 + 大样图聚类)
       → ezdxf原生渲染(黑白)
       → 多页PDF输出
```

## 依赖

- Python 3.8+
- ezdxf >= 1.4
- matplotlib
- Noto Sans CJK 字体（`fonts-noto-cjk`）

## License

MIT
