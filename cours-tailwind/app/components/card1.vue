<script setup>
import {PlusSquare} from "lucide-vue-next"
</script>
<template>
        <div class="border border-grey2 xl:w-2/6 lg:w-full md:w-full h-44 rounded-lg p-2 flex flex-col justify-between">
    <div class="px-2 gap-2">
        <h1 class="py-1 px-2 text-xs">Create catalog</h1>
        <p class="text-grey3 px-2 py-1 h-fit text-xs">Create new catalog to add products and generate content.</p>
    </div>
     <button class="hover:bg-blue text-sm align-items py-2 px-4 bg-primary text-white w-full rounded-md flex justify-center gap-2">
        <PlusSquare class="size-4 mt-0.5"/>
        Create catalog
    </button>
    </div>
</template>