# ⚙️ _Config — 全局配置
> 迁移时只需修改 VAULT_ROOT，无需改动任何其他文件。

---

## 路径配置

```
VAULT_ROOT = D:\ObsidianVaults\TheSecondKingdom-Agni_Migration
```

---

## Bureau 使用

所有 Bureau 在 Session Start 的 Step 0 读取本文件，获取 `VAULT_ROOT`。
后续所有路径以 `$VAULT_ROOT\` 为前缀：

```powershell
$VAULT_ROOT = "D:\ObsidianVaults\TheSecondKingdom-Agni_Migration"
Get-Content "$VAULT_ROOT\_Interrupt.md" -Encoding UTF8
```

### 迁移步骤
1. 复制整个 Vault 到新路径
2. 修改本文件中的 `VAULT_ROOT = ...`
3. 完成
