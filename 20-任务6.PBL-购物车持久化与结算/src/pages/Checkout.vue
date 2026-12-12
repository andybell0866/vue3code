<template>
  <div class="checkout">
    <h2 class="page-title">订单结算</h2>

    <div class="checkout-container">
      <div class="checkout-form">
        <section class="form-section">
          <h3 class="section-title">收货地址</h3>

          <div class="form-group">
            <label>收货人:</label>
            <input v-model="orderForm.receiverName" type="text" placeholder="请输入收货人名字" />
          </div>

          <div class="form-group">
            <label>手机号码:</label>
            <input v-model="orderForm.phone" type="tel" placeholder="请输入手机号码" />
          </div>

          <div class="form-group">
            <label>收货地址:</label>
            <input v-model="orderForm.address" type="text" placeholder="请输入详细地址" />
          </div>

          <div class="form-row">
            <div class="form-group">
              <label>城市:</label>
              <input v-model="orderForm.city" type="text" placeholder="城市" />
            </div>
            <div class="form-group">
              <label>邮编:</label>
              <input v-model="orderForm.zipCode" type="text" placeholder="邮编（可选）" />
            </div>
          </div>
        </section>

        <section class="form-section">
          <h3 class="section-title">配送方式</h3>

          <div class="radio-group">
            <div class="radio-option">
              <input id="standard" v-model="orderForm.delivery" type="radio" value="standard" />
              <label for="standard">标准配送 (5-7天) - 免费</label>
            </div>
            <div class="radio-option">
              <input id="express" v-model="orderForm.delivery" type="radio" value="express" />
              <label for="express">快速配送 (2-3天) - ¥10</label>
            </div>
          </div>
        </section>

        <section class="form-section">
          <h3 class="section-title">支付方式</h3>

          <div class="radio-group">
            <div class="radio-option">
              <input id="card" v-model="orderForm.payment" type="radio" value="card" />
              <label for="card">信用卡/借记卡</label>
            </div>
            <div class="radio-option">
              <input id="wechat" v-model="orderForm.payment" type="radio" value="wechat" />
              <label for="wechat">微信支付</label>
            </div>
            <div class="radio-option">
              <input id="alipay" v-model="orderForm.payment" type="radio" value="alipay" />
              <label for="alipay">支付宝</label>
            </div>
          </div>
        </section>
      </div>

      <aside class="order-summary">
        <div class="summary-card">
          <h3>订单信息</h3>

          <div class="summary-items">
            <div class="summary-item">
              <span>商品数量:</span>
              <span>{{ totalItems }}</span>
            </div>
            <div class="summary-item">
              <span>商品总价:</span>
              <span>¥{{ subtotal.toFixed(2) }}</span>
            </div>
            <div class="summary-item" v-if="couponDiscount > 0">
              <span>优惠:</span>
              <span class="discount">-¥{{ couponDiscount.toFixed(2) }}</span>
            </div>
            <div class="summary-item">
              <span>配送费:</span>
              <span>{{ shippingFee.toFixed(2) === '0.00' ? '免费' : '¥' + shippingFee.toFixed(2) }}</span>
            </div>
          </div>

          <div class="summary-divider"></div>

          <div class="summary-total">
            <span>应付总额:</span>
            <span class="total-price">¥{{ totalAmount.toFixed(2) }}</span>
          </div>

          <button class="pay-btn" @click="submitOrder" :disabled="!isFormValid">
            {{ isFormValid ? '立即支付' : '请填写收货信息' }}
          </button>

          <router-link to="/cart" class="back-to-cart">返回购物车</router-link>
        </div>
      </aside>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import { useOrderStore } from '../stores/orders'
import { useCartStore } from '../stores/cart'

const router = useRouter()
const orderStore = useOrderStore()
const cartStore = useCartStore()

const orderForm = ref({
  receiverName: '',
  phone: '',
  address: '',
  city: '',
  zipCode: '',
  delivery: 'standard',
  payment: 'card'
})

// 从购物车中获取数据
const cartItems = cartStore.items
const subtotal = cartStore.cartTotal
const couponDiscount = cartStore.discountAmount
const totalItems = computed(() => cartStore.cartCount)

const shippingFee = computed(() => {
  return orderForm.value.delivery === 'express' ? 10 : 0
})

const totalAmount = computed(() => {
  return subtotal - couponDiscount + shippingFee.value
})

const isFormValid = computed(() => {
  return orderForm.value.receiverName.trim() !== '' &&
         orderForm.value.phone.trim() !== '' &&
         orderForm.value.address.trim() !== '' &&
         orderForm.value.city.trim() !== ''
})

const submitOrder = () => {
  if (!isFormValid.value) return

  // 准备订单项目数据
  const orderItems = cartItems.map(item => ({
    id: item.id,
    name: item.name,
    price: item.price,
    quantity: item.quantity
  }))

  // 创建订单
  const order = orderStore.createOrder(
    orderItems,
    totalAmount.value,
    orderForm.value.address + '，' + orderForm.value.city
  )

  // 清空购物车
  cartStore.clearCart()

  // 显示成功信息并导航
  alert(`订单已提交！\n订单号：${order.id}`)
  router.push('/user')
}
</script>

<style scoped>
.checkout {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 20px 40px;
}

.page-title {
  font-size: 32px;
  font-weight: 600;
  margin-bottom: 30px;
  color: #333;
}

.checkout-container {
  display: grid;
  grid-template-columns: 1fr 320px;
  gap: 30px;
}

.checkout-form {
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

.form-section {
  padding: 30px;
  border-bottom: 1px solid #e0e0e0;
}

.form-section:last-child {
  border-bottom: none;
}

.section-title {
  font-size: 18px;
  font-weight: 600;
  margin: 0 0 20px;
  color: #333;
}

.form-group {
  margin-bottom: 20px;
  display: flex;
  flex-direction: column;
}

.form-group label {
  font-weight: 600;
  margin-bottom: 8px;
  color: #555;
  font-size: 14px;
}

.form-group input {
  padding: 10px 12px;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  font-size: 14px;
  transition: border-color 0.3s ease;
}

.form-group input:focus {
  outline: none;
  border-color: #4caf50;
  box-shadow: 0 0 0 2px rgba(76, 175, 80, 0.1);
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.radio-group {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.radio-option {
  display: flex;
  align-items: center;
  gap: 10px;
}

.radio-option input[type="radio"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.radio-option label {
  cursor: pointer;
  font-weight: normal;
  margin: 0;
  color: #555;
}

.order-summary {
  height: fit-content;
  position: sticky;
  top: 100px;
}

.summary-card {
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  padding: 20px;
}

.summary-card h3 {
  margin: 0 0 20px;
  font-size: 18px;
  color: #333;
}

.summary-items {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 15px;
}

.summary-item {
  display: flex;
  justify-content: space-between;
  font-size: 14px;
  color: #666;
}

.summary-item .discount {
  color: #f44336;
  font-weight: 600;
}

.summary-divider {
  height: 1px;
  background-color: #e0e0e0;
  margin: 15px 0;
}

.summary-total {
  display: flex;
  justify-content: space-between;
  margin-bottom: 20px;
  font-size: 16px;
  font-weight: 600;
}

.total-price {
  color: #ff6b6b;
  font-size: 20px;
}

.pay-btn {
  width: 100%;
  padding: 12px;
  background-color: #4caf50;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  margin-bottom: 10px;
  transition: background-color 0.3s ease;
}

.pay-btn:hover:not(:disabled) {
  background-color: #45a049;
}

.pay-btn:disabled {
  background-color: #cccccc;
  cursor: not-allowed;
}

.back-to-cart {
  display: block;
  text-align: center;
  color: #4caf50;
  text-decoration: none;
  font-size: 14px;
  padding: 8px 0;
  border-top: 1px solid #e0e0e0;
}

.back-to-cart:hover {
  color: #45a049;
}

@media (max-width: 768px) {
  .checkout-container {
    grid-template-columns: 1fr;
  }

  .form-row {
    grid-template-columns: 1fr;
  }

  .order-summary {
    position: relative;
    top: 0;
  }
}
</style>
