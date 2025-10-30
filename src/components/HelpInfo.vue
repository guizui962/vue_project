<template>
  <section id="help" class="section">
    <div class="container">
      <h2>遇到疑似诈骗怎么办？</h2>
      <div class="grid">
        <div class="box">
          <h3>立即止损</h3>
          <p>立刻停止与对方联系，及时挂断电话、关闭可疑网页与APP，不再转账或提供任何信息。</p>
        </div>
        <div class="box">
          <h3>保留证据</h3>
          <p>保留聊天记录、转账记录、收款账户、网站链接、APP名称等信息，切勿删除。</p>
        </div>
        <div class="box">
          <h3>及时报警</h3>
          <p>第一时间拨打 <strong>110</strong> 报警，或通过 <strong>国家反诈中心APP</strong> 提交线索。</p>
        </div>
        <div class="box">
          <h3>咨询求助</h3>
          <p>联系银行支付机构申请止付、冻结；向身边亲友或用人单位核验与求助。</p>
        </div>
      </div>
      <div class="hotline">
        全国统一报警电话：<strong>110</strong> ｜ 反诈咨询：<strong>96110</strong>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
</script>

<style scoped>
.section { padding: 48px 16px; }
.container { max-width: 960px; margin: 0 auto; }
h2 { margin: 0 0 16px; font-size: 1.6rem; }
.grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
}
.box {
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  padding: 16px;
}
.box h3 { margin: 0 0 8px; font-size: 1.1rem; }
.box p { margin: 0; color: #374151; line-height: 1.7; }
.hotline {
  margin-top: 20px;
  background: #111827;
  color: #fff;
  padding: 12px 16px;
  border-radius: 10px;
  text-align: center;
}
@media (max-width: 800px) {
  .grid { grid-template-columns: 1fr; }
}
</style>

