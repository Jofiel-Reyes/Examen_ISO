<script>
	import { shoes } from '$lib/shoes.js';
	import Navbar from '$lib/components/Navbar.svelte';
	import ProductCard from '$lib/components/Productcard.svelte';
</script>

<Navbar />

<main>
	<h1>Bienvenido a SneakerHub</h1>
	<p class="subtitle">Descubre nuestra colección exclusiva de calzado</p>
	
	<div class="products-grid">
		{#each shoes as shoe}
			<ProductCard {shoe} />
		{/each}
	</div>
</main>

<style>
	main {
		max-width: 1200px;
		margin: 0 auto;
		padding: 2rem;
	}

	h1 {
		text-align: center;
		font-size: 2.5rem;
		color: #333;
		margin-bottom: 0.5rem;
	}

	.subtitle {
		text-align: center;
		color: #666;
		font-size: 1.1rem;
		margin-bottom: 3rem;
	}

	.products-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
		gap: 2rem;
	}
</style>