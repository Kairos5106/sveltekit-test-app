<script>
	let { data } = $props();
</script>

<div>
	<h1>{data.post.title}</h1>
	<p>you went to the /blog/{data.post.slug} path</p>
</div>