<template>
  <div v-if="$q.platform.is.desktop">
    <div class="flex" style="background: black; padding-bottom: 20px">
      <MarvelList />
    </div>
    <div style="background: black; color: white; padding-left: 30px">
      <h4>Upcoming Marvel Movies:</h4>
    </div>
    <div class="flex" style="background: black; padding-bottom: 100px">
      <UpcomingMarvelList />
    </div>
    <div class="text-h10 q-ml-lg" style="font-size: 12px; padding-bottom: 10px">
      Owned by: Mar Jen Rico Yarcia SY:2022-2023 @copyright
    </div>
  </div>
  <!-- android -->
  <div v-if="$q.platform.is.android">
    <div class="flex" style="background: black; padding-bottom: 20px">
      <MarvelList />
    </div>
    <div style="background: black; color: white">
      <div class="text-h6 q-mt-md q-ml-md">Upcoming Marvel Movies:</div>
    </div>
    <div class="flex" style="background: black; padding-bottom: 100px">
      <UpcomingMarvelList />
    </div>
    <div class="text-h10 q-ml-lg" style="font-size: 12px; padding-bottom: 50px">
      Owned by: Mar Jen Rico Yarcia SY:2022-2023 @copyright
    </div>
  </div>
  <!-- end -->
  <!-- ios -->
  <!-- <div v-if="$q.platform.is.ios">
    <div class="flex" style="background: black; padding-bottom: 20px">
      <MarvelList />
    </div>
    <div style="background: black; color: white">
      <div class="text-h6 q-mt-md q-ml-md">Upcoming Marvel Movies:</div>
    </div>
    <div class="flex" style="background: black; padding-bottom: 100px">
      <UpcomingMarvelList />
    </div>
    <div class="text-h10 q-ml-lg" style="font-size: 12px; padding-bottom: 50px">
      Owned by: Mar Jen Rico Yarcia SY:2022-2023 @copyright
    </div>
  </div> -->
  <!-- end -->
</template>

<script>
import { defineComponent, ref } from "vue";
import MarvelList from "src/components/MarvelList.vue";
import UpcomingMarvelList from "src/components/UpcomingMarvelList.vue";

export default defineComponent({
  name: "IndexPage",
  components: { MarvelList, UpcomingMarvelList },

  setup() {
    return {};
  },
});
</script>
