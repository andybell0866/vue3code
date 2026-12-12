# 阶段 20-任务6.PBL-购物车持久化与结算

**对应子任务**：任务6.PBL 实现购物车持久化与结算功能
**阶段类型**：代码·扩展

## 本阶段状态

购物车刷新不丢失（localStorage），结账页完成下单流程。

## 相对上一阶段的变化

- cart.ts 启动时从 localStorage 恢复 + watch(items, {deep:true}) 自动保存
- Checkout.vue 完整结算表单 + 校验 + 价格明细 + submitOrder（创建订单→清空购物车→跳转）

## 运行

```bash
cd 20-任务6.PBL-购物车持久化与结算
npm run dev
```

> 完整演进说明见项目根目录《模块5-6项目代码递进式拆解.md》。
