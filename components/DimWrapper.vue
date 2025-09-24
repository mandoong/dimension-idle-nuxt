<template>
  <div class="w-full max-w-[400px] mx-auto">
    <div class="text-center font-bold">
      {{ cell.i.toFixed(2) }}{{ cell.e > 0 ? `e${cell.e}` : "" }} Cell
    </div>

    <div class="flex gap-4 justify-center items-center my-4">
      <div class="text-sm">
        Tic Power:
        <span class="text-sm"
          >{{ ticPower.i.toFixed(3)
          }}{{ ticPower.e > 0 ? `e${ticPower.e}` : "" }}</span
        >
      </div>
      <button
        class="cursor-pointer text-sm flex gap-2 justify-center items-center rounded-[4px] text-white px-2 py-1"
        :class="
          cell.i >= ticPrice.i && cell.e >= ticPrice.e
            ? 'bg-blue-400'
            : 'bg-gray-200'
        "
        :disabled="!(cell.i >= ticPrice.i && cell.e >= ticPrice.e)"
        @click="buyTic"
      >
        Buy Tic
        <div class="text-sm">
          ({{ ticPrice.i }}{{ ticPrice.e > 0 ? `e${ticPrice.e}` : "" }})
        </div>
      </button>
    </div>
    <div class="flex flex-col gap-2 divide-y divide-gray-200">
      <div v-for="key in Object.keys(dim)" :key="key" class="flex gap-2 py-2">
        <div class="w-[150px] flex items-center">
          <span>{{ key }} Dimension</span>
          <div class="text-sm">
            (<span>{{ dimPower[key as DimKey].i.toFixed(2) }}</span>
            <span>{{
              dimPower[key as DimKey].e > 0
                ? `e${dimPower[key as DimKey].e}`
                : ""
            }}</span
            >)
          </div>
        </div>
        <div class="flex-1 text-center">
          <span>{{ dim[key as DimKey].i.toFixed(2) }}</span>
          <span>{{
            dim[key as DimKey].e > 0 ? `e${dim[key as DimKey].e}` : ""
          }}</span>
        </div>
        <button
          class="cursor-pointer flex justify-center items-center rounded-[4px] w-[100px] text-white"
          :class="
            cell.i >= currentPrice[key as DimKey].i && cell.e >= currentPrice[key as DimKey].e
              ? 'bg-blue-400'
              : 'bg-gray-200'
          "
          :disabled="
            !(cell.i >= currentPrice[key as DimKey].i && cell.e >= currentPrice[key as DimKey].e)
          "
          @click="buyDimByKey(key as DimKey)"
        >
          <span>{{ currentPrice[key as DimKey].i.toFixed(2) }}</span>
          <span>{{
            currentPrice[key as DimKey].e > 0
              ? `e${currentPrice[key as DimKey].e}`
              : ""
          }}</span>
        </button>
      </div>
    </div>

    <div class="flex justify-center items-center my-2 gap-2">
      <div class="flex-1 flex flex-col items-center gap-2">
        <div class="text-center text-sm text-gray-400">
          Dim Boost ({{ dimBoost }})
        </div>
        <button
          class="flex-[1_auto_100%] h-[54px] w-full cursor-pointer flex flex-col justify-center items-center rounded-[4px] text-white"
          :class="
            cell.i >= dimBoostPrice.i && cell.e >= dimBoostPrice.e
              ? 'bg-blue-400'
              : 'bg-gray-200'
          "
          :disabled="!(cell.i >= dimBoostPrice.i && cell.e >= dimBoostPrice.e)"
          @click="buyDimBoost"
        >
          <div class="text-center">
            Buy Boost
            <span class="text-sm"
              >({{ dimBoostPower.i.toFixed(2) }}e{{ dimBoostPower.e }})</span
            >
          </div>
          <div class="text-sm">
            {{ dimBoostPrice.i.toFixed(2) }}
            {{ dimBoostPrice.e > 0 ? `e${dimBoostPrice.e}` : "" }}
          </div>
        </button>
      </div>

      <div class="flex-1 flex flex-col items-center gap-2">
        <div class="text-center text-sm text-gray-400">Space ({{ space }})</div>
        <button
          class="flex-[1_auto_100%] h-[54px] w-full cursor-pointer flex justify-center items-center rounded-[4px] text-white"
          :class="
            cell.i >= spacePrice.i && cell.e >= spacePrice.e
              ? 'bg-blue-400'
              : 'bg-gray-200'
          "
          :disabled="!(cell.i >= spacePrice.i && cell.e >= spacePrice.e)"
          @click="buySpace"
        >
          <div class="text-center">Buy Space</div>
          <div class="text-sm">
            {{ spacePrice.i.toFixed(2) }}
            {{ spacePrice.e > 0 ? `e${spacePrice.e}` : "" }}
          </div>
        </button>
      </div>
    </div>

    <div
      class="relative w-full rounded-full h-[20px] overflow-hidden bg-gray-200"
    >
      <div
        class="h-full rounded-full bg-blue-500"
        :style="{ width: `${completePercent}%` }"
      ></div>

      <div
        class="absolute w-full top-0 left-0 flex items-center justify-center h-full text-white"
      >
        {{ completePercent.toFixed(2) }}%
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted, reactive, ref } from "vue";

type Dim = {
  i: number;
  e: number;
};

const MAX_DIM = 8;
const ts = ref(10);

const dimKeys: string[] = Array.from({ length: MAX_DIM }, (_, i) =>
  String(i + 1)
) as string[];
type DimKey = (typeof dimKeys)[number];

const cell = reactive<Dim>({
  i: 0,
  e: 0,
});

function initDim() {
  return Array.from({ length: MAX_DIM }, (_, i) => ({
    i: i == 0 ? 1 : 0,
    e: 0,
  })).reduce((acc, curr, index) => {
    acc[String(index + 1) as DimKey] = curr;
    return acc;
  }, {} as Record<DimKey, Dim>);
}

function initBuyCount() {
  return Array.from({ length: MAX_DIM }, (_) => 0).reduce(
    (acc, curr, index) => {
      acc[String(index + 1) as DimKey] = curr;
      return acc;
    },
    {} as Record<DimKey, number>
  );
}

const dim = ref<Record<DimKey, Dim>>(initDim());
const buyCount = ref<Record<DimKey, number>>(initBuyCount());
const tic = ref<number>(1);
const dimBoost = ref<number>(0);
const space = ref<number>(0);

const dimPower = computed<Record<DimKey, Dim>>(() => {
  return Array.from({ length: MAX_DIM }, (_, i) => {
    const value = i == 0 ? 1 : 2 ** buyCount.value[String(i + 1) as DimKey];
    return multipy(1, 0, convertDim(value).i, convertDim(value).e);
  }).reduce((acc, curr, index) => {
    acc[String(index + 1) as DimKey] = curr;
    return acc;
  }, {} as Record<DimKey, Dim>);
});

const dimBoostPower = computed<Dim>(() => {
  const convertValue = convertDim(2 ** dimBoost.value);
  return multipy(1, 0, convertValue.i, convertValue.e);
});
const dimBoostPrice = computed(() => {
  const convertValue = convertDim(10 ** dimBoost.value);
  return multipy(1, 3, convertValue.i, convertValue.e);
});

const ticMultiplier = computed<Dim>(() => {
  const value = 1.025 * (space.value > 0 ? 1.15 ** space.value : 1);
  const convertValue = convertDim(value);
  return multipy(1, 0, convertValue.i, convertValue.e);
});

const ticPower = computed<Dim>(() => {
  const value = ticMultiplier.value.i ** tic.value;
  const convertValue = convertDim(value);
  return multipy(1, 0, convertValue.i, convertValue.e);
});
const ticPrice = computed<Dim>(() => {
  const value = 10 ** tic.value;
  const convertValue = convertDim(value);
  return multipy(1, 0, convertValue.i, convertValue.e);
});

const spacePrice = computed<Dim>(() => {
  return multipy(1, 0, 1, 100 + 100 * space.value);
});

const priceUP: Record<DimKey, number> = {
  1: 3,
  2: 4,
  3: 5,
  4: 6,
  5: 8,
  6: 10,
  7: 12,
  8: 15,
};

const completePercent = computed(() => {
  return ((cell.e + cell.i / 10) / 300) * 100;
});

const currentPrice = computed<Record<DimKey, Dim>>(() => {
  return Array.from({ length: MAX_DIM }, (_, i) => ({
    i: 1,
    e: priceUP[i + 1] * (buyCount.value[i + 1] + 1) || 0,
  })).reduce((acc, curr, index) => {
    acc[String(index + 1) as DimKey] = curr;
    return acc;
  }, {} as Record<DimKey, Dim>);
});

function convertDim(number: number) {
  if (isNaN(number)) {
    return {
      i: 0,
      e: 0,
    };
  }
  let b = 0;

  while (number >= 10) {
    number = number / 10;
    b += 1;
  }
  return {
    i: number,
    e: b,
  };
}

function add(t1i: number, t1b: number, t2i: number, t2b: number) {
  const diff = t1b - t2b; // 1

  if (diff == 0) {
    const isNext = t1i + t2i >= 10;
    const ni = isNext ? (t1i + t2i) / 10 : t1i + t2i;
    const nb = isNext ? 1 : 0;
    return {
      i: ni,
      e: t1b + nb,
    };
  }

  const p1 = t1i;
  const p2 = diff < 0 ? 10 ** -diff * t2i : t2i / 10 ** diff;

  const isNext = p1 + p2 >= 10;

  let ni = p1 + p2;
  let nb = 0;
  if (isNext) {
    while (ni >= 10) {
      ni = ni / 10;
      nb += 1;
    }
  } else {
    ni = p1 + p2;
  }
  return {
    i: ni,
    e: t1b + nb,
  };
}

function multipy(i: number, e: number, i1: number, e1: number) {
  const res = {
    i,
    e,
  };
  res.i *= i1;
  res.e += e1;

  if (res.i >= 10) {
    res.i = res.i / 10;
    res.e += 1;
  }

  return res;
}

const getPrevYield = (i: number, e: number) => {
  // return {
  //   i: i - 1 < 0 ? i / (i - 1) : i,
  //   e: Math.max(e - 1, 0),
  // };
  return {
    i: i,
    e: e,
  };
};

function prevAdd(t1i: number, t1b: number, t2i: number, t2b: number) {
  const y = getPrevYield(t2i, t2b);

  return add(t1i, t1b, y.i, y.e);
}

function buyDimByKey(key: DimKey) {
  if (
    !(
      cell.i >= currentPrice.value[key as DimKey].i &&
      cell.e >= currentPrice.value[key as DimKey].e
    )
  )
    return;
  buyCount.value[key as DimKey] += 1;

  const nextDimPower = multipy(
    dimPower.value[key as DimKey].i,
    dimPower.value[key as DimKey].e,
    2,
    0
  );
  dimPower.value[key as DimKey].i = nextDimPower.i;
  dimPower.value[key as DimKey].e = nextDimPower.e;

  const target = dim.value[key as DimKey];
  const res = add(target.i, target.e, 1, 0);
  if (res) {
    target.i = res.i;
    target.e = res.e;
  }
}

function buyTic() {
  if (!(cell.i >= ticPrice.value.i && cell.e >= ticPrice.value.e)) return;
  tic.value += 1;
}

function buyDimBoost() {
  if (!(cell.i >= dimBoostPrice.value.i && cell.e >= dimBoostPrice.value.e))
    return;
  dimBoost.value += 1;

  resetDimBoost();
}

function buySpace() {
  if (!(cell.i >= spacePrice.value.i && cell.e >= spacePrice.value.e)) return;
  space.value += 1;
  resetSpace();
}

function run() {
  const dimKeys = Object.keys(dim.value).sort(
    (a, b) => Number(b) - Number(a)
  ) as DimKey[];
  dimKeys.shift();

  const dimBoostAndTicPower = multipy(
    dimBoostPower.value.i,
    dimBoostPower.value.e,
    ticPower.value.i,
    ticPower.value.e
  );

  for (const key of dimKeys) {
    const prevKey = String(Number(key) + 1) as DimKey;

    const y = getPrevYield(
      dim.value[prevKey as DimKey].i,
      dim.value[prevKey as DimKey].e
    );
    const xDim = multipy(
      y.i,
      y.e,
      dimPower.value[key as DimKey].i,
      dimPower.value[key as DimKey].e
    );
    const totalPower = multipy(
      xDim.i,
      xDim.e,
      dimBoostAndTicPower.i,
      dimBoostAndTicPower.e
    );

    const r = add(
      dim.value[key as DimKey].i,
      dim.value[key as DimKey].e,
      totalPower.i,
      totalPower.e
    );

    if (r) {
      dim.value[key as DimKey].i = r.i;
      dim.value[key as DimKey].e = r.e;
    }
  }

  const y0 = getPrevYield(dim.value["1"].i, dim.value["1"].e);
  const xDim0 = multipy(
    y0.i,
    y0.e,
    dimPower.value["1"].i,
    dimPower.value["1"].e
  );
  const totalPower0 = multipy(
    xDim0.i,
    xDim0.e,
    dimBoostAndTicPower.i,
    dimBoostAndTicPower.e
  );

  const r0 = prevAdd(cell.i, cell.e, totalPower0.i, totalPower0.e);

  if (r0) {
    cell.i = r0.i;
    cell.e = r0.e;
  }

  setTimeout(run, ts.value);
}

function resetDimBoost() {
  cell.i = 0;
  cell.e = 0;
  tic.value = 0;

  dim.value = initDim();
  buyCount.value = initBuyCount();
}

function resetSpace() {
  resetDimBoost();

  dimBoost.value = 0;
}

onMounted(() => {
  dim.value = initDim();
  buyCount.value = initBuyCount();

  run();
});
</script>
