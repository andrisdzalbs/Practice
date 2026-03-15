<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue';

// Ссылка на DOM-элемент слоя, который будет двигаться при скролле
const layer = ref<null | HTMLElement>(null);

/**
 * Функция для расчета движения элементов при прокрутке.
 * Вызывается на каждый "тик" скролла.
 */
const movePlane = () => {
  const scrollY = window.scrollY; // Получаем текущее количество пролистанных пикселей

  if (layer.value) {
    // Двигаем весь слой по оси X. 
    // Множитель 1.5 определяет скорость: чем выше, тем быстрее улетает слой.
    layer.value.style.transform = `translateX(${scrollY * 1.5}px)`;
  }
};

// Регистрируем событие скролла при монтировании компонента в браузер
onMounted(() => {
  window.addEventListener('scroll', movePlane);
});

// Обязательно удаляем событие, чтобы не было утечек памяти, когда мы уходим со страницы
onUnmounted(() => {
  window.removeEventListener('scroll', movePlane);
});
</script>

<template>
  <div class="root">
    <!-- Слой, который зафиксирован на экране и улетает вправо через JS -->
    <div ref="layer" class="layer">
      <div class="texts">
        <div class="title">
          Начните путешествие в
          <div class="content">
            <!-- Слой только с контуром букв -->
            <span class="accent accent-stroke">Исландию</span><br />
            <!-- Слой с заливкой, который обрезается "волной" -->
            <span class="accent accent-wave">Исландию</span><br />
          </div>
          прямо сейчас
        </div>
      </div>
      <!-- Картинка самолета, летит вместе со всем слоем -->
      <img src="/images/plane.png" alt="Plane" class="plane">
    </div>

    <!-- Фоновая картинка №1. Растянута на 200vh для долгого скролла -->
    <div class="bg bg-1"></div>

    <!-- Текстовый блок между картинками -->
    <div class="welcome-block">
      <div class="welcome-text">
        Welcome to
        <!-- Текст, через который "просвечивает" фон bg1.jpg -->
        <div class="transparent-text">Iceland</div>
      </div>
    </div>

    <!-- Фоновая картинка №2 -->
    <div class="bg bg-2"></div>
  </div>
</template>

<style lang="sass" scoped>
@import '../assets/styles/main'

/**
 * Анимация "Волны" через изменение координат точек обрезки (clip-path).
 * Мы меняем высоту точек по оси Y (второе число в парах), создавая эффект качания.
 */
@keyframes wave 
  0%, 100%
    clip-path: polygon(0% 60%, 15% 65%, 30% 60%, 45% 55%, 60% 60%, 75% 65%, 90% 60%, 100% 55%, 100% 100%, 0% 100%)
  50%
    clip-path: polygon(0% 55%, 15% 60%, 30% 65%, 45% 60%, 60% 55%, 75% 60%, 90% 65%, 100% 60%, 100% 100%, 0% 100%)

.root 
  font-family: "Poppins", serif
  color: $white
  background-color: $backgroundColor  
  overflow-x: hidden // Прячем горизонтальную полосу прокрутки, когда слой улетает

.layer
  position: fixed // Слой стоит на месте, пока мы крутим страницу
  left: 0
  width: 100% 
  height: 100vh
  background-color: $backgroundColor // Если этот фон мешает видеть bg-1, его стоит убрать или сделать прозрачным

.texts
  position: absolute
  left: 50%
  top: 50%
  text-align: center
  font-family: 'Roboto', sans-serif
  font-size: 44px
  font-weight: 700
  transform: translate(-50%, -50%) // Центрируем блок точно по середине

.plane
  z-index: 2
  position: absolute
  left: -50vh // Начальная позиция самолета (за левым краем экрана)
  height: 100vh

.bg
  background-size: cover
  background-attachment: fixed // Эффект параллакса (фон стоит, контент едет)

.bg-1
  background-image: url('/images/bg1.jpg')
  height: 200vh

.welcome-block
  height: 50vh
  display: flex
  justify-content: center
  align-items: center
  text-align: center

.welcome-text
  font-size: 3em
  font-weight: 200
  text-transform: uppercase

.transparent-text
  font-size: 4em
  font-weight: 900
  background: url(/images/bg1.jpg)
  background-size: cover
  background-attachment: fixed
  -webkit-background-clip: text // Обрезает фон по форме букв
  background-clip: text
  color: transparent // Делает сам шрифт прозрачным, чтобы видеть фон сквозь него

.bg-2
  background-image: url('/images/bg2.jpeg')
  height: 150vh

.content
  position: relative // Контейнер для двух "Исландий", наложенных друг на друга

.accent
  position: absolute
  left: 50%
  top: 50%
  font-size: 140px 
  color: transparent
  transform: translate(-50%, -50%)

.accent-stroke
  -webkit-text-stroke: 2px $accentColor // Рисует только контур букв

.accent-wave
  color: $accentColor // Заливает буквы цветом
  animation: wave 4s ease-in-out infinite // Запускает бесконечное движение волны
</style>
