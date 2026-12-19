<script setup lang="ts">
import {
    TabsContent,
    TabsIndicator,
    TabsList,
    TabsRoot,
    TabsTrigger,
} from "reka-ui";

import HelloWorld from "@/components/HelloWorld.vue";
</script>

<template>
    <TabsRoot
        class="layout-container"
        default-value="tab1"
        orientation="vertical"
    >
        <TabsList class="tabs-list">
            <TabsIndicator class="tabs-indicator">
                <div class="tabs-indicator-content" />
            </TabsIndicator>

            <TabsTrigger class="tabs-trigger" value="tab1">Tab 1</TabsTrigger>
            <TabsTrigger class="tabs-trigger" value="tab2">asdasd</TabsTrigger>
        </TabsList>

        <section id="center">
            <TabsContent value="tab1">
                <HelloWorld />
            </TabsContent>
            <TabsContent value="tab2">asdasd</TabsContent>
        </section>
    </TabsRoot>
</template>

<style>
.layout-container {
    flex-grow: 1;
    display: flex;
    gap: 2px;
}

.tabs-list {
    position: relative;
    width: 130px;
    display: flex;
    flex-shrink: 0;
    flex-direction: column;
    gap: 4px;
    padding: 4px 6px;
    border-inline-end: 1px solid var(--border);
}

.tabs-trigger {
    padding: 0.5rem 1rem;
    border: 0;
    border-radius: var(--corners);
    background-color: var(--border);
    text-align: left;
    user-select: none;

    &[data-state="inactive"]:hover {
        background-color: var(--accent-bg);
        color: var(--accent-border);
        cursor: pointer;
    }

    &[data-state="active"] {
        background-color: var(--accent-bg);
        color: var(--accent);
    }
}

.tabs-indicator {
    position: absolute;
    left: 6px;
    top: 0;
    height: var(--reka-tabs-indicator-size);
    width: 2px;
    transform: translateY(var(--reka-tabs-indicator-position));
    transition-property: transform;
    transition-duration: 300ms;
    z-index: -1;

    & .tabs-indicator-content {
        background-color: var(--accent);
        width: 100%;
        height: 100%;
        border-radius: 99px;
    }
}
</style>
