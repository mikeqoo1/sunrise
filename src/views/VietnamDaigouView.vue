<script setup lang="ts">
const photoBase = `${import.meta.env.BASE_URL}vietnam/`;

const orders = [
  { buyer: "快樂阿賢", product: "始祖鳥標誌連帽外套", color: "淺灰", size: "XL" },
  { buyer: "快樂阿業", product: "始祖鳥標誌淺灰格紋立領外套", color: "淺灰", size: "L" },
  { buyer: "快樂阿業", product: "加拿大鵝（想購，款式待確認）", color: "待確認", size: "待確認" },
];

const items: {
  name: string;
  modelReference?: { name: string; url: string };
  photos: { file: string; label: string }[];
}[] = [
  {
    name: "始祖鳥標誌連帽外套（深灰／深藍／淺灰）",
    photos: [
      { file: "arcteryx-hooded-jacket-charcoal-lining.jpg", label: "深灰｜內裡" },
      { file: "arcteryx-hooded-jacket-navy-lining.jpg", label: "深藍｜內裡" },
      { file: "arcteryx-hooded-jacket-light-gray-front.jpg", label: "淺灰｜正面" },
      { file: "arcteryx-hooded-jacket-light-gray-lining.jpg", label: "淺灰｜內裡" },
    ],
  },
  {
    name: "深藍／黑色立領拉鍊外套",
    photos: [{ file: "stand-collar-zip-jacket-navy-black.jpg", label: "深藍、黑色｜正面" }],
  },
  {
    name: "始祖鳥標誌淺灰格紋立領外套",
    modelReference: {
      name: "Arc’teryx Delta LT Jacket",
      url: "https://images.arcteryx.com/campaign/S19/home/S19_Corporate_Catalogue_Final_lo-res.pdf#page=17",
    },
    photos: [
      { file: "arcteryx-grid-jacket-light-gray-front.jpg", label: "淺灰｜正面" },
      { file: "arcteryx-grid-jacket-light-gray-cuff.jpg", label: "淺灰｜袖口細節" },
      { file: "arcteryx-grid-jacket-light-gray-lining.jpg", label: "淺灰｜內裡" },
    ],
  },
  {
    name: "黑色橫紋鋪棉外觀連帽外套",
    photos: [{ file: "black-horizontal-quilted-hooded-jacket.jpg", label: "黑色｜正面與吊牌" }],
  },
  {
    name: "始祖鳥標誌黑色斜紋連帽外套（橘色內裡）",
    photos: [{ file: "arcteryx-black-chevron-hooded-jacket-orange-lining.jpg", label: "黑色｜正面與橘色內裡" }],
  },
  {
    name: "始祖鳥標誌立領外套（淺灰／黑）",
    photos: [{ file: "arcteryx-stand-collar-jacket-light-gray-black.jpg", label: "淺灰、黑色｜正面" }],
  },
  {
    name: "黑色／薄荷綠拼色連帽外套",
    photos: [{ file: "black-mint-colorblock-hooded-jacket.jpg", label: "黑色與薄荷綠｜正面" }],
  },
  {
    name: "深灰圓領長袖上衣",
    photos: [
      { file: "dark-gray-crew-neck-long-sleeve-shirt.jpg", label: "深灰｜正面" },
      { file: "dark-gray-crew-neck-long-sleeve-shirt-label.jpg", label: "深灰｜內標（2XL）" },
    ],
  },
];
</script>

<template>
  <div class="vietnam-page">
    <header class="hero">
      <h1>越南代購</h1>
    </header>

    <section class="product-card info" aria-labelledby="orders-heading">
      <h2 id="orders-heading" class="name">代購登記清單</h2>
      <table class="orders">
        <thead>
          <tr>
            <th scope="col">登記人</th>
            <th scope="col">商品</th>
            <th scope="col">顏色</th>
            <th scope="col">尺寸</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="order in orders" :key="`${order.buyer}-${order.product}-${order.color}-${order.size}`">
            <td>{{ order.buyer }}</td>
            <td>{{ order.product }}</td>
            <td>{{ order.color }}</td>
            <td>{{ order.size }}</td>
          </tr>
        </tbody>
      </table>
    </section>

    <section class="grid" aria-label="本次代購商品">
      <article v-for="item in items" :key="item.name" class="product-card">
        <header class="info">
          <h2 class="name">{{ item.name }}</h2>
          <p v-if="item.modelReference" class="product-detail">
            型號參考（相似款）
            <a :href="item.modelReference.url">{{ item.modelReference.name }}</a>
          </p>
          <p v-else class="product-detail">型號待確認</p>
          <p class="product-detail">價錢待確認</p>
        </header>
        <div class="photos">
          <figure v-for="photo in item.photos" :key="photo.file">
            <a :href="photoBase + photo.file" class="thumb">
              <img :src="photoBase + photo.file" :alt="`${item.name}，${photo.label}`" loading="lazy" />
            </a>
            <figcaption>{{ photo.label }}</figcaption>
          </figure>
        </div>
      </article>
    </section>
  </div>
</template>

<style scoped>
.vietnam-page {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.hero {
  padding: 1.3rem 1.4rem;
  border-radius: 18px;
  background: linear-gradient(145deg, rgba(125, 240, 255, 0.18), rgba(140, 248, 216, 0.06));
  border: 1px solid var(--border);
  display: grid;
  gap: 0.6rem;
}

.grid {
  display: grid;
  gap: 0.9rem;
}

.product-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 14px;
  overflow: hidden;
  box-shadow: var(--shadow-soft);
  display: flex;
  flex-direction: column;
}

.thumb {
  aspect-ratio: 1;
  background: rgba(255, 255, 255, 0.04);
  display: block;
  border-radius: 8px;
  overflow: hidden;
}

.thumb img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.info {
  padding: 0.8rem 0.9rem 1rem;
  display: grid;
  gap: 0.2rem;
}

.name {
  font-weight: 700;
  font-size: 1.1rem;
}

.orders {
  width: 100%;
  border-collapse: collapse;
  text-align: left;
}

.orders th,
.orders td {
  padding: 0.5rem 0.4rem;
  border-bottom: 1px solid var(--border);
}

.photos {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 0.75rem;
  padding: 0 0.9rem 0.9rem;
}

.photos figure {
  margin: 0;
}

.photos figcaption {
  padding-top: 0.35rem;
  overflow-wrap: anywhere;
}

.product-detail,
.photos figcaption {
  color: var(--text-muted);
  font-size: 0.9rem;
}

.product-detail a {
  color: var(--accent);
  text-decoration: underline;
}

@media (max-width: 640px) {
  .hero {
    padding: 1rem 1.1rem;
  }

  .photos {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
</style>
