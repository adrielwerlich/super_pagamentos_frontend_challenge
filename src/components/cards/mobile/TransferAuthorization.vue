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
    <div class="card-header">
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
      <img :src="chevronRight" alt="Go to wallet" class="chevron-right-icon" />
    </button>
  </div>
</template>

<style scoped>
.transfer-card {
  background: white;
  border-radius: 16px;
  box-shadow: 0px 2px 8px rgba(0, 0, 0, 0.08);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.card-header {
  display: flex;
  gap: 16px;
  align-items: flex-start;
  padding: 24px;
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
}

.transfer-icon {
  width: 48px;
  height: 48px;
}

/* .exclamation-mark-icon {
  position: relative;
  width: 16px;
  height: 16px;
  top: 15px;
  right: 14px;
} */

.exclamation-wrapper {
  position: relative;
  top: 15px;
  right: 14px;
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
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.card-title, .card-description {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 14px;
  line-height: 100%;
  letter-spacing: 0%;
  color: #2a2e33;
  margin: 0;
}

.card-description {
  color: #86898B;
;
}

.auth-button {
  width: 100%;
  height: 56px;
  background: #0641fc;
  border: none;
  border-radius: 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  cursor: pointer;
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 14px;
  line-height: 100%;
  letter-spacing: 0%;
  color: #f9f9f9;
  transition: background 0.2s;
  padding: 0 24px;
}

.auth-button:hover {
  background: #0538d4;
}

.auth-button:active {
  background: #042fb0;
}
</style>
