<script setup lang="ts">
import { ref } from 'vue'

const menuOpen = ref(false)
const reservationSent = ref(false)

const menuItems = [
  {
    name: 'Dinner',
    image: 'https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=900&q=85',
    alt: 'Wood-fired steak served with herbs',
  },
  {
    name: 'Lunch',
    image: 'https://images.unsplash.com/photo-1625944525533-473f1a3d54e7?auto=format&fit=crop&w=900&q=85',
    alt: 'Fresh seafood with lemon and herbs',
  },
  {
    name: 'Dessert',
    image: 'https://images.unsplash.com/photo-1624353365286-3f8d62daad51?auto=format&fit=crop&w=900&q=85',
    alt: 'Rich chocolate dessert with fresh berries',
  },
  {
    name: 'Cocktails',
    image: 'https://images.unsplash.com/photo-1470337458703-46ad1756a187?auto=format&fit=crop&w=900&q=85',
    alt: 'A handcrafted cocktail at the bar',
  },
]

function submitReservation() {
  reservationSent.value = true
}
</script>

<template>
  <header class="site-header">
    <a class="brand" href="#home" aria-label="Cinder home" @click="menuOpen = false">
      <svg class="brand-mark" viewBox="0 0 36 48" aria-hidden="true">
        <path d="M19 2c3 10-5 12-4 20 1 3 4 4 6 2 4-3 3-8 3-8 7 7 8 13 5 20-3 7-10 10-17 8C4 41 1 34 4 26 7 18 15 14 15 7c2 3 2 6 1 9 6-4 5-9 3-14Z" fill="currentColor" />
        <path d="M19 25c2 5-3 7-3 11 0 2 2 3 4 2 2-1 3-3 3-5 3 4 2 8-1 10-3 2-8 1-9-3-2-5 3-8 6-15Z" fill="#100d0a" />
      </svg>
      <span class="brand-name">CINDER</span>
      <span class="brand-tagline"><i></i> Wood-Fired Kitchen &amp; Bar <i></i></span>
    </a>
    <button class="menu-toggle" type="button" :aria-expanded="menuOpen" aria-label="Toggle navigation" @click="menuOpen = !menuOpen">
      <span></span><span></span><span></span>
    </button>
    <nav class="main-nav" :class="{ open: menuOpen }" aria-label="Main navigation">
      <a class="active" href="#home" @click="menuOpen = false">Home</a>
      <a href="#menu" @click="menuOpen = false">Menu</a>
      <a href="#story" @click="menuOpen = false">Our Story</a>
      <a href="#events" @click="menuOpen = false">Private Dining</a>
      <a href="#gallery" @click="menuOpen = false">Gallery</a>
      <a href="#contact" @click="menuOpen = false">Contact</a>
      <a class="button button-outline nav-reserve" href="#reservations" @click="menuOpen = false">Reserve a Table</a>
    </nav>
  </header>

  <main>
    <section id="home" class="hero">
      <div class="hero-shade"></div>
      <div class="hero-content page-width">
        <p class="eyebrow">Fire. Flavor. Gathering.</p>
        <h1>An Elevated<br />Dining Experience,<br /><em>Forged by Fire.</em></h1>
        <p class="hero-copy">Prime cuts, seasonal ingredients and<br class="desktop-only" /> bold, wood-fired flavors.</p>
        <div class="hero-actions">
          <a href="#menu" class="button button-fill">View Menus</a>
          <a href="#reservations" class="button button-outline">Reserve a Table</a>
        </div>
      </div>
      <div class="hero-caption">Live fire, thoughtfully done <span>—</span> Niceville, Florida</div>
    </section>

    <section class="values" aria-label="What makes Cinder special">
      <div class="value-item"><span class="flame-icon">♨</span><span>Wood-Fired Cuisine</span></div>
      <div class="value-item"><span class="steak-icon">◈</span><span>Premium Cuts</span></div>
      <div class="value-item"><span class="leaf-icon">◢</span><span>Seasonal Ingredients</span></div>
      <div class="value-item"><span class="cocktail-icon">♧</span><span>Craft Cocktails</span></div>
    </section>

    <section id="story" class="story split-dark">
      <div class="story-photo photo-panel" role="img" aria-label="Warm wood-fired restaurant dining room"></div>
      <div class="story-copy dark-copy">
        <p class="eyebrow with-rule">Our Story</p>
        <h2>The Heart of Cinder</h2>
        <p>Cinder was born from a passion for fire, flavor and exceptional hospitality. We bring together premium ingredients, time-honored techniques and a modern approach to create a dining experience that feels both elevated and inviting.</p>
        <a class="button button-outline" href="#chef">Learn More</a>
        <span class="watermark-flame" aria-hidden="true">♨</span>
      </div>
    </section>

    <section id="menu" class="menu-section light-section">
      <div class="menu-intro">
        <p class="eyebrow with-rule">Our Menu</p>
        <h2>Bold Flavors.<br />Thoughtfully Crafted.</h2>
        <p>A menu inspired by fire, seasonality and the finest ingredients.</p>
        <a class="button button-fill" href="#gallery">Explore the Menu</a>
      </div>
      <div id="gallery" class="menu-grid">
        <a v-for="item in menuItems" :key="item.name" class="menu-card" href="#reservations">
          <img :src="item.image" :alt="item.alt" loading="lazy" />
          <span>{{ item.name }}</span>
        </a>
      </div>
    </section>

    <section id="chef" class="chef split-dark">
      <div class="chef-photo photo-panel" role="img" aria-label="Chef preparing a plate in the Cinder kitchen"></div>
      <div class="chef-copy dark-copy">
        <p class="eyebrow with-rule">Meet the Chef</p>
        <h2>Chef Julian Cross</h2>
        <p>With a passion for wood-fired cooking and a commitment to fresh, seasonal ingredients, Chef Julian brings bold, modern flavors to every dish at Cinder.</p>
        <a class="button button-outline" href="#story">Meet the Chef</a>
      </div>
    </section>

    <section id="events" class="events light-section">
      <div class="events-copy">
        <p class="eyebrow with-rule">Private Dining &amp; Events</p>
        <h2>An Exceptional Setting<br />for Every Occasion</h2>
        <p>From intimate gatherings to corporate events, our private dining spaces offer a refined atmosphere, custom menus and personalized service.</p>
        <a class="button button-fill" href="#reservations">Plan Your Event</a>
      </div>
      <div class="events-photo photo-panel" role="img" aria-label="Elegant private dining table set for an evening event"></div>
    </section>

    <section id="reservations" class="reservation">
      <div class="reservation-shade"></div>
      <div class="reservation-content">
        <p class="eyebrow">Reservations</p>
        <h2>Reserve Your Table</h2>
        <p>Experience the warmth, flavor and hospitality of Cinder.</p>
        <form v-if="!reservationSent" class="reservation-form" @submit.prevent="submitReservation">
          <label class="sr-only" for="reservation-date">Choose a date</label>
          <input id="reservation-date" type="date" required />
          <label class="sr-only" for="reservation-guests">Number of guests</label>
          <select id="reservation-guests" required>
            <option value="" disabled selected>Guests</option>
            <option v-for="guest in [1, 2, 3, 4, 5, 6]" :key="guest" :value="guest">{{ guest }} {{ guest === 1 ? 'guest' : 'guests' }}</option>
          </select>
          <button class="button button-fill" type="submit">Find a Table</button>
        </form>
        <p v-else class="reservation-confirmation" role="status">Thank you! Please call (850) 555-0148 to confirm your reservation.</p>
      </div>
    </section>
  </main>

  <footer id="contact" class="site-footer">
    <a class="brand footer-brand" href="#home" aria-label="Cinder home">
      <svg class="brand-mark" viewBox="0 0 36 48" aria-hidden="true"><path d="M19 2c3 10-5 12-4 20 1 3 4 4 6 2 4-3 3-8 3-8 7 7 8 13 5 20-3 7-10 10-17 8C4 41 1 34 4 26 7 18 15 14 15 7c2 3 2 6 1 9 6-4 5-9 3-14Z" fill="currentColor"/><path d="M19 25c2 5-3 7-3 11 0 2 2 3 4 2 2-1 3-3 3-5 3 4 2 8-1 10-3 2-8 1-9-3-2-5 3-8 6-15Z" fill="#100d0a"/></svg>
      <span class="brand-name">CINDER</span>
      <span class="brand-tagline"><i></i> Wood-Fired Kitchen &amp; Bar <i></i></span>
    </a>
    <div class="footer-column">
      <h3>Visit Us</h3>
      <p>⌖ &nbsp; 482 Riverstone Blvd<br /><span>Niceville, FL 32578</span></p>
    </div>
    <div class="footer-column">
      <h3>Hours</h3>
      <p>Mon – Thu &nbsp; 4:00 PM – 10:00 PM<br />Fri – Sat &nbsp;&nbsp;&nbsp; 4:00 PM – 11:00 PM<br />Sun &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 10:00 AM – 9:00 PM</p>
    </div>
    <div class="footer-column social-column">
      <h3>Stay Connected</h3>
      <div class="social-links">
        <a href="https://instagram.com" aria-label="Instagram">ig</a>
        <a href="https://facebook.com" aria-label="Facebook">f</a>
        <a href="https://youtube.com" aria-label="YouTube">▶</a>
      </div>
    </div>
    <div class="footer-bottom">© 2026 Cinder Wood-Fired Kitchen &amp; Bar. Demo concept.</div>
  </footer>
</template>
