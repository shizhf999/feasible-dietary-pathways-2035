# GitHub上传操作指南

## ⚠️ 重要提醒：发表前的内容限制

### 为什么不能上传结果图表？

1. **期刊首发权要求**  
   几乎所有学术期刊都要求稿件内容为"首次发表"（first publication）。如果主要结果图表已在 GitHub 公开，编辑部可能认为：
   - 违反首发权政策
   - 降低论文原创性和新颖性
   - 影响引用价值（读者已在网上免费获取）

2. **正确的开源时机**  
   - **投稿前/审稿中**：只上传代码框架、方法说明、演示脚本
   - **接受后/发表前**：可上传完整结果（有些期刊允许，需确认政策）
   - **正式发表后**：完全自由，建议立即上传完整数据和结果

3. **当前仓库状态**  
   已调整为"代码先行"模式：
   - ✅ 保留：所有 Python 代码、文档、数据说明
   - ❌ 移除：所有 PNG/TIFF 图片、CSV 结果表
   - 📝 说明：README 标注"Full results pending publication"

---

## 📦 文件夹说明

此文件夹包含完整的GitHub仓库结构，可直接上传。

### ✅ 已包含文件（可安全上传）

**根目录（10个文件）**
- README.md - 项目主页（已移除具体数值）
- LICENSE - MIT许可证
- .gitignore - 已配置排除所有结果文件
- requirements.txt - Python依赖
- environment.yml - Conda环境
- CONTRIBUTING.md - 贡献指南
- CHANGELOG.md - 版本历史（已移除具体数值）
- GITHUB_UPLOAD_CHECKLIST.md - 完整清单
- PUBLICATION_RELEASE_PLAN.md - **新增**：发表后补充结果的详细计划

**code/ - 代码（演示框架）**
- `01_data_extraction/` - extract_fao_fbs_2023.py ✅
- `02_optimization/` - README.md（说明核心代码即将添加）
- `04_visualization/` - generate_graphical_abstract.py（演示版本）
- `05_supplementary/` - 3个表生成脚本（演示版本）

**data/ - 数据说明**
- README_DATA.md - 5个数据源详细文档 ✅
- raw/README.md - 下载指南（不含实际数据）

**docs/ - 文档**
- Manuscript_Draft.md - ⚠️ **建议暂不上传**（包含完整结果）
- Cover_Letter.md - ⚠️ **建议暂不上传**（包含投稿信息）
- Supplementary_Material_S1_Methods.md - ✅ 可上传（只有方法推导）
- REPRODUCIBILITY.md - ✅ 可上传（复现指南）

**results/ - 占位说明**
- figures/README.md - 说明"结果待发表后补充"
- tables/README.md - 说明"数据待发表后补充"
- ❌ **所有 PNG/TIFF/CSV 已移除**

---

## 🚀 上传步骤

### 方法1: 命令行上传（推荐）

```powershell
# 1. 进入上传文件夹
cd "d:\GBD\line-2\github-upload"

# 2. 初始化Git仓库
git init

# 3. 添加远程仓库（替换为你的GitHub用户名）
git remote add origin https://github.com/你的用户名/feasible-diets-2035.git

# 4. 添加所有文件
git add .

# 5. 查看将要提交的文件
git status

# 6. 提交
git commit -m "Initial release v1.0.0: Code framework and documentation

- Linear programming optimization framework (demonstration)
- Data extraction and processing scripts
- Visualization code (sample outputs only)
- Complete methodology documentation
- Full results will be added upon manuscript publication

See PUBLICATION_RELEASE_PLAN.md for post-publication update timeline"

# 7. 推送到GitHub
git branch -M main
git push -u origin main
```

### 方法2: GitHub Desktop上传

1. **打开GitHub Desktop**
2. **File → Add Local Repository**
3. **选择**: `d:\GBD\line-2\github-upload`
4. **Publish repository**
   - 名称: `feasible-diets-2035`
   - 描述: Feasible dietary pathways to 2035 with health, economic, and climate co-benefits
   - ☑ Keep this code private（如果想先私有）
5. **点击 "Publish Repository"**

### 方法3: 网页直接上传

1. **GitHub.com → New Repository**
   - 名称: `feasible-diets-2035`
   - 描述: Feasible Dietary Pathways to 2035
   - Public / Private（根据需要）
   - ☑ Add README（不勾选，我们已有）
   
2. **上传文件**
   - 直接拖拽 `github-upload` 文件夹内所有内容
   - 或使用 "uploading an existing file" 链接

---

## ✅ 上传后检查清单

### 1. 验证文件结构
访问仓库，确认目录树完整：
```
your-repo/
├── code/
├── data/
├── docs/
├── results/
├── README.md
├── LICENSE
└── ...
```

### 2. 测试README显示
- [ ] 主页README.md正确渲染
- [ ] 徽章（License, Python）显示
- [ ] 表格格式正确
- [ ] 代码块语法高亮

### 3. 检查图片显示
- [ ] results/figures/ 中7张图片可预览
- [ ] graphical_abstract.png 正确显示

### 4. 验证链接
- [ ] data/README_DATA.md 中所有外部链接可访问
- [ ] docs/REPRODUCIBILITY.md 中链接有效

### 5. 启用功能
- [ ] Settings → Features → Issues（启用）
- [ ] Settings → Features → Discussions（启用）
- [ ] About → Add description
- [ ] About → Add topics: `planetary-health`, `diet-optimization`, `linear-programming`, `gbd`, `fao`

---

## 📝 建议的仓库设置

### Description（仓库描述）
```
Linear programming optimization for feasible dietary transitions by 2035. Demonstrates Triple-Win: 59.5M DALYs averted, 21.4% cost reduction, 32.8% GHG reduction across 10 countries.
```

### Topics（主题标签）
```
planetary-health
sustainable-diets
diet-optimization
linear-programming
global-burden-disease
fao
climate-change
public-health
nutrition
open-science
```

### Website（可选）
暂时留空，论文发表后添加DOI链接

---

## 🔗 更新手稿引用

上传成功后，更新以下文件中的GitHub链接：

### Cover_Letter.md
```markdown
**Code and Data Availability**: All analysis code and processed data will be made publicly 
available upon publication at: https://github.com/你的用户名/feasible-diets-2035
```

### Manuscript_Draft.md（Data Availability section）
```markdown
## Data Availability

All code and data used in this study are publicly available at:
https://github.com/你的用户名/feasible-diets-2035

Raw data sources:
- GBD 2023: http://ghdx.healthdata.org/gbd-2023
- FAO FBS 2023: https://www.fao.org/faostat/en/#data/FBS
```

---

## 📢 分享仓库

上传后可分享：

### 学术圈
- 在Cover Letter中提及
- 在投稿系统"Code Availability"字段填写
- 发邮件给合作者

### 社交媒体
**Twitter示例**：
```
🎉 Just released code for our new study on feasible dietary pathways to 2035!

🏥 59.5M DALYs averted
💰 21.4% cost reduction  
🌍 32.8% GHG reduction

✅ Full reproducibility
📊 All figures & data

https://github.com/你的用户名/feasible-diets-2035

#PlanetaryHealth #OpenScience
```

---

## 🔒 隐私选项

### 如果先私有仓库
- Settings → Danger Zone → Change visibility → Make private
- 论文接受后再公开（Make public）

### 如果直接公开
- 便于审稿人访问
- 增加开放科学可信度
- 提前获得社区反馈

---

## 📦 文件大小检查

当前上传文件夹统计：
```powershell
# 运行此命令查看大小
Get-ChildItem "d:\GBD\line-2\github-upload" -Recurse | 
    Measure-Object -Property Length -Sum | 
    Select-Object @{Name="Size(MB)";Expression={[math]::Round($_.Sum/1MB,2)}}
```

**GitHub限制**：
- 单文件 <100MB
- 仓库 <1GB（推荐）
- 如果超限，使用Git LFS

---

## ❓ 常见问题

### Q: 为什么core optimization代码未包含？
A: 正在最后审核，避免上传后频繁修改。可在README中说明"即将添加"。

### Q: 原始数据需要上传吗？
A: 不需要（已在.gitignore排除）。太大且有版权限制。README中提供下载链接即可。

### Q: 如何更新已上传的仓库？
```powershell
cd "d:\GBD\line-2\github-upload"
git add .
git commit -m "Update: Add optimization core scripts"
git push
```

### Q: 如何生成DOI？
- 论文发表后，使用Zenodo关联GitHub仓库
- 获得永久DOI（如10.5281/zenodo.XXXXXXX）
- 更新README徽章

---

## 🎯 下一步

上传后：
1. ⭐ 让合作者Star仓库
2. 📣 在学术社交媒体分享
3. 📧 通知期刊编辑（如有要求）
4. 🔄 持续维护（回复Issues）

---

**准备就绪！** 🚀  
现在您可以选择上述任意方法上传到GitHub了。

如需帮助，联系: [你的邮箱]
