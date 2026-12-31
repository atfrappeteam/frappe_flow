<script setup>
defineProps({ size: { type: Number, default: 18 } });
</script>

<template>
	<span
		class="inline-flex shrink-0 items-center justify-center overflow-hidden rounded-md"
		:style="{ width: `${size}px`, height: `${size}px` }"
	>
		<img
			src="/assets/flow/flow-logo.jpg"
			alt="Flow"
			class="h-full w-full object-cover"
		/>
	</span>
</template>
