<script>
	export let count=0;
</script>

<button 
	class="font-bold text-white bg-black border border-gray-800 p-2"
	on:click={() => {
		count++;
		console.log(`count ${count}`);
	}}
>
	Click me
</button>