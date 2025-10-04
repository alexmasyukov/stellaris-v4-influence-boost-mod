# "影响力提升"模组使用说明

## 描述
此模组为群星（Stellaris）游戏添加了一个法令，可大幅增加影响力产出（每月+100）。

## 安装
1. 将 `my_influence` 文件夹复制到群星模组目录：
   - **Windows**: `Documents\Paradox Interactive\Stellaris\mod\`
   - **Mac**: `~/Documents/Paradox Interactive/Stellaris/mod/`
   - **Linux**: `~/.local/share/Paradox Interactive/Stellaris/mod/`

2. 将 `my_influence.mod` 文件复制到同一 `mod` 目录

3. 启动群星启动器，在模组列表中启用"Influence Boost"模组

## 使用方法

### 法令
模组添加了一个战役类法令：

**模组 – 影响力提升计划**
- 效果：每月+100影响力
- 费用：10能量币（激活）
- 维护：每月10能量币
- 持续时间：无限（直到您禁用）
- 缩放：否（费用不随帝国规模增加）

### 激活方法：
1. 打开"法令和战役"菜单（顶部面板按钮或F4键）
2. 转到"战役"选项卡
3. 找到"模组 – 影响力提升计划"法令
4. 点击"激活"
5. 法令将持续有效，直到您禁用它

## 自定义设置

如果要修改模组参数，请编辑文件：
`my_influence/common/edicts/00_influence_boost_edicts.txt`

### 可调整参数：

**1. 每月影响力数量：**
```
modifier = {
    country_base_influence_produces_add = 100  # 更改此数值
}
```

**2. 能量币费用：**
```
resources = {
    category = campaigns
    cost = {
        energy = 10  # 激活费用
    }
    upkeep = {
        energy = 10  # 每月维护费用
    }
}
```

## 兼容性
- 兼容群星4.0及以上版本（已在v4.1.3测试）
- 兼容所有DLC
- 兼容大多数其他模组
- 不修改游戏基础文件

## 支持语言
- 简体中文
- English（英语）
- Русский（俄语）

## 技术信息
详细技术信息请查看 `DETAILS.md` 文件

## 卸载模组
1. 在游戏中禁用法令（如果已激活）
2. 保存游戏
3. 退出游戏
4. 在启动器中禁用模组
5. 从模组目录删除 `my_influence` 文件夹和 `my_influence.mod` 文件

## 支持
此模组为群星4.0+创建。如遇问题，请检查：
- 游戏版本（必须是4.0+）
- 模组已在启动器中启用
- 与其他修改影响力的模组无冲突

---

**模组版本：** 1.0.0
**兼容性：** 群星 v4.1.3+
