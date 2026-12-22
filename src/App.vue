<script setup lang="ts">
import { ref, watch, computed, onMounted } from "vue";
import type { Meal, FoodItem } from "./types";
import FoodRow from "./components/FoodRow.vue";
import ClearButton from "./components/ClearButton.vue";

const food = ref<string>("");
const meal = ref<Meal>("早餐");
const saved = localStorage.getItem("foods");
const foods = ref<FoodItem[]>(
  saved
    ? JSON.parse(saved).map((item: FoodItem) => ({
        ...item,
        date: item.date || formatDate(item.id),
      }))
    : [],
);
onMounted(async () => {
  try {
    const res = await fetch("http://localhost:3000/foods");
    if (!res.ok) {
      alert("讀取資料失敗");
      return;
    }
    const foodsData = await res.json();
    foods.value = foodsData;
  } catch {
    console.log("目前使用瀏覽器儲存資料");
  }
});
const count = computed(() => foods.value.length);

function formatDate(timestamp: number) {
  const date = new Date(timestamp);
  const year = date.getFullYear();
  const month = date.getMonth() + 1;
  const day = date.getDate();
  const mm = String(month).padStart(2, "0");
  const dd = String(day).padStart(2, "0");
  return `${year}-${mm}-${dd}`;
}
async function addFood() {
  //新增。空值不執行
  if (food.value.trim() === "") {
    return;
  }
  //資料規格
  const data = {
    date: formatDate(Date.now()),
    name: food.value.trim(),
    meal: meal.value,
  };
  //清空輸入欄
  food.value = "";
  //執行，資料送到後端的暫存
  try {
    const res = await fetch(`http://localhost:3000/foods`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(data),
    });
    if (!res.ok) {
      alert("新增失敗，請再試一次");
      return;
    }
    const addFoodData = await res.json();
    //後端回傳的那筆放進列表
    foods.value.push(addFoodData);
  } catch {
    //存到前端，try失敗才會執行
    foods.value.push({ ...data, id: Date.now() });
  }
}

async function removeFood(id: number) {
  const index = foods.value.findIndex((item) => item.id === id);
  foods.value.splice(index, 1);
  try {
    const res = await fetch(`http://localhost:3000/foods/${id}`, {
      method: "DELETE",
    });
    if (!res.ok) {
      alert("刪除失敗，請再試一次");
      return;
    }
  } catch {
    console.log("通知後端失敗");
  }
}

watch(
  foods,
  () => {
    localStorage.setItem("foods", JSON.stringify(foods.value));
  },
  { deep: true },
);
async function clearAll() {
  if (confirm("確定刪除全部嗎") === true) {
    foods.value = [];

    try {
      await fetch(`http://localhost:3000/foods`, {
        method: "DELETE",
      });
    } catch {
      console.log("通知後端失敗");
    }
  }
}
</script>

<template>
  <div class="max-w-sm mx-auto p-4">
    <h1 class="text-3xl font-bold mb-4">今日飲食</h1>
    <form class="flex gap-2 mb-4" @submit.prevent="addFood">
      <select class="border p-2" v-model="meal">
        <option>早餐</option>
        <option>午餐</option>
        <option>點心</option>
        <option>晚餐</option>
        <option>宵夜</option>
      </select>
      <input class="border p-2 flex-1 min-w-0" v-model="food" />
      <button class="bg-gray-700 text-white p-2 border-2 rounded-md shrink-0">
        新增
      </button>
    </form>
    <p>總共 {{ count }} 筆</p>
    <ClearButton :count="count" @clear-all="clearAll" />
    <ul>
      <FoodRow
        v-for="item in foods"
        :key="item.id"
        :item="item"
        @remove="removeFood(item.id)"
      />
    </ul>
  </div>
</template>
