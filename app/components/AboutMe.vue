<script setup lang="ts">
import dayjs from 'dayjs'
import { computed } from 'vue'
import SectionTitle from './SectionTitle.vue'

const DEV_START_DATE = dayjs('2007-09-01')
const current = dayjs()

const howLong = computed(() => current.diff(DEV_START_DATE, 'year'))
</script>

<template>
  <div>
    <SectionTitle>About Me</SectionTitle>
    <div class="tw-space-y-5">
      <p>Hey, I'm Alex. I've been building websites and software for over <b>{{ howLong }} years </b>, and I'm still just as interested in how things are put together as I was when I started.</p>

      <p>I like to understand the bigger picture, not just the bit I'm responsible for building. What are we trying to achieve? How will people actually use it? Is there a better way to approach it? I work closely with design to get the details right, but I'm also happy to challenge things or explore alternatives when I think there's a better solution. I care about the finished product, from how closely it matches the design to how it performs, how accessible it is and how easy it will be for someone else to work on in the future.</p>

      <p>I've worked in startups, scale-ups, agencies and larger corporate environments, building everything from individual features to component libraries and design systems. Some of the organisations I've done this for include the Australian Defence Force, mod.io and Lyka. I particularly enjoy the challenge of building shared component libraries that give teams a consistent foundation to work from. I also spend a fair bit of time writing documentation, sharing knowledge and helping other developers get up to speed.</p>

      <p>Technically, I'm comfortable working across React, Next.js, Vue, Nuxt, TypeScript and Tailwind, although Vue, TypeScript and Tailwind would be my preferred combination. Whatever the stack, I have a pretty keen eye for detail and find it hard to leave something at 'good enough' when I know it could be better.</p>
    </div>
  </div>
</template>
