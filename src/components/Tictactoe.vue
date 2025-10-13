<template>
  <h1 class="mb-8 text-3xl font-bold">Tic Tac Toe</h1>

  <h3 v-if="!winner" class="text-xl mb-4">Player {{ player }}'s turn</h3>

  <!-- Grid -->
  <div class="flex flex-col items-center mb-8">
    <div v-for="(row, x) in board" :key="x" class="flex">
      
      <div v-for="(cell, y) in row" :key="y" @click="MakeMove(x, y)" :class="`border border-purple-300 w-20 h-20 hover:bg-(--link-hover-color) items-center justify-center material-icons-outlined cell cursor-pointer ${ cell === 'X' ? 'text-(--primary-color)' : 'text-(--tertiary-color)' }`">
        {{ cell === 'X' ? 'close' : cell === 'O' ? 'circle' : '' }}
      </div>
    </div>
  </div>
  
  <!-- Display Winner -->
  <h2 v-if="winner" class="text-6xl font-bold mb-8">Player '{{ winner }}' wins!</h2>

  <!-- Reset Game -->
  <button @click="ResetGame" class="px-4 py-2 bg-(--primary-color) rounded font-bold hover:bg-[#c059d9b3] duration-300 cursor-pointer">Reset Game</button>
</template>


<script setup>
import { ref, computed } from 'vue'

const player = ref('X');
const board = ref([
  ['', '', ''],
  ['', '', ''],
  ['', '', '']
])


const CalculateWinner = (squares) => {
  const lines = [
    [0, 1, 2],
    [3, 4, 5],
    [6, 7, 8],
    [0, 3, 6],
    [1, 4, 7],
    [2, 5, 8],
    [0, 4, 8],
    [2, 4, 6]
  ];
  for (let i = 0; i < lines.length; i++) {
    const [a, b, c] = lines[i];
    if (squares[a] && squares[a] === squares[b] && squares[a] === squares[c]) {
      return squares[a];
    }
  }
  return null;
}

const winner = computed(() => CalculateWinner(board.value.flat()));

const MakeMove = (x, y) => {
  if (winner.value) return; // If a winner exists, the game is over.

  if (board.value[x][y] != '') return; // The position is already ocuppied, so the player can't make a move there.

  board.value[x][y] = player.value; // The board value is set to the player who just made the move.

  player.value = player.value == 'X' ? 'O' : 'X'; // To update the player.
}

const ResetGame = () => {
  board.value = [
    ['', '', ''],
    ['', '', ''],
    ['', '', '']
  ];

  player.value = 'X';
}
</script>


<style>

</style>