<template>
  <div>
    <div class="md:ml-6 mt-24 md:mt-24 poppins max-w-3xl">
      <p class="font-extralight text-xl">Hej! My name is Thea Ravnsbæk Bode, and I’m a huge nerd (and a graphic and digital designer). I love studying humans’ weird behaviors, wearing long black dresses and listening to vinyl while I eat Djungelvrål.</p>

      <!-- Education -->
      <h2 class="mt-16 mb-6 font-normal uppercase text-xl">Education</h2>
      <div v-for="(item, index) in education" :key="'edu-' + index" class="grid grid-cols-1 md:grid-cols-[16rem_1fr] gap-x-6 mb-10">
        <p class="text-base font-extralight italic">{{ item.period }}</p>
        <div>
          <p class="text-base font-normal text-lg">{{ item.title }}</p>
          <p v-if="item.description" class="text-base font-extralight mt-1">{{ item.description }}</p>
        </div>
      </div>

      <!-- Work experience -->
      <h2 class="mt-8 mb-6 font-normal uppercase tracking-wide text-xl">Work experience</h2>
      <div v-for="(item, index) in experience" :key="'exp-' + index" class="grid grid-cols-1 md:grid-cols-[16rem_1fr] gap-x-6 mb-10">
        <p class="text-base font-extralight italic">{{ item.period }}</p>
        <div>
          <p class="text-base font-normal text-lg">{{ item.title }}</p>
          <p v-if="item.description" class="text-base font-extralight mt-1">{{ item.description }}</p>
        </div>
      </div>
    </div>

    <div class="image-container">
      <img v-for="(image, index) in images" :key="index" :src="image.src" :style="{ bottom: image.positionY + 'px', left: image.positionX + 'px' }" class="sticker absolute">
    </div>
  </div>
</template>

<script>
import TheaImage from '@/assets/images/thea.png';
import Thea2Image from '@/assets/images/thealille.png';
import Thea3Image from '@/assets/images/thea3.png';
import Thea5Image from '@/assets/images/thea5.png';
import Thea6Image from '@/assets/images/thea6.png';
import Thea8Image from '@/assets/images/thea8.png';
import Thea9Image from '@/assets/images/thea9.png';

export default {
  data() {
    return {
      images: [
        { src: TheaImage, positionX: 100, positionY: -700, speed: 5 },
        { src: Thea2Image, positionX: 200, positionY: -600, speed: 7 },
        { src: Thea3Image, positionX: 700, positionY: -610, speed: 4 },
        { src: Thea5Image, positionX: 500, positionY: -950, speed: 6 },
        { src: Thea6Image, positionX: 900, positionY: -1500, speed: 8 },
        { src: Thea8Image, positionX: 600, positionY: -1060, speed: 3 },
        { src: Thea9Image, positionX: 300, positionY: -1600, speed: 7 },
      ],
      education: [
        {
          period: 'Aug 2026 – Jun 2028',
          title: 'University of Copenhagen, MA in Visual Culture',
          description: 'Through my master’s, I study images and visual media and learn to understand their meaning, use and impact in our society.',
        },
        {
          period: 'Sep 2023 – Jun 2026',
          title: 'Danish School of Media and Journalism, Bachelor’s degree in Visual Communication, Coded Design',
          description: 'My bachelor’s has given me strong practical skills in working creatively, conceptually and analytically with graphic and digital design, with a particular focus on code as a creative tool.',
        },
        {
          period: 'Sep 2021 – May 2022',
          title: 'Fana Folkehøgskule in Bergen, visual arts',
          description: 'Classes in the principles and techniques of visual art, such as oil painting, charcoal, linocut and watercolour.',
        },
        {
          period: 'Aug 2017 – Jun 2020',
          title: 'Nørre Gymnasium, upper secondary school, biotechnology and mathematics',
        },
      ],

      experience: [
        {
          period: 'Aug 2026 –',
          title: 'Editorial Assistant, Radionauterne',
          description: 'I develop graphic material such as logos, material for shows and social media videos. I publish podcast episodes via RSS and maintain and further develop their WordPress website. I also write texts, including scripts for Mininaut and episode descriptions.',
        },
        {
          period: 'Oct 2025 – Mar 2026',
          title: 'Intern, No Parking',
          description: 'I helped generate ideas and develop concepts for museum exhibitions across the Nordic countries. I made sketches and drafts for tenders and developed graphic material for screens, posters and spaces.',
        },
        {
          period: 'May 2025 –',
          title: 'Front of house staff/bartender at the culture and comedy venue Teater Play',
        },
        {
          period: 'Feb 2023 – Apr 2025',
          title: 'Bartender and cloakroom, K. B. Hallen',
        },
        {
          period: 'Jul 2022 – Aug 2023',
          title: 'Student Assistant, VF-Auktion',
          description: 'Scanned and numbered stamps and similar items so they could be sold at online auctions.',
        },
        {
          period: 'Aug 2020 – Jun 2021',
          title: 'Social-pedagogical support assistant for a young man with cerebral palsy taking single-subject HF courses',
        },
        {
          period: 'Sep 2019 – Aug 2021',
          title: 'Volunteer at KOMsammen KBH, Ventilen’s drop-in centre for young people who feel lonely',
        },
      ],
    };
  },
  mounted() {
    this.animateImages();
  },
  methods: {
    animateImages() {
      const self = this;
      setInterval(() => {
        self.images.forEach(image => {
          image.positionY += image.speed;
          if (image.positionY >= window.innerHeight) {
            image.positionY = -800;
          }
        });
      }, 50);
    }
  }
};
</script>

<style>
.image-container {
  position: fixed;
  top: 0;
  left: 0;
  width: 50%;
  height: 50%;
}

.sticker {
  height: 60%;
}
</style>
