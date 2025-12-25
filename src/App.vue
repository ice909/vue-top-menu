```vue
<script setup lang="ts">
import { useResizeObserver, onClickOutside } from "@vueuse/core";
import { computed, nextTick, ref, onMounted } from "vue";

const rightMenus = ref([
  {
    label: "Year",
  },
  {
    label: "Month",
  },
  {
    label: "Week",
  },
  {
    label: "Sort",
  },
  {
    label: "Select All",
  },
]);

const firstButton = ref({
  label: "+ Add",
});
const alwaysButtons = ref([
  {
    label: "upload file",
  },
  {
    label: "upload folder",
  },
]);

const otherButtons = ref([
  "Download",
  "Share",
  "Delete",
  "Add to",
  "Move to",
  "Rename",
  "Copy",
  "Detail",
]);

const barRef = ref<HTMLDivElement>(); // 整个顶部栏
const leftRef = ref<HTMLDivElement>(); // 左侧容器
const otherButtonsWrapRef = ref<HTMLDivElement>(); // otherButtons 的包裹层
const moreBtnRef = ref<HTMLButtonElement>(); // “更多”按钮
const rightRef = ref<HTMLDivElement>();
const moreMenuRef = ref<HTMLDivElement>(); // Dropdown wrapper for click outside

const showMoreMenu = ref(false);

onClickOutside(moreMenuRef, () => {
  showMoreMenu.value = false;
});

const sliceIndex = ref(-1);
let moreItemWidth = 64; // Default width

function calcAvailableWidth() {
  if (!barRef.value || !leftRef.value || !rightRef.value) return 0;

  const barStyle = getComputedStyle(barRef.value);
  const barWidth = barRef.value.clientWidth;

  // Padding of the bar
  const paddingX =
    parseFloat(barStyle.paddingLeft || "0") +
    parseFloat(barStyle.paddingRight || "0");

  // Gap of the bar (between left and right clusters)
  // We can't easily read gap from flex container gap property in all cases,
  // but we know it's gap-[20px] -> 20px.
  // Ideally, use: parseFloat(barStyle.columnGap || barStyle.gap || '0')
  const barGap = parseFloat(barStyle.columnGap || barStyle.gap || "0");

  const leftChildren = Array.from(leftRef.value.children) as HTMLElement[];
  const leftStyle = getComputedStyle(leftRef.value);
  const leftGap = parseFloat(leftStyle.columnGap || leftStyle.gap || "0");

  let fixedWidth = 0;

  for (const el of leftChildren) {
    if (el === otherButtonsWrapRef.value) break;
    fixedWidth += getElementWidth(el);
    // Add gap for every preceding item
    fixedWidth += leftGap;
  }

  // Note: fixedWidth now includes the gap AFTER the last fixed item (before otherButtonsWrap) depending on how we count.
  // Actually, leftChildren iteration:
  // Item 1, Gap, Item 2, Gap, Wrapper...
  // So yes, we added gap for each item processed, which acts as the gap after it.

  const rightWidth = getElementWidth(rightRef.value);

  // Available = total - padding - middle_gap - fixed_left - right
  // We should be careful.
  // Total Bar Content Box = barWidth - paddingX (if clientWidth includes padding? clientWidth = content + padding, so we subtract padding)
  // clientWidth is inner width (content + padding). So we just need to subtract padding?
  // No, clientWidth INCLUDES padding. So we subtract padding to get Content Box?
  // Wait, clientWidth = width + padding.
  // If we want space available for children, it's just clientWidth - padding? No.
  // The children take up space inside.

  // Let's use simple math:
  // Total space occupied by rigid items = PaddingX + FixedLeft(width+gaps) + Right(width) + GapBetweenLeftRight.
  // Available for Wrapper = ClientWidth - (PaddingX - wait, clientWidth includes padding)
  // Use offsetWidth for outer, or just trust clientWidth is the paintable area.

  // Correct logic:
  // Visible Width = barRef.value.clientWidth (includes padding)
  // - PaddingLeft - PaddingRight (actual usable space)
  // - RightWidth
  // - BarGap (gap between left and right)
  // - FixedLeftWidth (buttons + their gaps)

  return barWidth - paddingX - barGap - rightWidth - fixedWidth;
}

function getElementWidth(el: HTMLElement) {
  const style = getComputedStyle(el);
  return (
    el.offsetWidth +
    parseInt(style.marginLeft || "0") +
    parseInt(style.marginRight || "0")
  );
}

function calcSliceIndex() {
  if (!otherButtonsWrapRef.value) return -1;

  const items = Array.from(otherButtonsWrapRef.value.children).filter(
    (item) =>
      item.nodeName !== "#comment" &&
      (item.nodeName !== "#text" || item.nodeValue)
  ) as HTMLElement[];

  const availableWidth = calcAvailableWidth();

  // Get gap of the wrapper
  const wrapStyle = getComputedStyle(otherButtonsWrapRef.value);
  const gap = parseFloat(wrapStyle.columnGap || wrapStyle.gap || "0") || 0;

  let used = 0;
  let slice = 0;

  items.forEach((el, index) => {
    const w = getElementWidth(el);
    // Add gap if not first item
    const gapNeeded = index > 0 ? gap : 0;

    used += w + gapNeeded;

    // Check if we fit...
    // We also need to see if we need the 'more' button.
    // If it's the last item, we don't need 'more' gap.

    // But 'more' button will also need a gap before it!
    const moreWidthWithGap = moreItemWidth + gap;

    if (used <= availableWidth - moreWidthWithGap) {
      slice = index + 1;
    } else if (index === items.length - 1 && used <= availableWidth) {
      // Special case: If it's the very last item and it fits exactly (without More button)
      slice = index + 1;
    }
  });

  return slice === items.length ? -1 : slice;
}

let isFirstTimeRender = true;

const update = () => {
  // Update moreItemWidth if visible
  if (moreBtnRef.value) {
    moreItemWidth = getElementWidth(moreBtnRef.value) || 64;
  }

  const currentCalc = calcSliceIndex();

  if (sliceIndex.value === currentCalc) return;

  sliceIndex.value = -1;
  nextTick(() => {
    sliceIndex.value = calcSliceIndex();
  });
};

const debounce = (fn: () => void, wait = 33.34) => {
  let timer: ReturnType<typeof setTimeout> | null;
  return () => {
    if (timer) clearTimeout(timer);
    timer = setTimeout(() => {
      fn();
    }, wait);
  };
};

function handleResize() {
  const callback = update;
  isFirstTimeRender ? callback() : debounce(callback)();
  isFirstTimeRender = false;
}

useResizeObserver(barRef, handleResize);

onMounted(() => {
  handleResize();
});

const visibleButtons = computed(() => {
  if (sliceIndex.value === -1) return otherButtons.value;
  return otherButtons.value.slice(0, sliceIndex.value);
});

const moreButtons = computed(() => {
  if (sliceIndex.value === -1) return [];
  return otherButtons.value.slice(sliceIndex.value);
});

function hideOtherButtons() {
  otherButtons.value = [];
}

function showOtherButtons() {
  otherButtons.value = [
    "Download",
    "Share",
    "Delete",
    "Add to",
    "Move to",
    "Rename",
    "Copy",
    "Detail",
  ];
}
</script>

<template>
  <div>
    <div
      ref="barRef"
      class="h-[80px] bg-amber-200 w-full flex justify-between gap-[10px] px-2"
    >
      <div ref="leftRef" class="flex gap-2 items-center min-w-0">
        <div
          class="btn shrink-0 py-2 px-3 bg-fuchsia-400 rounded-2xl text-white font-semibold"
        >
          {{ firstButton.label }}
        </div>
        <div
          v-for="alwaysBtn in alwaysButtons"
          class="shrink-0 btn py-2 px-3 bg-emerald-400 rounded-xl text-white font-semibold"
        >
          {{ alwaysBtn.label }}
        </div>
        <div ref="otherButtonsWrapRef" class="flex min-w-0">
          <button
            v-for="(btn, index) in visibleButtons"
            :class="[
              { 'rounded-l-xl': index === 0 },
              {
                'rounded-r-xl':
                  index === visibleButtons.length - 1 && !moreButtons.length,
              },
            ]"
            class="btn py-2 px-3 bg-orange-400 text-white font-semibold"
          >
            {{ btn }}
          </button>

          <div v-if="moreButtons.length" class="relative" ref="moreMenuRef">
            <button
              ref="moreBtnRef"
              @click="showMoreMenu = !showMoreMenu"
              :class="{ 'rounded-l-xl': !visibleButtons.length }"
              class="btn py-2 px-3 rounded-r-xl bg-orange-400 text-white font-semibold"
            >
              More
            </button>

            <!-- Dropdown Menu -->
            <div
              v-if="showMoreMenu"
              class="absolute top-full right-0 mt-2 bg-white shadow-xl rounded-xl p-2 flex flex-col gap-1 min-w-[120px]"
            >
              <button
                v-for="btn in moreButtons"
                class="btn py-2 px-3 rounded-lg bg-orange-100 text-orange-800 font-semibold hover:bg-orange-200 text-left"
              >
                {{ btn }}
              </button>
            </div>
          </div>
        </div>
      </div>
      <div ref="rightRef" class="shrink-0 flex gap-[10px] items-center">
        <template v-for="menu in rightMenus">
          <div class="btn py-2 px-3 bg-blue-500 rounded-xl">
            {{ menu.label }}
          </div>
        </template>
      </div>
    </div>
    <button
      class="py-3 px-3 border-2 border-red-500 rounded-xl cursor-pointer"
      @click="hideOtherButtons"
      v-if="otherButtons.length"
    >
      hidden other buttons
    </button>
    <button
      class="py-3 px-3 border-2 border-green-500 cursor-pointer"
      @click="showOtherButtons"
      v-else
    >
      display other buttons
    </button>
  </div>
</template>

<style scoped>
.btn {
  white-space: nowrap;
}
</style>
