<script setup>
import {Ellipsis} from "lucide-vue-next"
</script>
<template>
    <div class="border border-grey2 xl:w-2/6 lg:w-full md:w-full p-2.5 h-44 rounded-lg flex flex-col gap-4">
    <div class="flex justify-between h-14 items-center justify-center">
        <h1 class="font-semibold text-lg">
            Christmas 2024
        </h1>
        <Ellipsis class="size-4"/>
    </div>
    <div class="flex flex-col gap-3">
        <div class=" flex gap-2">
            <Button1>Sneakers</Button1>
            <Button1>boots</Button1>
        </div>
        <div>
            <p class="text-grey3 h-fit text-xs py-1">Created on 12.27.2024</p>
            <p class="text-base">254 products</p>
        </div>
    </div>
    </div>
</template>