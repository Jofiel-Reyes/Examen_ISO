<script>
	import Navbar from '$lib/components/Navbar.svelte';
</script>

<Navbar />

<main>
	<h1>Acerca de SneakerHub</h1>
	
	<div class="content">
		<section>
			<h2>Nuestra Historia</h2>
			<p>
				SneakerHub nació en 2024 con la misión de ofrecer calzado exclusivo y de alta calidad 
				para los amantes de los zapatos únicos. Nos especializamos en colaboraciones limitadas 
				y diseños innovadores que combinan estilo, comodidad y sostenibilidad.
			</p>
		</section>

		<section>
			<h2>Nuestra Misión</h2>
			<p>
				Creemos que cada paso cuenta. Por eso, trabajamos con marcas que comparten nuestros 
				valores de innovación, calidad y respeto por el medio ambiente. Cada par de zapatos 
				en nuestra colección ha sido cuidadosamente seleccionado para ofrecerte lo mejor.
			</p>
		</section>

		<section>
			<h2>¿Por qué elegirnos?</h2>
			<ul>
				<li>Colecciones exclusivas y ediciones limitadas</li>
				<li>Colaboraciones con diseñadores reconocidos</li>
				<li>Materiales sostenibles y de alta calidad</li>
				<li>Atención personalizada y garantía de satisfacción</li>
			</ul>
		</section>
	</div>
</main>

<style>
	main {
		max-width: 800px;
		margin: 0 auto;
		padding: 2rem;
	}

	h1 {
		text-align: center;
		font-size: 2.5rem;
		color: #333;
		margin-bottom: 2rem;
	}

	.content {
		line-height: 1.8;
	}

	section {
		margin-bottom: 3rem;
	}

	h2 {
		font-size: 1.8rem;
		color: #4a90e2;
		margin-bottom: 1rem;
	}

	p {
		color: #666;
		margin-bottom: 1rem;
	}

	ul {
		color: #666;
		padding-left: 2rem;
	}

	ul li {
		margin-bottom: 0.5rem;
	}
</style>