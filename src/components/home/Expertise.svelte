<script lang="ts">
  import { personal } from '../../data/personal';
  import TechIconCard from '../ui/TechIconCard.svelte';
</script>

<section class="py-16">
  <div
    class="mx-auto max-w-5xl rounded-2xl border border-gray-800 bg-gray-900/50 p-8 shadow-lg md:p-12"
  >
    <div class="text-center">
      <h2 class="text-3xl font-bold text-accent-green">
        Skills & Technologies
      </h2>
      <p class="mt-4 max-w-2xl mx-auto text-gray-400">
        A look at the languages, frameworks, and tools I use to build modern web
        applications.
      </p>
    </div>

    <div class="mt-12 space-y-10">
      {#each Object.entries(personal.skills) as [category, skillsList]}
        <div class="fade-in">
          <h3
            class="text-lg font-semibold text-accent-blue mb-4 text-center md:text-left"
          >
            {category}
          </h3>
          <div
            class="flex flex-wrap gap-3 justify-center md:justify-start"
          > 
            {#each skillsList as skill}
              <TechIconCard tech={skill} />
            {/each}
          </div>
        </div>
      {/each}
    </div>
  </div>
</section>