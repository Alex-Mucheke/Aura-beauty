<script lang="ts">
  import { cn } from "$lib/utils";
  import type { Snippet } from "svelte";

  interface Props {
    children: Snippet;
    class?: string; // 👈 Aquí dice que es opcional...
  }

  // 👇 HERE IS THE CORRECTION:
  // 1. We add ‘: Props’ to connect the interface.
  // 2. We add ‘= “”’ to give it a default value if nothing is passed.
  let { children, class: className = "" }: Props = $props();
</script>

<div class={cn("mx-auto max-w-7xl px-4 sm:px-6 lg:px-8", className)}>
  {@render children()}
</div>
