<script setup lang="ts">
import AboutMe from './components/AboutMe.vue'
import MyExperience from './components/experience/MyExperience.vue'
import MySocial from './components/MySocial.vue'
import MyProjects from './components/projects/MyProjects.vue'
import OtherProjects from './components/projects/OtherProjects.vue'
import MyServices from './components/services/MyServices.vue'
import MyStack from './components/stack/MyStack.vue'
import MyTestimonials from './components/testimonials/MyTestimonials.vue'
import TheFooter from './components/TheFooter.vue'
import TheHeader from './components/TheHeader.vue'

const SITE = 'https://devcalledalex.com'

// Entity graph: a Person node (linked to employers + profiles) plus a WebSite
// node that the Person publishes. The @id links let Google resolve these into
// a single "Alex Smith" entity.
const jsonLd = {
  '@context': 'https://schema.org',
  '@graph': [
    {
      '@type': 'Person',
      '@id': `${SITE}/#person`,
      'name': 'Alex Smith',
      'jobTitle': 'Frontend Engineer',
      'description': 'Frontend engineer specialising in design systems, component libraries, and accessible, high-quality UI for the web',
      'url': SITE,
      'image': `${SITE}/images/splash.png`,
      'sameAs': [
        'https://github.com/eyebonk',
        'https://www.linkedin.com/in/alex-smith-frontend-developer',
        'https://marketplace.visualstudio.com/publishers/eyebonk',
      ],
      'worksFor': [
        { '@type': 'Organization', 'name': 'Butternut Box', 'url': 'https://butternutbox.com/' },
      ],
      'founder': [
        { '@id': `${SITE}/#pixel61` },
        { '@id': `${SITE}/#bandmeup` },
      ],
      'knowsAbout': [
        'Design Systems',
        'Component Libraries',
        'Frontend Development',
        'React',
        'Next.js',
        'Vue.js',
        'Nuxt',
        'TypeScript',
        'JavaScript',
        'Accessible Design',
        'UI Engineering',
        'Web Development',
      ],
    },
    {
      '@type': 'Organization',
      '@id': `${SITE}/#pixel61`,
      'name': 'pixel61',
      'legalName': 'Band Me Up Ltd',
      'url': 'https://pixel61.com/',
      'description': 'Website design and development studio',
      'founder': { '@id': `${SITE}/#person` },
      'foundingLocation': {
        '@type': 'Country',
        'name': 'United Kingdom',
      },
    },
    {
      '@type': 'Organization',
      '@id': `${SITE}/#bandmeup`,
      'name': 'Band Me Up',
      'url': 'https://bandmeup.com/',
      'description': 'A SaaS product that lets bands build and manage a website to promote their music and gigs',
      'founder': { '@id': `${SITE}/#person` },
    },
    {
      '@type': 'WebSite',
      '@id': `${SITE}/#website`,
      'url': SITE,
      'name': 'devcalledalex',
      'inLanguage': 'en-GB',
      'publisher': { '@id': `${SITE}/#person` },
    },
  ],
}

useHead({
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify(jsonLd),
    },
  ],
})
</script>

<template>
  <div class="tw-flex tw-flex-col tw-h-full tw-w-full tw-bg-gradient-to-b tw-from-blue tw-to-dark-blue tw-relative">
    <a
      href="#main-content"
      class="tw-sr-only focus:tw-not-sr-only focus:tw-absolute focus:tw-top-4 focus:tw-left-4 focus:tw-z-50 focus:tw-bg-pink focus:tw-text-white focus:tw-px-4 focus:tw-py-2 focus:tw-rounded"
    >
      Skip to content
    </a>
    <div class="tw-flex tw-flex-col tw-h-full tw-w-full">
      <TheHeader />
      <MySocial
        stack
        class="tw-hidden sm:tw-block tw-w-10 tw-fixed tw-top-1/2 tw-right-0 tw-transform tw--translate-y-1/2 tw-z-20"
      />

      <div class="tw-flex tw-flex-col tw-flex-1">
        <main id="main-content" class="tw-flex tw-flex-col tw-flex-1 tw-relative tw-z-10">
          <div class="tw-container tw-py-20 tw-space-y-28">
            <AboutMe />
            <MyExperience />
            <MyProjects />
            <OtherProjects />
            <MyTestimonials />
            <MyServices />
            <MyStack />
          </div>
        </main>

        <TheFooter />
      </div>
    </div>

    <div aria-hidden="true" class="tw-bg-no-repeat tw-bg-[url('/silhouette.png')] tw-bg-cover tw-bg-center tw-h-full tw-w-full tw-absolute tw-bottom-0 tw-left-0 tw-z-0" />
  </div>
</template>
