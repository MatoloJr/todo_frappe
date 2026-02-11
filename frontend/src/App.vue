<script setup>
import { ref } from "vue";
import { Badge, Button, Dialog } from 'frappe-ui'
import confetti from 'canvas-confetti';

const open = ref(false)

function showConfetti(){
  confetti({
  particleCount: 100,
  spread: 70,
  origin: {y:0.6}
})
}
</script>

<template>
	
    <Button @click="showConfetti()">
      <template #prefix>
        <LucideDownload class="size-4" />
      </template>
      Confetti Celebration
    </Button>

    <Button @click="open = true">
      <template #suffix>
        <LucideArrowRight class="size-4" />
      </template>
      Show Dialog
    </Button>

    <Dialog
      v-model="open"
      :disable-outside-click-to-close="true"
      :options="{
        title: 'Frappe UI Intro',
        message: 'Get Started with Frappe UI, This is a modal dialog example.',
        actions: [{ label: 'Close', variant: 'solid' }],
		size: 'xl'
      }"
    />

</template>
