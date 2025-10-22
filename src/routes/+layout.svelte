<script lang="ts">

	let { children } = $props();
</script>

<!-- svelte-ignore css_unused_selector -->
<style>
	@import "../app.css";
</style>

<nav class="bg-amber-200 p-4 font-bold flex gap-4">
	<a href="/">home</a>
	<a href="/about">about</a>
	<a href="/blog">blog</a>
	<a href="/todo">todo</a>
</nav>

{@render children?.()}
