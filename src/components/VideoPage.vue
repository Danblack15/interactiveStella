<template>
	<div class="video-page">
		<video 
			ref="cameraVideo" 
			autoplay 
			playsinline
			muted
			class="camera-layer"
		></video>

		<video 
			ref="alphaVideo" 
			:src="`/FFF_1_alfa.${iOS() ? 'mp4' : 'webm'}`"
			muted 
			playsinline
			@loadedmetadata="onLoadedData"
			class="alpha-video"
		></video>
		<button 
			v-if="videoIsLoaded && !videoIsStart"
			class="play-button"
			@click="startCamera"
		>
			Сфотографироваться
		</button>

		<div v-if="timer || isReady" class="timer">
			{{ isReady ? 'Приготовьтесь' : timer }}
		</div>

		<canvas ref="photoCanvas" style="display: none;"></canvas>

		<div v-if="showResult" class="result-modal" @click="closeResult">
			<div class="result-content" @click.stop>
				<img :src="photoData" alt="Your photo" class="result-photo" />
				<div class="result-buttons">
					<button @click="downloadPhoto" class="download-btn">💾 Сохранить</button>
					<button @click="closeResult" class="close-btn">🔄 Заново</button>
				</div>
			</div>
		</div>
	</div>
</template>

<script setup lang="ts">
import { onMounted, ref, nextTick, onBeforeUnmount } from 'vue'
import { iOS } from '@/utils/device'

const cameraVideo = ref<HTMLVideoElement | null>(null)
const alphaVideo = ref<HTMLVideoElement | null>(null)
const photoCanvas = ref<HTMLCanvasElement | null>(null)

const isPlayAttempted = ref(false)
const videoIsLoaded = ref(false)
const videoIsStart = ref()
const isReady = ref(false);
const timer = ref()

const showResult = ref(false)
const photoData = ref('')

let mediaStream: MediaStream | null = null

// Функция создания фотографии
const takePhoto = () => {
	if (!cameraVideo.value || !alphaVideo.value || !photoCanvas.value) {
		console.error('Required elements not ready')
		return
	}
	
	try {
		const canvas = photoCanvas.value
		const ctx = canvas.getContext('2d')
		
		if (!ctx) {
			console.error('Cannot get canvas context')
			return
		}
		
		// Устанавливаем размеры canvas как у видео с камеры
		const cameraWidth = cameraVideo.value.videoWidth
		const cameraHeight = cameraVideo.value.videoHeight
		
		if (cameraWidth === 0 || cameraHeight === 0) {
			console.error('Video dimensions not ready')
			return
		}
		
		canvas.width = cameraWidth
		canvas.height = cameraHeight

		ctx.imageSmoothingEnabled = true
    	ctx.imageSmoothingQuality = 'high'
		
		// 1. Рисуем видео с камеры (зеркально отраженное)
		ctx.save()
		ctx.scale(-1, 1) // Отражаем по горизонтали для зеркального эффекта
		ctx.drawImage(cameraVideo.value, -cameraWidth, 0, cameraWidth, cameraHeight)
		ctx.restore()
		
		// 2. Рисуем альфа-видео поверх с учетом его позиции и трансформации
		const alphaVideoElement = alphaVideo.value
		const alphaWidth = alphaVideoElement.videoWidth
		const alphaHeight = alphaVideoElement.videoHeight
		
		if (alphaWidth > 0 && alphaHeight > 0) {
			// Получаем текущие стили альфа-видео
			const alphaStyle = window.getComputedStyle(alphaVideoElement)
			const transform = alphaStyle.transform
			const translateX = parseFloat(alphaStyle.transform.match(/translateX\(([^)]+)\)/)?.[1] || '0')
			
			// Вычисляем позицию для отрисовки (соответствует transform: translateX(-23%))
			const translatePercent = -23
			const xOffset = (cameraWidth * translatePercent) / 100
			
			// Рисуем альфа-видео с учетом его позиции
			// Важно: альфа-видео должно иметь ту же высоту, что и камера
			const targetHeight = cameraHeight
			const targetWidth = (alphaWidth / alphaHeight) * targetHeight
			
			ctx.imageSmoothingEnabled = true
      		ctx.imageSmoothingQuality = 'high'

			ctx.drawImage(
				alphaVideoElement,
				xOffset,
				0,
				targetWidth,
				targetHeight
			)
		}
		
		// Сохраняем фото в base64
		photoData.value = canvas.toDataURL('image/png')
		showResult.value = true
		
		console.log('Photo taken successfully')
		
	} catch (error) {
		console.error('Error taking photo:', error)
	}
}

// Скачивание фотографии
const downloadPhoto = () => {
	if (!photoData.value) return
	
	const link = document.createElement('a')
	link.download = `photo_${new Date().getTime()}.png`
	link.href = photoData.value
	link.click()
}

// Закрытие результата
const closeResult = () => {
	showResult.value = false
	photoData.value = ''
	startCamera()
}

const startCamera = async () => {
	try {
		// Запрашиваем доступ к камере
		const stream = await navigator.mediaDevices.getUserMedia({
			video: {
				width: { ideal: 1280 },
				height: { ideal: 720 },
				facingMode: 'user' // 'user' для передней камеры, 'environment' для задней
			},
			audio: false
		})
		
		mediaStream = stream
		
		if (cameraVideo.value) {
			cameraVideo.value.srcObject = stream
			await cameraVideo.value.play()
			console.log('Camera started')
		}

		playVideo()
		videoIsStart.value = true;
		isReady.value = true

		setTimeout(() => {
			isReady.value = false;
			timer.value = 3;
			const timerInterval = setInterval(() => {
				timer.value -= 1
				if (timer.value < 0) {
					clearInterval(timerInterval)
					timer.value = null
					takePhoto()
				}
			}, 1000)
		}, 2500);
		
	} catch (error) {
		console.error('Error accessing camera:', error)
	}
}

const playVideo = async () => {
	if (!alphaVideo.value) return
	
	try {
		// На iOS видео должно быть muted и playsinline для автовоспроизведения
		alphaVideo.value.muted = true
		await alphaVideo.value.play()
		console.log('Video playing successfully')
	} catch (error) {
		console.error('Play failed:', error)
		
		// Альтернативный подход для iOS - ждем взаимодействия пользователя
		if (iOS()) {
			const playOnInteraction = async () => {
				if (alphaVideo.value && !isPlayAttempted.value) {
					try {
						await alphaVideo.value.play()
						isPlayAttempted.value = true
						// Удаляем слушатели после успешного воспроизведения
						document.removeEventListener('touchstart', playOnInteraction)
						document.removeEventListener('click', playOnInteraction)
					} catch (err) {
						console.error('Still cannot play:', err)
					}
				}
			}
			
			// Ждем касания или клика для запуска
			document.addEventListener('touchstart', playOnInteraction, { once: true })
			document.addEventListener('click', playOnInteraction, { once: true })
		}
	}
}

const onLoadedData = () => {
	videoIsLoaded.value = true;
}

onBeforeUnmount(() => {
	// Останавливаем камеру при размонтировании
	if (mediaStream) {
		mediaStream.getTracks().forEach(track => track.stop())
	}
})
</script>

<style>
video {
	width: auto;
	height: 100dvh; /* 1920px */
	object-fit: cover;
}

.alpha-video {
	position: relative;
	z-index: 2;
	transform: translateX(-23%)
}

.camera-layer {
	width: 100%;
	height: 100%;
	position: absolute;
	top: 0;
	left: 0;
	transform: scaleX(-1);
	z-index: 0;
}

.play-button {
	position: absolute;
	left: 50%;
	transform: translateX(-50%);
	bottom: 50px;
	background: black;
	color: white;
	border-radius: 15px;
	padding: 7px 15px;
	font-size: 5vw;
	z-index: 22;
}

.timer {
	position: absolute;
	left: 50%;
	top: 50%;
	transform: translate(-50%, -50%);
	min-width: 50px;
	height: 50px;
	background: white;
	border-radius: 20px;
	padding: 5px;
	font-size: 8vw;
	color: black;
	display: flex;
	justify-content: center;
	align-items: center;
	z-index: 2
}

.result-modal {
	position: absolute;
	top: 0;
	left: 0;
	height: 100dvh;
	z-index: 2;
}

.result-buttons {
	position: absolute;
	bottom: 50px;
	left: 50%;
	transform: translateX(-50%);
	display: flex;
	gap: 15px;
}

.result-buttons button {
	background: white;
	white-space: nowrap;
	font-size: 5vw;
	padding: 5px 15px;
	border-radius: 20px;
}
</style>