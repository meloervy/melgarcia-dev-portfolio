<!-- src/components/about/Expertise.svelte -->
<script lang="ts">
  import { personal } from '../../data/personal';
  import TechIconCard from '../ui/TechIconCard.svelte';
</script>

<section class="py-20 sm:py-24">
  <div class="mx-auto max-w-7xl px-6 lg:px-8">
    <div class="text-center">
      <h2 class="text-3xl font-bold tracking-tight text-gray-900 dark:text-white sm:text-4xl">
        Skills & Technologies
      </h2>
      <p class="mt-4 text-lg leading-8 text-gray-600 dark:text-gray-400">
        A look at the languages, frameworks, and tools I use.
      </p>
    </div>

    <div class="mt-16">
      {#each Object.entries(personal.skills) as [category, skillsList]}
        <div class="mb-12">
          <h3 class="text-xl font-semibold leading-6 text-gray-900 dark:text-white mb-6 text-center md:text-left">
            {category}
          </h3>
          <div class="flex flex-wrap gap-4 justify-center md:justify-start">
            {#each skillsList as skill}
              <TechIconCard tech={skill} />
            {/each}
          </div>
        </div>
      {/each}
    </div>
  </div>
</section>
