<template>
  <div class="checkout-layout">
    <section class="checkout-product">
      <img :src="product.image" :alt="product.name" />
      <div>
        <span class="product-category">PRODUTO SELECIONADO</span>
        <h2>{{ product.name }}</h2>
        <p>{{ product.description }}</p>
        <strong>R$ {{ money(product.price) }}</strong>
      </div>
    </section>

    <form class="checkout-form" novalidate @submit.prevent="submitOrder">
      <h2>Finalize seu pedido</h2>
      <p>Preencha os dados obrigatórios para registrar sua compra.</p>
      <AlertComponent
        :show="!!alert.message"
        :type="alert.type"
        :message="alert.message"
        @close="alert.message = ''"
      />
      <div class="mb-3">
        <label for="customer-name" class="form-label">
          Nome completo <span class="required">*</span>
        </label>
        <input
          id="customer-name"
          v-model.trim="customerName"
          class="form-control"
          placeholder="Digite seu nome"
          autocomplete="name"
          required
        />
      </div>
      <div class="mb-3">
        <label for="customer-email" class="form-label">
          E-mail <span class="required">*</span>
        </label>
        <input
          id="customer-email"
          v-model.trim="email"
          type="email"
          class="form-control"
          placeholder="voce@email.com"
          autocomplete="email"
          required
        />
      </div>
      <div class="mb-3">
        <label for="quantity" class="form-label">
          Quantidade <span class="required">*</span>
        </label>
        <input
          id="quantity"
          v-model.number="quantity"
          type="number"
          min="1"
          :max="product.stock"
          class="form-control"
          required
        />
        <small class="text-secondary">
          Disponível em estoque: {{ product.stock }} unidade(s)
        </small>
      </div>
      <div class="mb-4">
        <label for="notes" class="form-label">Observações</label>
        <textarea
          id="notes"
          v-model.trim="notes"
          class="form-control"
          rows="3"
          placeholder="Alguma informação adicional?"
        ></textarea>
      </div>
      <div class="checkout-total">
        <span>Total do pedido</span>
        <strong>
          R$ {{ money(Number(product.price) * Number(quantity || 0)) }}
        </strong>
      </div>
      <button
        class="btn btn-primary btn-lg w-100 mt-3"
        type="submit"
        :disabled="loading"
      >
        <span
          v-if="loading"
          class="spinner-border spinner-border-sm me-2"
          aria-hidden="true"
        ></span>
        {{ loading ? "Registrando..." : "Confirmar pedido" }}
      </button>
      <p class="required-note mt-3 mb-0">
        <span class="required">*</span> Campos obrigatórios
      </p>
    </form>
  </div>
</template>

<script>
import AlertComponent from "./AlertComponent.vue";
import { api } from "@/services/api";

export default {
  name: "PedidoComponent",
  components: { AlertComponent },
  props: { product: { type: Object, required: true } },
  emits: ["created"],
  data() {
    return {
      customerName: "",
      email: "",
      quantity: 1,
      notes: "",
      loading: false,
      alert: { type: "info", message: "" },
    };
  },
  methods: {
    money(value) {
      return Number(value).toLocaleString("pt-BR", {
        minimumFractionDigits: 2,
      });
    },
    async submitOrder() {
      if (!this.customerName || !this.email || !this.quantity) {
        this.alert = {
          type: "warning",
          message:
            "Preencha todos os campos obrigatórios: nome, e-mail e quantidade.",
        };
        return;
      }

      if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(this.email)) {
        this.alert = {
          type: "warning",
          message: "Informe um endereço de e-mail válido.",
        };
        return;
      }

      if (
        !Number.isInteger(this.quantity) ||
        this.quantity < 1 ||
        this.quantity > Number(this.product.stock)
      ) {
        this.alert = {
          type: "warning",
          message: "A quantidade informada não está disponível em estoque.",
        };
        return;
      }

      this.loading = true;
      try {
        await api.post("/orders", {
          customerName: this.customerName,
          email: this.email,
          productId: this.product.id,
          productName: this.product.name,
          productImage: this.product.image,
          unitPrice: Number(this.product.price),
          quantity: Number(this.quantity),
          total: Number(this.product.price) * Number(this.quantity),
          notes: this.notes,
          status: "Recebido",
          createdAt: new Date().toISOString(),
        });
        this.$emit("created");
      } catch (error) {
        this.alert = {
          type: "error",
          message:
            "Não foi possível registrar o pedido. Verifique se a API está disponível e tente novamente.",
        };
      } finally {
        this.loading = false;
      }
    },
  },
};
</script>
