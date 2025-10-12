<script setup>
import {PlusSquare} from "lucide-vue-next"
</script>
<template>
    <div class="flex justify-between h-fit bg-white flex-1 p-5 border-b border-secondary">
    <div class="text-2xl font-semibold text-2xl leading-8 ">
        My Catalogs
    </div>
    <button class="hover:bg-blue flex leading-6 rounded-md w-fit h-fit py-2 px-4 bg-primary text-white align-items gap-2 text-base font-inter font-medium items-center">
        <PlusSquare/>
        <p class="pb-px">Create catalog</p>
        </button>
    </div>
</template>