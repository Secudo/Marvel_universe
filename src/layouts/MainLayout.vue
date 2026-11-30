<template>
  <q-layout view="lhh Lpr lFf" style="background: black; color: white">
    <!-- desktop -->
    <div v-if="$q.platform.is.desktop">
      <q-header elevated>
        <q-toolbar>
          <q-toolbar-title>
            <q-img
              src="http://i.imgur.com/zVKjblJ.png"
              style="width: 100%; height: 100%; margin-top: 20px"
            />
          </q-toolbar-title>
        </q-toolbar>
      </q-header>

      <q-page-container>
        <div style="background: black; color: white; padding-left: 30px">
          <div class="text-h4 q-mt-xl">All Marvel Movies In Order:</div>
        </div>
        <router-view />
      </q-page-container>
    </div>
    <!-- end -->
    <!-- andoird -->
    <div v-if="$q.platform.is.android">
      <q-header elevated>
        <q-toolbar>
          <q-toolbar-title>
            <q-img
              src="http://i.imgur.com/zVKjblJ.png"
              style="width: 100%; height: 50%; margin-top: 20px"
            />
          </q-toolbar-title>
        </q-toolbar>
      </q-header>

      <q-page-container>
        <div style="background: black; color: white">
          <div class="text-h6 q-mt-md q-ml-md">All Marvel Movies In Order:</div>
        </div>
        <router-view />
      </q-page-container>
    </div>
    <!-- end -->
    <!-- ios -->
    <div v-if="$q.platform.is.android">
      <q-header elevated>
        <q-toolbar>
          <q-toolbar-title>
            <q-img
              src="http://i.imgur.com/zVKjblJ.png"
              style="width: 100%; height: 50%; margin-top: 20px"
            />
          </q-toolbar-title>
        </q-toolbar>
      </q-header>

      <q-page-container>
        <div style="background: black; color: white">
          <div class="text-h6 q-mt-md q-ml-md">All Marvel Movies In Order:</div>
        </div>
        <router-view />
      </q-page-container>
    </div>
    <!-- end -->
  </q-layout>
</template>

<script>
import { defineComponent, ref } from "vue";

export default defineComponent({
  name: "MainLayout",

  components: {},

  setup() {},
});
</script>
