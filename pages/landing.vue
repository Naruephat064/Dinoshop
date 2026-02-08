<template>
  <LandingHero @login="goLogin" />
</template>

<script setup>
const goLogin = () => {
  navigateTo('/login')
}
</script>
