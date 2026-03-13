左中右三區塊

用途

LOGO / TITLE / 操作區

上方工具列

[Logo]      [Title]                [User Menu]

HTML

<div class="row">
  <div class="left">Logo</div>

  <div class="center">Dashboard</div>

  <div class="right">User</div>
</div>


CSS

.row {
  display: flex;
  align-items: center;
}

.center {
  margin: auto;
}

.right {
  margin-left: auto;
}
3️⃣ 控制區靠右（最常見 Dashboard）