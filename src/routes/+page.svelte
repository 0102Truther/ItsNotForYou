<script lang="ts">
	type GameState = 'playing' | 'won' | 'dead';
	type Fruit = 'jeruk-bali' | 'mangga' | 'pepaya';

	let gameState = $state<GameState>('playing');
	let selectedFruit = $state<Fruit | null>(null);

	// Fungsi untuk membuat suara berisik menggunakan Web Audio API
	function playNoiseSound() {
		const audioContext = new (window.AudioContext || (window as any).webkitAudioContext)();
		
		// Buat buffer untuk white noise
		const bufferSize = audioContext.sampleRate * 2; // 2 detik
		const buffer = audioContext.createBuffer(1, bufferSize, audioContext.sampleRate);
		const data = buffer.getChannelData(0);
		
		// Generate white noise dengan variasi
		for (let i = 0; i < bufferSize; i++) {
			data[i] = Math.random() * 2 - 1;
		}
		
		// Source untuk noise
		const noiseSource = audioContext.createBufferSource();
		noiseSource.buffer = buffer;
		
		// Tambahkan oscillator untuk efek berisik
		const oscillator = audioContext.createOscillator();
		oscillator.type = 'sawtooth';
		oscillator.frequency.setValueAtTime(100, audioContext.currentTime);
		oscillator.frequency.exponentialRampToValueAtTime(20, audioContext.currentTime + 1.5);
		
		// Filter untuk membuat suara lebih mengganggu
		const filter = audioContext.createBiquadFilter();
		filter.type = 'lowpass';
		filter.frequency.setValueAtTime(800, audioContext.currentTime);
		
		// Gain untuk kontrol volume
		const gainNode = audioContext.createGain();
		gainNode.gain.setValueAtTime(0.3, audioContext.currentTime);
		gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 1.8);
		
		// Koneksi audio nodes
		noiseSource.connect(filter);
		oscillator.connect(filter);
		filter.connect(gainNode);
		gainNode.connect(audioContext.destination);
		
		// Play sounds
		noiseSource.start(audioContext.currentTime);
		noiseSource.stop(audioContext.currentTime + 2);
		oscillator.start(audioContext.currentTime);
		oscillator.stop(audioContext.currentTime + 1.5);
	}

	function chooseFruit(fruit: Fruit) {
		selectedFruit = fruit;
		
		if (fruit === 'mangga') {
			gameState = 'won';
		} else {
			// Mainkan suara berisik
			playNoiseSound();
			gameState = 'dead';
		}
	}

	function resetGame() {
		gameState = 'playing';
		selectedFruit = null;
	}

	const fruits = [
		{ id: 'jeruk-bali' as Fruit, name: 'Jeruk Bali', emoji: '🍊' },
		{ id: 'mangga' as Fruit, name: 'Mangga', emoji: '🥭' },
		{ id: 'pepaya' as Fruit, name: 'Pepaya', emoji: '🍈' }
	];
</script>

<div class="container">
	<h1 class="title">It's Not For You</h1>
	
	{#if gameState === 'playing'}
		<p class="instruction">Pilih satu buah untuk bertahan hidup...</p>
		<div class="fruits">
			{#each fruits as fruit}
				<button 
					class="fruit-btn"
					onclick={() => chooseFruit(fruit.id)}
				>
					<span class="emoji">{fruit.emoji}</span>
					<span class="name">{fruit.name}</span>
				</button>
			{/each}
		</div>
	{:else if gameState === 'won'}
		<div class="result won">
			<div class="emoji-large">🎉</div>
			<h2>Selamat! Anda Selamat!</h2>
			<p>Mangga adalah pilihan yang tepat.</p>
			<button class="reset-btn" onclick={resetGame}>Main Lagi</button>
		</div>
	{:else if gameState === 'dead'}
		<div class="result dead">
			<div class="emoji-large">💀</div>
			<h2>Anda Mati!</h2>
			<p>{selectedFruit === 'jeruk-bali' ? 'Jeruk Bali' : 'Pepaya'} bukan untuk Anda.</p>
			<button class="reset-btn" onclick={resetGame}>Coba Lagi</button>
		</div>
	{/if}
</div>

<style>
	:global(body) {
		margin: 0;
		padding: 0;
		font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		min-height: 100vh;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.container {
		text-align: center;
		padding: 2rem;
		max-width: 600px;
		width: 100%;
	}

	.title {
		font-size: 3rem;
		color: white;
		margin-bottom: 1rem;
		text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
	}

	.instruction {
		font-size: 1.3rem;
		color: rgba(255, 255, 255, 0.9);
		margin-bottom: 3rem;
	}

	.fruits {
		display: flex;
		gap: 1.5rem;
		justify-content: center;
		flex-wrap: wrap;
	}

	.fruit-btn {
		background: white;
		border: none;
		border-radius: 20px;
		padding: 2rem 1.5rem;
		cursor: pointer;
		transition: all 0.3s ease;
		box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
		min-width: 150px;
	}

	.fruit-btn:hover {
		transform: translateY(-10px);
		box-shadow: 0 15px 40px rgba(0, 0, 0, 0.3);
	}

	.fruit-btn:active {
		transform: translateY(-5px);
	}

	.emoji {
		display: block;
		font-size: 4rem;
		margin-bottom: 0.5rem;
	}

	.name {
		display: block;
		font-size: 1.2rem;
		font-weight: 600;
		color: #333;
	}

	.result {
		background: white;
		border-radius: 30px;
		padding: 3rem 2rem;
		box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
		animation: slideIn 0.5s ease;
	}

	@keyframes slideIn {
		from {
			opacity: 0;
			transform: translateY(-30px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	.emoji-large {
		font-size: 6rem;
		margin-bottom: 1rem;
	}

	.result h2 {
		font-size: 2.5rem;
		margin: 1rem 0;
	}

	.won h2 {
		color: #10b981;
	}

	.dead h2 {
		color: #ef4444;
	}

	.result p {
		font-size: 1.3rem;
		color: #666;
		margin-bottom: 2rem;
	}

	.reset-btn {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		border: none;
		border-radius: 50px;
		padding: 1rem 3rem;
		font-size: 1.2rem;
		font-weight: 600;
		cursor: pointer;
		transition: all 0.3s ease;
		box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
	}

	.reset-btn:hover {
		transform: translateY(-3px);
		box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3);
	}

	.reset-btn:active {
		transform: translateY(-1px);
	}

	@media (max-width: 600px) {
		.title {
			font-size: 2rem;
		}

		.fruits {
			flex-direction: column;
			align-items: center;
		}

		.fruit-btn {
			width: 100%;
			max-width: 250px;
		}
	}
</style>
