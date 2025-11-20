<script setup>
defineProps({
  title: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
  buttonText: {
    type: String,
    default: "Autorizar transferência",
  },
});

import arrowUpIcon from "../../../icons/arrowUp.svg";
import exclamationMarkIcon from "../../../icons/exclamationMark.svg";
import chevronRight from "../../../icons/altArrowRight.svg";
</script>

<template>
  <div class="transfer-card">
    <div class="card-content">
      <div class="icon-wrapper">
        <img :src="arrowUpIcon" alt="Transfer icon" class="transfer-icon" />
        <div class="exclamation-wrapper">
          <img
            :src="exclamationMarkIcon"
            alt="Exclamation mark icon"
            class="exclamation-mark-icon"
          />
          <span class="exclamation-text">!</span>
        </div>
      </div>
      <div class="text-content">
        <p class="card-title">{{ title }}</p>
        <p class="card-description">{{ description }}</p>
      </div>
    </div>
    <button class="auth-button">
      <span>{{ buttonText }}</span>
      <img :src="chevronRight" alt="Arrow right" class="chevron-right-icon" />
    </button>
  </div>
</template>

<style scoped>
.transfer-card {
  background: white;
  border-radius: 56px;
  box-shadow: 0px 2px 8px rgba(0, 0, 0, 0.08);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 24px;
  gap: 24px;
  margin: 24px;
}

.card-content {
  display: flex;
  gap: 16px;
  align-items: center;
  flex: 1;
}

.icon-wrapper {
  width: 48px;
  height: 48px;
  background: transparent;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  position: relative;
}

.transfer-icon {
  width: 48px;
  height: 48px;
}

.exclamation-wrapper {
  position: absolute;
  top: 0;
  right: -8px;
  width: 16px;
  height: 16px;
}

.exclamation-mark-icon {
  width: 16px;
  height: 16px;
  display: block;
}

.exclamation-text {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 700;
  font-size: 10px;
  color: #000;
  line-height: 1;
}

.text-content {
  display: flex;
  flex-direction: column;
  gap: 8px;
  flex: 1;
}

.card-title {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 14px;
  line-height: 100%;
  letter-spacing: 0%;
  color: #2a2e33;
  margin: 0;
}

.card-description {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 14px;
  line-height: 100%;
  letter-spacing: 0%;
  color: #86898b;
  margin: 0;
}

.auth-button {
  height: 48px;
  padding: 12px 24px;
  background: #0641fc;
  border: none;
  border-radius: 100px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  cursor: pointer;
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 14px;
  line-height: 100%;
  letter-spacing: 0%;
  color: #ffffff;
  transition: background 0.2s;
  flex-shrink: 0;
  white-space: nowrap;
}

.auth-button:hover {
  background: #0538d4;
}

.auth-button:active {
  background: #042fb0;
}

.chevron-right-icon {
  width: 20px;
  height: 20px;
  flex-shrink: 0;
}


@media (max-width: 1000px) {
  .auth-button {
    padding: 12px 16px;
    font-size: 12px;
  }
  
  .auth-button span {
    /* display: none; */
    font-size: 8px;
  }
  
  .chevron-right-icon {
    width: 24px;
    height: 24px;
  }
}
</style>