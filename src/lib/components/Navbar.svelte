<nav>
	<div class="nav-container">
		<h1 class="logo">SneakerHub</h1>
		<ul class="nav-links">
			<li><a href="/">Inicio</a></li>
			<li><a href="/about">Acerca de</a></li>
		</ul>
	</div>
</nav>

<style>
	nav {
		background-color: #1a1a1a;
		padding: 1rem 2rem;
		box-shadow: 0 2px 4px rgba(0,0,0,0.1);
	}

	.nav-container {
		max-width: 1200px;
		margin: 0 auto;
		display: flex;
		justify-content: space-between;
		align-items: center;
	}

	.logo {
		color: white;
		font-size: 1.5rem;
		margin: 0;
	}

	.nav-links {
		display: flex;
		list-style: none;
		gap: 2rem;
		margin: 0;
		padding: 0;
	}

	.nav-links a {
		color: white;
		text-decoration: none;
		font-weight: 500;
		transition: color 0.3s;
	}

	.nav-links a:hover {
		color: #4a90e2;
	}
</style>