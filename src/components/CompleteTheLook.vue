<template>
  <div class="conteiner">
    <h2>Карта сокровищ</h2>

    <div class="map-container">
      <img src="/2.jpg" class="map-image" alt="Карта">

      <div 
      class="treasure-point"
      style="top: 20%; left: 30%;"
      @mouseenter="showTreasure = 1"
      @mouseleave="showTreasure = 0"
      >
      <div class="point">
      </div>
    </div>
    
  </div>
  </template>