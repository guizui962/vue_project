<template>
  <section id="scams" class="section">
    <div class="container">
      <h2>常见诈骗类型</h2>
      <ul class="cards">
        <li class="card">
          <h3>冒充公检法</h3>
          <p>以“涉嫌违法”“资金冻结”为由，诱导添加陌生账号、转账或提供隐私信息。</p>
        </li>
        <li class="card">
          <h3>刷单返利</h3>
          <p>先小额返利博取信任，再以“充值升级”骗取大额资金，提现即失联。</p>
        </li>
        <li class="card">
          <h3>虚假投资理财</h3>
          <p>打着“内幕消息”“稳稳赚”旗号，拉人进群、引导下载虚假APP，最终无法提现。</p>
        </li>
        <li class="card">
          <h3>网购与物流诈骗</h3>
          <p>伪造购物/快递页面或短信，诱导点击钓鱼链接并套取银行卡、支付密码。</p>
        </li>
        <li class="card">
          <h3>兼职与招聘陷阱</h3>
          <p>以高薪为饵，要求缴纳“培训费/保证金”或提交大量个人隐私资料。</p>
        </li>
        <li class="card">
          <h3>冒充熟人借钱</h3>
          <p>盗号或克隆头像昵称，通过社交平台私信借钱，常伴随“急、保密”等话术。</p>
        </li>
      </ul>
    </div>
  </section>
</template>

<script setup lang="ts">
</script>

<style scoped>
.section { padding: 48px 16px; }
.container { max-width: 960px; margin: 0 auto; }
h2 { margin: 0 0 16px; font-size: 1.6rem; }
.cards {
  list-style: none;
  padding: 0;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
}
.card {
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  padding: 16px;
  box-shadow: 0 1px 2px rgba(0,0,0,0.03);
}
.card h3 { margin: 0 0 8px; font-size: 1.1rem; }
.card p { margin: 0; color: #374151; line-height: 1.6; }
@media (max-width: 960px) {
  .cards { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@media (max-width: 640px) {
  .cards { grid-template-columns: 1fr; }
}
</style>

