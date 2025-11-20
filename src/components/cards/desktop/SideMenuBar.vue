<script setup>
import { ref } from "vue";

import dashboardIcon from "../../../icons/sideMenu/dashboard.svg";
import clientesIcon from "../../../icons/sideMenu/clientes.svg";
import cobrancasIcon from "../../../icons/sideMenu/cobrancas.svg";
import carteiraIcon from "../../../icons/sideMenu/carteira.svg";
import vendedoresIcon from "../../../icons/sideMenu/vendedores.svg";
import antecipacoesIcon from "../../../icons/sideMenu/antecipacoes.svg";
import gestaoIcon from "../../../icons/sideMenu/gestao.svg";
import integracoesIcon from "../../../icons/sideMenu/integracoes.svg";
import configuracoesIcon from "../../../icons/sideMenu/configuracoes.svg";
import perfilIcon from "../../../icons/sideMenu/perfil.svg";
import logoutIcon from "../../../icons/sideMenu/logout.svg";
import cartaoImage from "../../../icons/sideMenu/cards.svg";
import chevronDown from "../../../icons/sideMenu/chevronDown.svg";

const activeMenu = ref("dashboard");

const menuItems = [
  { id: "dashboard", label: "Dashboard", icon: dashboardIcon, section: "menu" },
  { id: "clientes", label: "Clientes", icon: clientesIcon, section: "menu" },
  { id: "cobrancas", label: "Cobranças", icon: cobrancasIcon, section: "menu" },
  { id: "carteira", label: "Carteira", icon: carteiraIcon, section: "menu" },
  {
    id: "vendedores",
    label: "Vendedores",
    icon: vendedoresIcon,
    section: "menu",
  },
  {
    id: "antecipacoes",
    label: "Antecipações",
    icon: antecipacoesIcon,
    section: "menu",
    hasSubmenu: true,
  },
  { id: "gestao", label: "Gestão", icon: gestaoIcon, section: "menu", hasSubmenu: true },
  {
    id: "integracoes",
    label: "Integrações",
    icon: integracoesIcon,
    section: "menu",
  },
];

const geralItems = [
  {
    id: "configuracoes",
    label: "Configurações",
    icon: configuracoesIcon,
    section: "geral",
  },
  { id: "perfil", label: "Perfil", icon: perfilIcon, section: "geral" },
];

const handleMenuClick = (menuId) => {
  activeMenu.value = menuId;
};

const handleLogout = () => {
  console.log("Logout clicked");
};
</script>

<template>
  <div class="side-menu">
    <div class="menu-content">
      <!-- Main Menu Section -->
      <div class="menu-section">
        <h3 class="section-title">MENU</h3>
        <nav class="menu-list">
          <button
            v-for="item in menuItems"
            :key="item.id"
            :class="['menu-item', { active: activeMenu === item.id }]"
            @click="handleMenuClick(item.id)"
          >
            <img :src="item.icon" :alt="item.label" class="menu-icon" />
            <span class="menu-label">{{ item.label }}</span>
           <img v-if="item.hasSubmenu" :src="chevronDown" alt="Expand submenu" class="submenu-icon" />
          </button>
        </nav>
      </div>

      <!-- Geral Section -->
      <div class="menu-section">
        <h3 class="section-title">GERAL</h3>
        <nav class="menu-list">
          <button
            v-for="item in geralItems"
            :key="item.id"
            :class="['menu-item', { active: activeMenu === item.id }]"
            @click="handleMenuClick(item.id)"
          >
            <img :src="item.icon" :alt="item.label" class="menu-icon" />
            <span class="menu-label">{{ item.label }}</span>
          </button>
        </nav>
      </div>

      <!-- Card Promotion -->
      <div class="card-promotion">
        <div class="cards-image-container">
          <img :src="cartaoImage" alt="Cartão" class="card-image" />
        </div>
        <div class="text-container">
          <p class="card-text">
            Solicite agora o seu <strong>cartão</strong> e crie quantos cartões virtuais
            quiser.
          </p>
        </div>

        <button class="card-button">Super Cartão Pré-Pago</button>
      </div>
    </div>

    <div class="divider"></div>

    <!-- Logout Button -->
    <button class="logout-button" @click="handleLogout">
      <span class="logout-label">Deslogar da conta</span>
      <img :src="logoutIcon" alt="Deslogar" class="logout-icon" />
    </button>
  </div>
</template>

<style scoped>

.side-menu {
  width: 315px;
  height: 90.5vh;
  background: white;
  border-right: 1px solid #e5e5e5;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  overflow-y: auto;
}

.menu-content {
  flex: 1;
  padding: 24px 16px;
  display: flex;
  flex-direction: column;
  gap: 32px;
  padding-bottom: 12px;
}

.menu-section {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.section-title {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 700;
  font-size: 10px;
  letter-spacing: 0.5px;
  color: #86898b;
  padding: 0 16px;
  margin: 0 0 8px 0;
}

.menu-list {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.menu-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 16px;
  border: none;
  background: transparent;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s;
  text-align: left;
  position: relative;
}

.menu-item:hover {
  background: #f5f5f5;
}

.menu-item.active {
  /* background: #f0f4ff; */
}

.menu-item.active .menu-label {
  /* color: #0641fc; */
  font-weight: 600;
}

.menu-icon {
  width: 40px;
  height: 40px;
  flex-shrink: 0;
}

.menu-label {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 500;
  font-size: 14px;
  color: #11151b;
  flex: 1;
}

.submenu-icon {
  width: 24px;
  height: 24px;
  color: #86898b;
  flex-shrink: 0;
}

.card-promotion {
  background: linear-gradient(135deg, #0a1929 0%, #1a2942 100%);
  border-radius: 12px;
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  position: relative;
  overflow: hidden;
  margin-top: 16px;
  max-width: 244px;
  height: 322px;
}

.cards-image-container {
  height: 210px;
}

.card-image {
  position: relative;
  z-index: 0;
  right: 20px;
  width: 24.7vw;
  bottom: 21px;
  display: flex;
}

.text-container {
  display: flex;
  justify-content: center;
}

.card-text {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 14px;
  line-height: 140%;
  color: white;
  margin: 0;
  z-index: 1;
  width: 15vw;
  text-align: center;
}

.card-text strong {
  font-weight: 700;
}

.card-button {
  background: #0641fc;
  color: white;
  border: none;
  border-radius: 24px;
  padding: 12px 16px;
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 14px;
  cursor: pointer;
  transition: background 0.2s;
}

.card-button:hover {
  background: #0538d4;
}

.divider {
  height: 1px;
  background: #e5e5e5;
  margin: 6px 0;
  display: list-item;
}

.logout-button {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 16px 24px;
  border: 1px solid #e5e5e5;
  border-radius: 32px;
  background: white;
  cursor: pointer;
  transition: background 0.2s;
  margin-bottom: 24px;
  margin: 12px 16px;
  max-height: 46px;
}

.logout-button:hover {
  background: #f5f5f5;
}

.logout-icon {
  width: 20px;
  height: 20px;
}

.logout-label {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 500;
  font-size: 14px;
  color: #11151b;
}
</style>
