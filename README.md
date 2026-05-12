# Codex 宠物集合

这里收集了一些自定义 Codex 宠物。每个宠物都是一个独立目录，包含运行所需的 `pet.json` 和 `spritesheet.webp`，以及用于展示和索引的元信息。

## 宠物列表

| 宠物 | 作者 | 预览 | 路径 |
| --- | --- | --- | --- |
| 绯雪 | jstart | ![绯雪动作预览](pets/feixue/preview/contact-sheet.png) | `pets/feixue` |

完整索引见 [pets.json](pets.json)。

## 安装方式

把想使用的宠物目录复制到 Codex 的宠物目录即可。

Windows 示例：

```powershell
Copy-Item -Recurse .\pets\feixue "$env:USERPROFILE\.codex\pets\feixue"
```

安装后的目录结构应类似：

```text
%USERPROFILE%\.codex\pets\feixue\
  pet.json
  spritesheet.webp
```

如果 Codex 已经在运行，安装后可能需要重启 Codex，或重新加载宠物列表。

## 目录规范

新增宠物时，建议使用下面的结构：

```text
pets/
  pet-id/
    pet.json
    spritesheet.webp
    submission.json
    preview/
      contact-sheet.png
    README.md
```

文件说明：

- `pet.json`：Codex 运行宠物所需的元数据。
- `spritesheet.webp`：Codex 运行宠物所需的动画图集。
- `submission.json`：仓库索引、作者、来源、标签和授权信息，不是运行必需文件。
- `preview/contact-sheet.png`：GitHub 展示用预览图，不是运行必需文件。
- `README.md`：单个宠物的简短说明。

新增宠物后，也建议同步更新根目录的 `pets.json` 和宠物列表。

## 版权说明

本仓库可能包含基于已有角色制作的非官方同人 Codex 宠物。相关角色版权归原版权方所有。本仓库仅用于非商业分享与学习展示，不代表原版权方，也未获得官方背书。
