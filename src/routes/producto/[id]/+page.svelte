<script>
	import { page } from '$app/stores';
	import { shoes } from '$lib/shoes.js';
	import Navbar from '$lib/components/Navbar.svelte';
	import Button from '$lib/components/Button.svelte';
	
	// Obtenemos el id de la URL
	$: id = $page.params.id;
	
	// Buscamos el zapato que coincida con ese id
	$: shoe = shoes.find(s => s.id === parseInt(id));
</script>

<Navbar />

<main>
	{#if shoe}
		<div class="product-detail">
			<div class="image-container">
				<img src={shoe.image} alt={shoe.model} />
			</div>
			
			<div class="info-container">
				<h1>{shoe.brand}</h1>
				<h2>{shoe.model}</h2>
				<p class="price">${shoe.price}</p>
				
				<div class="detail-section">
					<h3>Material</h3>
					<p>{shoe.material}</p>
				</div>
				
				<div class="detail-section">
					<h3>Tallas disponibles</h3>
					<div class="sizes">
						{#each shoe.sizes as size}
							<span class="size-badge">{size}</span>
						{/each}
					</div>
				</div>
				
				<div class="detail-section">
					<h3>Colaboración</h3>
					<p>{shoe.collaboration}</p>
				</div>
				
				<Button text="Agregar al carrito" onClick={() => alert('Función de carrito pendiente')} />
			</div>
		</div>
	{:else}
		<p class="error">Producto no encontrado</p>
	{/if}
</main>

<style>
	main {
		max-width: 1200px;
		margin: 0 auto;
		padding: 2rem;
	}

	.product-detail {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 3rem;
		align-items: start;
	}

	.image-container img {
		width: 100%;
		border-radius: 8px;
		box-shadow: 0 4px 12px rgba(0,0,0,0.1);
	}

	.info-container h1 {
		font-size: 2rem;
		color: #333;
		margin-bottom: 0.5rem;
	}

	.info-container h2 {
		font-size: 1.5rem;
		color: #666;
		margin-bottom: 1rem;
	}

	.price {
		font-size: 2rem;
		color: #4a90e2;
		font-weight: bold;
		margin-bottom: 2rem;
	}

	.detail-section {
		margin-bottom: 1.5rem;
	}

	.detail-section h3 {
		font-size: 1.1rem;
		color: #333;
		margin-bottom: 0.5rem;
	}

	.detail-section p {
		color: #666;
		line-height: 1.6;
	}

	.sizes {
		display: flex;
		gap: 0.5rem;
		flex-wrap: wrap;
	}

	.size-badge {
		background-color: #f0f0f0;
		padding: 0.5rem 1rem;
		border-radius: 4px;
		font-weight: 500;
	}

	.error {
		text-align: center;
		color: #e74c3c;
		font-size: 1.2rem;
		margin-top: 3rem;
	}

	@media (max-width: 768px) {
		.product-detail {
			grid-template-columns: 1fr;
		}
	}
</style>