<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<nav class="bg-amber-200 p-4 font-bold flex gap-4">
	<a href="/">home</a>
	<a href="/about">about</a>
	<a href="/blog">blog</a>
	<a href="/todo">todo</a>
</nav>

{@render children?.()}
