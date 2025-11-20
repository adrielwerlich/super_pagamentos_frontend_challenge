<script setup>
import { ref } from "vue";

// Import icons
import simuleIcon from "../../../icons/simule.svg";
import cobrancasIcon from "../../../icons/cobrancas.svg";
import carteiraIcon from "../../../icons/carteira.svg";
import menuIcon from "../../../icons/menu.svg";
import plusIcon from "../../../icons/plus.svg";
const activeTab = ref("home");

const tabs = [
  { id: "simule", label: "Simule", icon: simuleIcon },
  { id: "cobrancas", label: "Cobranças", icon: cobrancasIcon },
  { id: "add", label: "+", icon: plusIcon, isCenter: true },
  { id: "carteira", label: "Carteira", icon: carteiraIcon },
  { id: "menu", label: "Menu", icon: menuIcon },
];

const handleTabClick = (tabId) => {
  activeTab.value = tabId;
};
</script>

<template>
  <div class="bottom-nav">
    <div class="nav-container">
      <button
        v-for="tab in tabs"
        :key="tab.id"
        :class="[
          'nav-item',
          { active: activeTab === tab.id, 'center-button': tab.isCenter },
        ]"
        @click="handleTabClick(tab.id)"
      >
        <div v-if="tab.isCenter" class="center-icon-wrapper">
          <img :src="tab.icon" alt="Add" class="center-icon" />
          <span class="nav-label plus-sign">{{ tab.label }}</span>
        </div>
        <template v-else>
          <img :src="tab.icon" :alt="tab.label" class="nav-icon" />
          <span class="nav-label">{{ tab.label }}</span>
        </template>
      </button>
    </div>
  </div>
</template>

<style scoped>
.bottom-nav {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: white;
  border-top: 1px solid #e5e5e5;
  padding: 0px 0 6px 0;
  z-index: 1000;
}

.nav-container {
  display: flex;
  justify-content: space-around;
  align-items: center;
  max-width: 600px;
  margin: 0 auto;
  padding: 0 20px;
  position: relative;
}

.nav-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  background: transparent;
  border: none;
  cursor: pointer;
  padding: 8px 12px;
  flex: 1;
  transition: all 0.2s;
}

.nav-item.center-button {
  position: relative;
  bottom: 26px;
}

.center-icon-wrapper {
  width: 64px;
  height: 64px;
  background: #0641fc;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0px 4px 12px rgba(6, 65, 252, 0.3);
}

.center-icon {
  width: 24px;
  height: 24px;
  filter: brightness(0) invert(1);
}

.nav-icon {
  width: 24px;
  height: 24px;
  transition: all 0.2s;
}

.nav-label {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 500;
  font-size: 12px;
  line-height: 100%;
  letter-spacing: 0%;
  color: #86898b;
  transition: color 0.2s;
}

.plus-sign {
  position: absolute;
  color: #0641FC;
  font-size: 20px;
  top: 27px;
}

.nav-item.active .nav-icon {
  filter: brightness(0) saturate(100%) invert(18%) sepia(98%) saturate(7470%)
    hue-rotate(233deg) brightness(98%) contrast(105%);
}

.nav-item.active .nav-label {
  color: #0641fc;
  font-weight: 600;
}

.nav-item:not(.center-button):hover .nav-icon {
  transform: scale(1.1);
}

.nav-item:not(.center-button):hover .nav-label {
  color: #0641fc;
}

.center-icon-wrapper:hover {
  transform: scale(1.05);
  box-shadow: 0px 6px 16px rgba(6, 65, 252, 0.4);
}
</style>
