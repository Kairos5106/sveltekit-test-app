<script>
	export let count=0;
</script>

<button 
	class="font-bold text-white bg-black border-1 border-gray-800"
	on:click={() => {
		count++;
		console.log(`count ${count}`);
	}}
>
	Click me
</button>