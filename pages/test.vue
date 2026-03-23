<script lang="ts" setup>
// comment useHead to see the difference in FF
useHead({
  htmlAttrs: {
    lang: 'en',
  },
})
</script>

<template>
  <FormKit type="form" :actions="false">
    <FormKit
      type="number"
      help="I will always be an integer"
      label="Age (integer)"
      number="integer"
      name="age_integer"
    />
  </FormKit>
</template>
