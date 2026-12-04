<template>
  <section id="projects">
    <div class="container">

      <div class="text-center mb-4">
        <h2 class="section-title">My Projects</h2>
        <p class="text-light">
          Here are some projects I've worked on, including personal and team projects.
        </p>
      </div>

      <!-- Filter buttons -->
      <div class="text-center mb-5">
        <button
          v-for="cat in categories"
          :key="cat.value"
          class="btn me-2 mb-2"
          :class="activeCategory === cat.value ? 'btn-danger' : 'btn-outline-light'"
          @click="activeCategory = cat.value"
        >
          {{ cat.label }}
        </button>
      </div>

      <!-- Project cards -->
      <div class="row g-4">
        <div
          v-for="project in filteredProjects"
          :key="project.id"
          class="col-lg-4 col-md-6"
        >
          <div class="card project-card h-100">

            <!-- Image if it exists, otherwise a placeholder (for UX/UI) -->
            <img
              v-if="project.image"
              :src="project.image"
              class="card-img-top"
              :alt="project.title"
            />
            <div v-else class="card-img-top no-image">
              <span>UX/UI</span>
            </div>

            <div class="card-body d-flex flex-column">
              <h4>{{ project.title }}</h4>
              <p>{{ project.description }}</p>

              <!-- Tags -->
              <div class="d-flex flex-wrap gap-2 mb-3">
                <span
                  v-for="tag in project.tags"
                  :key="tag"
                  class="badge bg-secondary"
                >
                  {{ tag }}
                </span>
              </div>

              <!-- Button always at the bottom -->
              <div class="mt-auto">
                <!-- Web or UX/UI: opens the link -->
                <a
                  v-if="project.link"
                  :href="project.link"
                  target="_blank"
                  rel="noopener"
                  class="btn btn-outline-light"
                >
                  {{ project.category === 'uxui' ? 'View Figma' : 'Live Demo' }}
                </a>

                <!-- Adobe: opens the big image -->
                <a
                  v-else-if="project.image"
                  :href="project.image"
                  target="_blank"
                  rel="noopener"
                  class="btn btn-outline-light"
                >
                  View Design
                </a>
              </div>
            </div>
          </div>
        </div>

        <p v-if="filteredProjects.length === 0" class="text-center text-light">
          No projects in this category yet.
        </p>
      </div>

    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

// Images (the name must match the file in src/assets/images exactly)
import coffee from '../assets/images/Coffee Poster.jpg';
import disImg from '../assets/images/posterPromtion.jpg'
import dis2Img from '../assets/images/Untitled-pmt copy.jpg'
import drinkImg from '../assets/images/Untitled-1 copy.jpg'
import cvImg from '../assets/images/mycv-01.jpg'
import cardImg from '../assets/images/BackupIdCard.jpg'
import moderfactory from '../assets/images/logoweb.jpg'
import tompormit from '../assets/images/logo tompor mith-DWU64gCK.png'

const categories = [
  { label: 'All', value: 'all' },
  { label: 'Web', value: 'web' },
  { label: 'UX/UI', value: 'uxui' },
  { label: 'Adobe', value: 'adobe' },
]

const activeCategory = ref('all')

const projects = [
  // ---------- WEB ----------
  {
    id: 1,
    title: 'Alumni Website',
    description:
      'Alumni website built by a team for sharing student and alumni projects. I designed the UX/UI.',
    image: tompormit,
    category: 'web',
    tags: ['UX/UI', 'Vue', 'Bootstrap', 'CSS'],
    link: 'https://tompor-mith.vercel.app/welcome',
  },
  {
    id: 8,
    title: 'Modern Factory System',
    description:
      'A factory management system built by a team. I developed the Employee module with Node.js, covering leave requests (submit, edit, cancel) and leave history.',
    image: moderfactory,
    category: 'web',
    tags: ['HTML', 'CSS', 'JS', 'Vue', 'Node.js', 'MySql'],
    link: 'https://novakamm.factory.work.gd/',
  },

  // ---------- UX/UI (no image, only a Figma link) ----------
  {
    id: 9,
    title: 'Store managment Website Design',
    description: 'UX/UI design of the Store managment website, including wireframes and prototype.',
    image: null,
    category: 'uxui',
    tags: ['Figma', 'UX/UI'],
    link: 'https://www.figma.com/design/pX2Itsfc6fRU8izcsd3Xxs/Untitled?node-id=123-22465&t=IRrnVLNr3VLRNuxT-1', // paste your Figma link
  },
  // Copy this block to add more UX/UI projects:
  // {
  //   id: 10,
  //   title: 'Project name',
  //   description: 'Short description.',
  //   image: null,
  //   category: 'uxui',
  //   tags: ['Figma', 'Mobile App'],
  //   link: 'https://www.figma.com/design/...',
  // },

  // ---------- ADOBE ----------
  {
    id: 2,
    title: 'coffee Poster',
    description: 'Poster design made with Photoshop.',
    image: coffee,
    category: 'adobe',
    tags: ['Photoshop'],
    link: null,
  },
  {
    id: 3,
    title: 'Poster Discount',
    description: 'Poster design made with Photoshop.',
    image: disImg,
    category: 'adobe',
    tags: ['Photoshop'],
    link: null,
  },
  {
    id: 4,
    title: 'Poster Discount 2',
    description: 'Poster design made with Photoshop.',
    image: dis2Img,
    category: 'adobe',
    tags: ['Photoshop'],
    link: null,
  },
  {
    id: 5,
    title: 'Drink Poster',
    description: 'Poster design made with Photoshop.',
    image: drinkImg,
    category: 'adobe',
    tags: ['Photoshop'],
    link: null,
  },
  {
    id: 6,
    title: 'CV',
    description: 'CV design made with Illustrator.',
    image: cvImg,
    category: 'adobe',
    tags: ['Illustrator'],
    link: null,
  },
  {
    id: 7,
    title: 'Card',
    description: 'Card design made with Illustrator.',
    image: cardImg,
    category: 'adobe',
    tags: ['Illustrator'],
    link: null,
  },
]

const filteredProjects = computed(() => {
  if (activeCategory.value === 'all') return projects
  return projects.filter(p => p.category === activeCategory.value)
})
</script>

<style scoped>
.project-card p {
  white-space: pre-line;
}

.project-card .card-img-top {
  height: 220px;
  object-fit: cover;
}

/* Placeholder for projects without an image (UX/UI) */
.project-card .no-image {
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #dc3545, #6f42c1);
  color: #fff;
  font-size: 2rem;
  font-weight: 700;
  letter-spacing: 2px;
}
</style>