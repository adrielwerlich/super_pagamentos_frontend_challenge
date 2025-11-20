<script setup>
import { ref, computed } from "vue";

// Import icons
import superLogo from "../../../icons/superLogo.svg";
import homeIcon from "../../../icons/home.svg";
import menuIcon from "../../../icons/simule.svg";
import settingsIcon from "../../../icons/settings.svg";
import bellIcon from "../../../icons/bell.svg";

const userName = ref("Empresarial");
const userSubtitle = ref("Astra Pagamentos");

const userInitials = computed(() => {
  return userSubtitle.value
    .split(" ")
    .map((word) => word.charAt(0).toUpperCase())
    .join("")
    .substring(0, 2);
});

const handleMenuClick = () => {
  console.log("Menu clicked");
};

const handleSettingsClick = () => {
  console.log("Settings clicked");
};

const handleNotificationClick = () => {
  console.log("Notifications clicked");
};

const handleUserClick = () => {
  console.log("User profile clicked");
};
</script>

<template>
  <div class="top-bar">
    <div class="top-bar-left">
      <div class="logo-container">
        <img :src="superLogo" alt="Super Logo" class="super-logo" />
      </div>
      <div class="title-section">
        <span class="title-text">Super central de gestão</span>
        <img :src="homeIcon" alt="Home" class="home-icon" />
      </div>
    </div>

    <div class="top-bar-right">
      <button class="icon-button" @click="handleMenuClick">
        <img :src="menuIcon" alt="Menu" class="icon less-size" />
      </button>
      <button class="icon-button" @click="handleSettingsClick">
        <img :src="settingsIcon" alt="Settings" class="icon" />
      </button>
      <button class="icon-button notification-button" @click="handleNotificationClick">
        <img :src="bellIcon" alt="Notifications" class="icon" />
        <!-- <span class="notification-badge"></span> -->
      </button>
      <button class="user-button" @click="handleUserClick">
        <div class="user-avatar">{{ userInitials }}</div>
        <div class="user-info">
          <span class="user-name">{{ userName }}</span>
          <span class="user-subtitle">{{ userSubtitle }}</span>
        </div>
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none" class="dropdown-icon">
          <path
            d="M4 6L8 10L12 6"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
      </button>
    </div>
  </div>
</template>


<style scoped>
.top-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: white;
  padding: 12px 24px;
  border-bottom: 1px solid #e5e5e5;
  height: 64px;
}

.top-bar-left {
  display: flex;
  align-items: center;
  gap: 32px;
}

.logo-container {
  width: 315px;
  display: flex;
}

.super-logo {
  height: 32px;
  padding-left: 8px;
}

.title-section {
  display: flex;
  align-items: center;
  gap: 8px;
}

.home-icon {
  width: 20px;
  height: 20px;
}

.title-text {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 16px;
  color: #11151b;
}

@media (max-width: 1000px) {
  .title-text, .home-icon {
    display: none;
  }
}

.top-bar-right {
  display: flex;
  align-items: center;
  gap: 12px;
}

.icon-button {
  width: 40px;
  height: 40px;
  border: none;
  background: transparent;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: background 0.2s;
  position: relative;
}

.icon-button:hover {
  background: #f5f5f5;
}

.icon {
  width: 32px;
  height: 32px;
}

.less-size {
  width: 25px;
  height: 25px;
}

.notification-button .notification-badge {
  position: absolute;
  top: 8px;
  right: 8px;
  width: 8px;
  height: 8px;
  background: #ff3b30;
  border-radius: 50%;
  border: 2px solid white;
}

.user-button {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 6px 12px 6px 6px;
  border: none;
  background: transparent;
  border-radius: 12px;
  cursor: pointer;
  transition: background 0.2s;
}

.user-button:hover {
  background: #f5f5f5;
}

.user-avatar {
  width: 40px;
  height: 40px;
  background: #0641fc;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 16px;
  color: white;
}

.user-info {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.user-name {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 14px;
  color: #11151b;
  line-height: 1.2;
}

.user-subtitle {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 400;
  font-size: 12px;
  color: #86898b;
  line-height: 1.2;
}

.dropdown-icon {
  color: #86898b;
}
</style>
