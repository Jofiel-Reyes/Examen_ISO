<script>
	// Aquí "recibimos" los datos que le pasamos al componente
	export let shoe;
</script>

<a href="/producto/{shoe.id}" class="card">
	<img src={shoe.image} alt={shoe.model} />
	<div class="card-content">
		<h3>{shoe.brand}</h3>
		<p>{shoe.model}</p>
	</div>
</a>

<style>
	.card {
		background: white;
		border-radius: 8px;
		overflow: hidden;
		box-shadow: 0 2px 8px rgba(0,0,0,0.1);
		transition: transform 0.3s, box-shadow 0.3s;
		text-decoration: none;
		color: inherit;
		display: block;
	}

	.card:hover {
		transform: translateY(-4px);
		box-shadow: 0 4px 16px rgba(0,0,0,0.2);
	}

	img {
		width: 100%;
		height: 250px;
		object-fit: cover;
	}

	.card-content {
		padding: 1rem;
	}

	h3 {
		margin: 0 0 0.5rem 0;
		font-size: 1.2rem;
		color: #333;
	}

	p {
		margin: 0;
		color: #666;
		font-size: 0.9rem;
	}
</style>