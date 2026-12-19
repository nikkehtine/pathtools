<script setup lang="ts">
import { ref } from "vue";
import heroImg from "@/assets/hero.png";
import viteLogo from "@/assets/vite.svg";
import vueLogo from "@/assets/vue.svg";

const count = ref(0);
</script>

<template>
    <section id="center">
        <div class="hero">
            <img :src="heroImg" class="base" width="170" height="179" alt="" />
            <img :src="vueLogo" class="framework" alt="Vue logo" />
            <img :src="viteLogo" class="vite" alt="Vite logo" />
        </div>
        <div>
            <h1>Get started</h1>
            <p>
                Edit <code>src/App.vue</code> and save to test <code>HMR</code>
            </p>
        </div>
        <button type="button" class="counter" @click="count++">
            Count is {{ count }}
        </button>
    </section>
</template>

<style>
.hero {
    position: relative;

    .base,
    .framework,
    .vite {
        inset-inline: 0;
        margin: 0 auto;
    }

    .base {
        width: 170px;
        position: relative;
        z-index: 0;
    }

    .framework,
    .vite {
        position: absolute;
    }

    .framework {
        z-index: 1;
        top: 34px;
        height: 28px;
        transform: perspective(2000px) rotateZ(300deg) rotateX(44deg)
            rotateY(39deg) scale(1.4);
    }

    .vite {
        z-index: 0;
        top: 107px;
        height: 26px;
        width: auto;
        transform: perspective(2000px) rotateZ(300deg) rotateX(40deg)
            rotateY(39deg) scale(0.8);
    }
}

.counter {
    font-family: var(--mono);
    font-size: 16px;
    display: inline-flex;
    padding: 5px 10px;
    border-radius: 5px;
    color: var(--accent);
    background: var(--accent-bg);
    border: 2px solid transparent;
    transition: border-color 0.3s;
    margin-bottom: 24px;

    &:hover {
        border-color: var(--accent-border);
    }
    &:focus-visible {
        outline: 2px solid var(--accent);
        outline-offset: 2px;
    }
}
</style>
