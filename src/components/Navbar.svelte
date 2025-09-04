<script lang="ts">
	import { onMount } from 'svelte';
	export let currentPath: string;

	const navLinks = [
		{ href: '/about', text: 'About' },
		{
			href: '/',
			text: 'Homepage',
			isLogo: true,
			logoSrc: { active: '/logo/MG-Logo.svg', inactive: '/logo/MG-Logo_Inactive.svg' }
		},
		{ href: '/projects', text: 'Projects' }
	];

	let visible = true;
	let lastScrollY = 0;
	let scrollTimeout: number;

	onMount(() => {
		const handleScroll = () => {
			const currentScrollY = window.scrollY;

			// A small threshold to prevent hiding on minor scrolls
			if (currentScrollY > lastScrollY && currentScrollY > 100) { 
				// Scrolling down
				visible = false;
			} else {
				// Scrolling up or at the top
				visible = true;
			}
			
			lastScrollY = currentScrollY <= 0 ? 0 : currentScrollY; // For Mobile or negative scrolling
		};

		const handleMouseMove = (event: MouseEvent) => {
			// Show navbar when mouse is near the top
			if (event.clientY < 50) {
				visible = true;
			}
		};

		window.addEventListener('scroll', handleScroll, { passive: true });
		window.addEventListener('mousemove', handleMouseMove, { passive: true });

		return () => {
			window.removeEventListener('scroll', handleScroll);
			window.removeEventListener('mousemove', handleMouseMove);

		};
	});
</script>

<nav
	class="fixed top-0 left-0 right-0 z-50 p-[10px] transition-transform duration-300 ease-in-out"
	class:translate-y-0={visible}
	class:-translate-y-full={!visible}
>
	<div
		class="container mx-auto max-w-md rounded-[8px] border border-gray-800 bg-black/30 p-4 backdrop-blur-md"
	>
		<div class="flex items-center justify-center gap-8 md:gap-10">
			{#each navLinks as link}
				{@const isActive = currentPath === link.href || (link.href !== '/' && currentPath.startsWith(link.href))}
				<a
					href={link.href}
					class="font-jetbrains-mono text-lg transition-colors duration-200"
					class:text-white={isActive}
					class:text-gray-400={!isActive}
					class:hover:text-white={!isActive}
				>
					{#if link.isLogo}
						<img
							src={isActive ? link.logoSrc.active : link.logoSrc.inactive}
							alt={link.text}
							class="h-8 w-auto"
						/>
					{:else}
						{link.text}
					{/if}
				</a>
			{/each}
		</div>
	</div>
</nav>

<style>
	.font-jetbrains-mono {
		font-family: 'JetBrains Mono', monospace;
	}
</style>
