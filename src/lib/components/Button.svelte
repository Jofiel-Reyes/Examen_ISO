<script>
	export let text = "Click aquí";
	export let onClick = () => {};
</script>

<button on:click={onClick} class="btn">
	{text}
</button>

<style>
	.btn {
		background-color: #4a90e2;
		color: white;
		border: none;
		padding: 0.75rem 1.5rem;
		border-radius: 4px;
		font-size: 1rem;
		font-weight: 600;
		cursor: pointer;
		transition: background-color 0.3s;
	}

	.btn:hover {
		background-color: #357abd;
	}
</style>