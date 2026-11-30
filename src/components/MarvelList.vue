<template>
  <div class="row col-5">
    <!-- desktop -->
    <div class="row" v-if="$q.platform.is.desktop">
      <q-card
        v-for="link in marvelList"
        :key="link.title"
        v-bind="link"
        class="my-card q-mt-xl"
        style="
          background: radial-gradient(circle, #35a2ff 0%, #014a88 100%);
          margin-left: 30px;
          width: 340px;
          height: 650px;
        "
      >
        <img :src="link.image" style="width: 100%; height: 60%" />

        <q-card-section>
          <q-rating v-model="stars" :max="5" size="32px" />
          <div class="text-h6">{{ link.title }}</div>
          <div class="text-subtitle2">{{ link.caption }}</div>
        </q-card-section>

        <q-card-section class="q-pt-xs">
          <q-btn
            class="q-mt-xl q-ml-xl"
            icon="visibility"
            rounded
            label="Watch"
            @click="
              goMarvel(
                link.title,
                link.link,
                link.caption,
                link.movieLink,
                link.mobileLink
              )
            "
            style="background: #2f847c; margin-left: 28%"
          />
        </q-card-section>
      </q-card>
    </div>
    <!-- end -->
    <!-- mobile -->
    <div class="row" v-if="$q.platform.is.android">
      <q-card
        v-for="link in marvelList"
        :key="link.title"
        v-bind="link"
        class="my-card q-mt-lg"
        style="
          background: radial-gradient(circle, #35a2ff 0%, #014a88 100%);
          margin-left: auto;
          margin-right: auto;
          width: 150px;
          height: 400px;
        "
      >
        <img :src="link.image" style="width: 100%; height: 60%" />
        <q-card-section>
          <q-rating v-model="stars" :max="5" size="10px" />
          <div style="font-size: 10px">{{ link.title }}</div>
          <div style="font-size: 10px">{{ link.caption }}</div>
        </q-card-section>
        <q-card-section class="q-pt-xs text-center flow-center">
          <q-btn
            icon="visibility"
            rounded
            label="Watch"
            @click="
              goMarvel(
                link.title,
                link.link,
                link.caption,
                link.movieLink,
                link.mobileLink
              )
            "
            style="background: #2f847c; font-size: 8px"
          />
        </q-card-section>
      </q-card>
    </div>
    <!-- end -->
    <!-- ios -->
    <!-- <div class="row" v-if="$q.platform.is.ios">
      <q-card
        v-for="link in marvelList"
        :key="link.title"
        v-bind="link"
        class="my-card q-mt-xl"
        style="
          background: radial-gradient(circle, #35a2ff 0%, #014a88 100%);
          margin-left: auto;
          margin-right: auto;
          width: 150px;
          height: 400px;
        "
      >
        <img :src="link.image" style="width: 100%; height: 60%" />
        <q-card-section>
          <q-rating v-model="stars" :max="5" size="10px" />
          <div style="font-size: 10px">{{ link.title }}</div>
          <div style="font-size: 10px">{{ link.caption }}</div>
        </q-card-section>
        <q-card-section class="q-pt-xs text-center flow-center">
          <q-btn
            icon="visibility"
            rounded
            label="Watch"
            @click="
              goMarvel(
                link.title,
                link.link,
                link.caption,
                link.movieLink,
                link.mobileLink
              )
            "
            style="background: #2f847c; font-size: 8px"
          />
        </q-card-section>
      </q-card>
    </div> -->
    <!-- end -->
  </div>
  <!-- desktop -->
  <q-dialog v-model="marvelView" v-if="$q.platform.is.desktop">
    <q-card class="my-card" style="width: 50%; max-width: 80vw; height: 100%">
      <iframe
        width="100%"
        height="500"
        :src="marvelList.movieLink"
        frameborder="10"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
        allowfullscreen
      ></iframe>

      <q-card-section class="q-mt-lg">
        <div class="column no-wrap">
          <q-rating v-model="stars" :max="5" size="32px" />
          <div class="col text-h3 ellipsis">{{ marvelList.title }}</div>
          <div class="col-auto text-h5-grey text-caption q-pt-md no-wrap">
            {{ marvelList.link }}
          </div>
          <div class="col-auto text-h2-grey q-pt-md no-wrap">Description:</div>
          <div class="col-auto text-h2-grey q-pt-md no-wrap">
            Watch Marvel movies in Full HD.
          </div>
          <div class="text-center flex-center q-mb-xl">
            <q-btn
              class="q-mt-xl"
              label="Full movie Here"
              :href="marvelList.caption"
              style="background: #2f847c; width: 100%"
            />
            <!-- {{ marvelList.movieLink }} -->
          </div>
        </div>
      </q-card-section>

      <q-separator />
    </q-card>
  </q-dialog>
  <!-- end -->
  <!-- android -->
  <q-dialog v-model="marvelView" v-if="$q.platform.is.android">
    <q-card class="my-card" style="width: 100%; max-width: 80vw; height: 75%">
      <iframe
        width="100%"
        height="50%"
        :src="marvelList.movieLink"
        frameborder="10"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
        allowfullscreen
      ></iframe>

      <q-card-section>
        <div class="column no-wrap">
          <div class="col text-h7 ellipsis">{{ marvelList.title }}</div>
          <div class="col-auto text-h10-grey text-caption q-pt-md no-wrap">
            {{ marvelList.link }}
          </div>
          <div class="col-auto text-h10-grey q-pt-md no-wrap">Description:</div>
          <div class="col-auto text-h11-grey q-pt-md no-wrap">
            Watch Marvel movies in Full HD.
          </div>
          <div class="text-center flex-center">
            <q-btn
              class="q-mt-lg"
              label="Full movie Here"
              :href="marvelList.mobileLink"
              style="background: #2f847c; width: 100%; font-size: 12px"
            />
            <!-- {{ marvelList.movieLink }} -->
          </div>
        </div>
      </q-card-section>

      <q-separator />
    </q-card>
  </q-dialog>
  <!-- end -->
  <!-- ios -->
  <!-- <q-dialog v-model="marvelView" v-if="$q.platform.is.ios">
    <q-card class="my-card" style="width: 100%; max-width: 80vw; height: 75%">
      <iframe
        width="100%"
        height="50%"
        :src="marvelList.movieLink"
        frameborder="10"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
        allowfullscreen
      ></iframe>

      <q-card-section>
        <div class="column no-wrap">
          <div class="col text-h7 ellipsis">{{ marvelList.title }}</div>
          <div class="col-auto text-h10-grey text-caption q-pt-md no-wrap">
            {{ marvelList.link }}
          </div>
          <div class="col-auto text-h10-grey q-pt-md no-wrap">Description:</div>
          <div class="col-auto text-h11-grey q-pt-md no-wrap">
            Watch Marvel movies in Full HD.
          </div>
          <div class="text-center flex-center q-mb-xl">
            <q-btn
              class="q-mt-xl"
              label="Full movie Here"
              :href="marvelList.caption"
              style="background: #2f847c; width: 100%"
            />

          </div>
        </div>
      </q-card-section>

      <q-separator />
    </q-card>
  </q-dialog> -->
  <!-- end -->
</template>
<script>
import { defineComponent, ref } from "vue";

export default defineComponent({
  name: "MarvelList",
  props: {
    title: {
      type: String,
      required: true,
    },

    caption: {
      type: String,
      default: "",
    },

    link: {
      type: String,
      default: "#",
    },

    image: {
      type: String,
      default: "",
    },
    movieLink: {
      type: String,
      default: "#",
    },
    mobileLink: {
      type: String,
      default: "#",
    },
  },

  setup() {
    const marvelView = ref(false);
    const marvelList = ref([
      {
        title: "Iron Man",
        caption: "2008 ‧ Action/Adventure ‧ 2h 6m",
        image:
          "https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSzFXKSHWb3-5LAMWLxGAB5HzqsefGX4eYINaSHLd9JDNRu-LiM",
        link: "https://fmovies.to/movie/iron-man-3rw89/1-full",
        movieLink: "https://www.youtube.com/embed/KAE5ymVLmZg",
        mobileLink: "https://fmovies.co/film/iron-man-1710?play=1",
      },
      {
        title: "Incredible Hulk",
        caption: "2003 ‧ Action/Sci-fi ‧ 2h 18m",
        image:
          "https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcQRLzaRn7-5SjO1FtMv-lNClx3E-zwsPjnvRgR2yLBg4rru7Ejf",
        link: "https://fmovies.to/movie/hulk-2xl0/1-full",
        movieLink: "https://www.youtube.com/embed/2ErnLuJKQA4",
        mobileLink: "https://fmovies.co/film/the-incredible-hulk-3342?play=1",
      },
      {
        title: "Iron Man 2",
        caption: "2010 ‧ Action/Adventure ‧ 2h 5m",
        image:
          "https://cdn.hmv.com/r/w-640/hmv/files/4c/4c0df4e9-4883-44c0-bfd7-5c9135381a9f.jpg",
        link: "https://fmovies.to/movie/iron-man-2-ljz/1-full",
        movieLink: "https://www.youtube.com/embed/wKtcmiifycU",
        mobileLink: "https://fmovies.co/film/iron-man-2-1711?play=1",
      },
      {
        title: "Thor",
        caption: "2011 ‧ Action/Fantasy ‧ 1h 54m",
        image:
          "https://m.media-amazon.com/images/I/91P1wWqX63L._AC_SL1500_.jpg",
        link: "https://fmovies.to/movie/thor-42xo/1-full",
        movieLink: "https://www.youtube.com/embed/JOddp-nlNvQ",
        mobileLink: "https://fmovies.co/film/thor-3351?play=1",
      },
      {
        title: "Captain America:The First Avenger",
        caption: "2011 ‧ Action/Adventure ‧ 2h 4m",
        image: "https://images2.vudu.com/poster2/195891-338",
        link: "https://fmovies.to/movie/captain-america-the-first-avenger-3p12/1-full",
        movieLink: "https://www.youtube.com/embed/JerVrbLldXw",
        mobileLink:
          "https://fmovies.co/film/captain-america-the-first-avenger-3352?play=1",
      },
      {
        title: "The Avengers",
        caption: "2012 ‧ Adventure/Action ‧ 2h 23m",
        image:
          "https://cps-static.rovicorp.com/2/Open/iN_DEMAND/Program/26652161/_derived_jpg_q90_310x470_m0/The_Avengers_pa1_6_1594107165090_0.jpg",
        link: "https://fmovies.to/movie/the-avengers-68y7/1-full",
        movieLink: "https://www.youtube.com/embed/eOrNdBpGMv8",
        mobileLink: "",
      },
      //start
      {
        title: "Iron Man 3",
        caption: "2013 ‧ Action/Adventure ‧ 2h 10m",
        image: "https://m.media-amazon.com/images/I/81e16RJVXIL._SY606_.jpg",
        link: "https://fmovies.to/movie/iron-man-3-885o/1-full",
        movieLink: "https://www.youtube.com/embed/Ke1Y3P9D0Bc",
        mobileLink: "https://fmovies.co/film/the-avengers-1717?play=1",
      },
      {
        title: "Thor: The Dark World",
        caption: "2013 ‧ Action/Adventure ‧ 1h 52m",
        image:
          "https://app.whattowatch.com/wtw/rimages/Production/Movie/3/1/3/2/7/poster-Production-Movie-31327-540x810.jpg",
        link: "https://fmovies.to/movie/thor-the-dark-world-k6rw/1-full",
        movieLink: "https://www.youtube.com/embed/npvJ9FTgZbM",
        mobileLink: "https://fmovies.co/film/thor-the-dark-world-1843?play=1",
      },
      {
        title: "Captain America: The Winter Soldier",
        caption: "2014 ‧ Action/Adventure ‧ 2h 16m",
        image: "https://m.media-amazon.com/images/I/71FXNj0ER5L._AC_SY679_.jpg",
        link: "https://fmovies.to/movie/captain-america-the-winter-soldier-l59n/1-full",
        movieLink: "https://www.youtube.com/embed/tbayiPxkUMM",
        mobileLink:
          "https://fmovies.co/film/captain-america-the-winter-soldier-1632?play=1",
      },
      {
        title: "Guardians of the Galaxy",
        caption: "2014 ‧ Action/Sci-fi ‧ 2h 2m",
        image:
          "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRmjqEAJ4yWbMsiJOxCxGQm6JBEWEmAj8Sl_x7jNIhzJO2fpLip",
        link: "https://fmovies.to/movie/guardians-of-the-galaxy-m5wz/1-full",
        movieLink: "https://www.youtube.com/embed/d96cjJhvlMA",
        mobileLink:
          "https://fmovies.co/film/guardians-of-the-galaxy-1608?play=1",
      },
      {
        title: "Avengers: Age of Ultron",
        caption: "2015 ‧ Action/Adventure ‧ 2h 21m",
        image: "https://miro.medium.com/max/1024/1*xvU7rLO4sGBe-3TQxb-Vzw.jpeg",
        link: "https://fmovies.to/movie/avengers-age-of-ultron-v4l4/1-full",
        movieLink: "https://www.youtube.com/embed/tmeOjFno6Do",
        mobileLink:
          "https://fmovies.co/film/avengers-age-of-ultron-4632?play=1",
      },
      {
        title: "Ant-Man",
        caption: "2015 ‧ Action/Adventure ‧ 1h 58m",
        image: "https://static.tvtropes.org/pmwiki/pub/images/ant_man_9.jpg",
        link: "https://fmovies.to/movie/ant-man-q96n/1-full",
        movieLink: "https://www.youtube.com/embed/pWdKf3MneyI",
        mobileLink: "https://fmovies.co/film/ant-man-4408?play=1",
      },
      {
        title: "Captain America: Civil War",
        caption: "2016 ‧ Action/Adventure ‧ 2h 28m",
        image:
          "https://cailloupettismoviereviews.com/wp-content/uploads/2016/05/rAGiXaUfPzY7CDEyNKUofk3Kw2e.jpg",
        link: "https://fmovies.to/movie/captain-america-civil-war-8qpv/1-full",
        movieLink: "https://www.youtube.com/embed/FkTybqcX-Yo",
        mobileLink:
          "https://fmovies.co/film/captain-america-civil-war-latino-audio-11797?play=1",
      },
      {
        title: "Doctor Strange",
        caption: "2016 ‧ Action/Adventure ‧ 1h 55m",
        image:
          "https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcS3hk4Xa0H5jesVMHVoN5T8ryQVYhJ_u1qpya0-bLtXtGefCbnx",
        link: "https://fmovies.to/movie/doctor-strange-zlqw2/1-full",
        movieLink: "https://www.youtube.com/embed/h7gvFravm4A",
        mobileLink: "https://fmovies.co/film/doctor-strange-17530?play=1",
      },
      {
        title: "Guardians of the Galaxy Vol. 2",
        caption: "2017 ‧ Sci-fi/Action ‧ 2h 17m",
        image:
          "https://heartfullofbooks.files.wordpress.com/2017/04/portrait_incredible.jpg",
        link: "https://fmovies.to/movie/guardians-of-the-galaxy-vol-2-prvqj/1-full",
        movieLink: "https://www.youtube.com/embed/dW1BIid8Osg",
        mobileLink:
          "https://fmovies.co/film/guardians-of-the-galaxy-vol-2-20525?play=1",
      },
      {
        title: "Spider-Man: Homecoming",
        caption: "2017 ‧ Action/Adventure ‧ 2h 13m",
        image:
          "https://upload.wikimedia.org/wikipedia/en/f/f9/Spider-Man_Homecoming_poster.jpg",
        link: "https://fmovies.to/movie/spider-man-homecoming-520k0/1-full",
        movieLink: "https://www.youtube.com/embed/rk-dF1lIbIg",
        mobileLink:
          "https://fmovies.co/film/spider-man-homecoming-21248?play=1",
      },
      {
        title: "Thor: Ragnarok",
        caption: "2017 ‧ Action/Sci-fi ‧ 2h 10m",
        image:
          "https://m.media-amazon.com/images/M/MV5BMjMyNDkzMzI1OF5BMl5BanBnXkFtZTgwODcxODg5MjI@._V1_.jpg",
        link: "https://fmovies.to/movie/thor-ragnarok-qk7w5/1-full",
        movieLink: "https://www.youtube.com/embed/ue80QwXMRHg",
        mobileLink: "https://fmovies.co/film/thor-ragnarok-22466?play=1",
      },
      {
        title: "Black Panther",
        caption: "2018 ‧ Action/Adventure ‧ 2h 15m",
        image: "https://m.media-amazon.com/images/I/61a03Zq9oRL._AC_.jpg",
        link: "https://fmovies.to/movie/black-panther-8npqn/1-full",
        movieLink: "https://www.youtube.com/embed/xjDjIWPwcPU",
        mobileLink: "https://fmovies.co/film/black-panther-23800?play=1",
      },
      {
        title: "Avengers: Infinity War",
        caption: "2018 ‧ Action/Adventure ‧ 2h 29m",
        image:
          "https://lumiere-a.akamaihd.net/v1/images/p_avengersinfinitywar_19871_cb171514.jpeg?region=0%2C0%2C540%2C810",
        link: "https://fmovies.to/movie/avengers-infinity-war-z12k2/1-full",
        movieLink: "https://www.youtube.com/embed/6ZfuNTqbHE8",
        mobileLink:
          "https://fmovies.co/film/avengers-infinity-war-24689?play=1",
      },
      {
        title: "Ant-Man and the Wasp",
        caption: "2018 ‧ Action/Adventure ‧ 1h 58m",
        image:
          "https://upload.wikimedia.org/wikipedia/en/2/2c/Ant-Man_and_the_Wasp_poster.jpg",
        link: "https://fmovies.to/movie/ant-man-and-the-wasp-37zl6/1-full",
        movieLink: "https://www.youtube.com/embed/8_rTIAOohas",
        mobileLink: "https://fmovies.co/film/ant-man-and-the-wasp-25534?play=1",
      },
      {
        title: "Captain Marvel",
        caption: "2019 ‧ Action/Sci-fi ‧ 2h 4m",
        image:
          "https://themoviespoiler.com/wp-content/uploads/2019/03/captain_marvel_ver18_xlg.jpg",
        link: "https://fmovies.to/movie/captain-marvel-v56r7/1-full",
        movieLink: "https://www.youtube.com/embed/Z1BCujX3pw8",
        mobileLink: "https://fmovies.co/film/captain-marvel-28165?play=1",
      },
      {
        title: "Avengers: Endgame",
        caption: "2019 ‧ Action/Sci-fi ‧ 3h 2m",
        image:
          "https://upload.wikimedia.org/wikipedia/en/0/0d/Avengers_Endgame_poster.jpg",
        link: "https://fmovies.to/movie/avengers-endgame-xjm5v/1-fullhd",
        movieLink: "https://www.youtube.com/embed/TcMBFSGVi1c",
        mobileLink: "https://fmovies.co/film/avengers-endgame-28501?play=1",
      },
      {
        title: "Spider-Man: Far from Home",
        caption: "2019 ‧ Action/Sci-fi ‧ 2h 10m",
        image:
          "https://upload.wikimedia.org/wikipedia/en/b/bd/Spider-Man_Far_From_Home_poster.jpg",
        link: "https://fmovies.to/movie/spider-man-far-from-home-lrpv3/1-full",
        movieLink: "https://www.youtube.com/embed/Nt9L1jCKGnE",
        mobileLink:
          "https://fmovies.co/film/spider-man-far-from-home-28904?play=1",
      },
      {
        title: "WandaVision",
        caption: "2021 ‧ Sitcom ‧ 1 season",
        image: "https://flxt.tmsimg.com/assets/p19091640_b_v10_aa.jpg",
        link: "https://fmovies.to/series/wandavision-3poyy/1-1",
        movieLink: "https://www.youtube.com/embed/sj9J2ecsSpo",
        mobileLink: "https://fmovies.co/film/WandaVision-1-101990?play=8",
      },
      {
        title: "The Falcon and the Winter Soldier",
        caption: "2021 ‧ Superhero ‧ 1 season",
        image:
          "https://m.media-amazon.com/images/M/MV5BODNiODVmYjItM2MyMC00ZWQyLTgyMGYtNzJjMmVmZTY2OTJjXkEyXkFqcGdeQXVyNzk3NDUzNTc@._V1_.jpg",
        link: "https://fmovies.to/series/the-falcon-and-the-winter-soldier-npy9j/1-1",
        movieLink: "https://www.youtube.com/embed/IWBsDaFWyTE",
        mobileLink:
          "https://fmovies.co/film/The-Falcon-Winter-Soldier-1-12101099?play=3",
      },
      {
        title: "Black Widow",
        caption: "2021 ‧ Action/Adventure ‧ 2h 13m",
        image:
          "https://m.media-amazon.com/images/M/MV5BNjRmNDI5MjMtMmFhZi00YzcwLWI4ZGItMGI2MjI0N2Q3YmIwXkEyXkFqcGdeQXVyMTkxNjUyNQ@@._V1_FMjpg_UX1000_.jpg",
        link: "https://fmovies.to/movie/black-widow-9jl3q/1-full",
        movieLink: "https://www.youtube.com/embed/ybji16u608U",
        mobileLink: "https://fmovies.co/film/black-widow-1622988647?play=1",
      },
      {
        title: "Loki",
        caption: "2021 ‧ Superhero ‧ 1 season",
        image:
          "https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcTFCumqCVMfau0D5190VoNjQnaibQoc-ksyHQhYA5uiboLYCglm",
        link: "https://fmovies.to/series/loki-qn535/1-1",
        movieLink: "https://www.youtube.com/embed/nW948Va-l10",
        mobileLink: "https://fmovies.co/film/loki-season-1-1622988489?play=6",
      },
      {
        title: "Shang-Chi and the Legend of the Ten Rings",
        caption: "2021 ‧ Action/Fantasy ‧ 2h 12m",
        image:
          "https://m.media-amazon.com/images/M/MV5BNTliYjlkNDQtMjFlNS00NjgzLWFmMWEtYmM2Mzc2Zjg3ZjEyXkEyXkFqcGdeQXVyMTkxNjUyNQ@@._V1_FMjpg_UX1000_.jpg",
        link: "https://fmovies.to/movie/shang-chi-and-the-legend-of-the-ten-rings-0mrp7/1-full",
        movieLink: "https://www.youtube.com/embed/8YjFbMbfXaQ",
        mobileLink:
          "https://fmovies.co/film/shang-chi-and-the-legend-of-the-ten-rings-1627222843?play=1",
      },
      {
        title: "What If...?",
        caption: "2021 ‧ Superhero ‧ 1 season",
        image:
          "https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcR8CQJ-pvH6I1p0dmo34GppCQ-GAa4Z665fDc3iRjk5DSsXgJCE",
        link: "https://fmovies.to/series/what-if-60lnz/1-9",
        movieLink: "https://www.youtube.com/embed/x9D0uUKJ5KI",
        mobileLink:
          "https://fmovies.co/film/what-if-season-1-1630851147?play=9",
      },
      {
        title: "Eternals",
        caption: "2021 ‧ Action/Fantasy ‧ 2h 37m",
        image:
          "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT6hJ9jLuqt5UbMMHsysVwwW204LZ9BXz8od3Po_qU0dyjKRJ0u",
        link: "https://fmovies.to/movie/eternals-5wwrq/1-full",
        movieLink: "https://www.youtube.com/embed/x_me3xsvDgk",
        mobileLink: "https://fmovies.co/film/eternals-1630851882?play=1",
      },
      {
        title: "Spider-Man: No Way Home",
        caption: "2021 ‧ Action/Adventure ‧ 2h 28m",
        image:
          "https://m.media-amazon.com/images/M/MV5BZWMyYzFjYTYtNTRjYi00OGExLWE2YzgtOGRmYjAxZTU3NzBiXkEyXkFqcGdeQXVyMzQ0MzA0NTM@._V1_FMjpg_UX1000_.jpg",
        link: "https://fmovies.to/movie/spider-man-no-way-home-9j1m0/1-full",
        movieLink: "https://www.youtube.com/embed/JfVOs4VSpmA",
        mobileLink:
          "https://fmovies.co/film/spider-man-no-way-home-1630852328?play=1",
      },
      {
        title: "Morbius",
        caption: "2022 ‧ Action/Fantasy ‧ 1h 48m",
        image:
          "https://m.media-amazon.com/images/M/MV5BOTZjYWJmMTItZTA0NC00MTc4LWJlZGEtZWNlN2RiMzc3NTM1XkEyXkFqcGdeQXVyODk4OTc3MTY@._V1_.jpg",
        link: "https://fmovies.to/movie/morbius-olvky/1-full",
        movieLink: "https://www.youtube.com/embed/oZ6iiRrz1SY",
        mobileLink: "https://fmovies.co/film/morbius-1630853164?play=1",
      },
      {
        title: "Hawkeye",
        caption: "2021 ‧ Action fiction ‧ 1 season",
        image:
          "https://encrypted-tbn2.gstatic.com/images?q=tbn:ANd9GcTFTrRPv8tjdm2BiWQNWjuyKmc9nvRJWJnAqjwfEM5Ms-IQPHBC",
        link: "https://fmovies.to/series/hawkeye-700ly/1-1",
        movieLink: "https://www.youtube.com/embed/5VYb3B1ETlk",
        mobileLink:
          "https://fmovies.co/film/hawkeye-season-1-1630852095?play=6",
      },
      {
        title: "Moon Knight",
        caption: "2022 ‧ Action fiction ‧ 1 season",
        image:
          "https://m.media-amazon.com/images/M/MV5BYTc5OWNhYjktMThlOS00ODUxLTgwNDQtZjdjYjkyM2IwZTZlXkEyXkFqcGdeQXVyNTA3MTU2MjE@._V1_.jpg",
        link: "https://fmovies.to/series/moon-knight-wq8pl/1-1",
        movieLink: "https://www.youtube.com/embed/x7Krla_UxRg",
        mobileLink:
          "https://fmovies.co/film/moon-knight-season-1-1630853137?play=6",
      },

      {
        title: "Doctor Strange in the Multiverse of Madness",
        caption: "2022 ‧ Action/Adventure ‧ 2h 6m",
        image:
          "https://m.media-amazon.com/images/M/MV5BNWM0ZGJlMzMtZmYwMi00NzI3LTgzMzMtNjMzNjliNDRmZmFlXkEyXkFqcGdeQXVyMTM1MTE1NDMx._V1_.jpg",
        link: "https://fmovies.to/movie/doctor-strange-in-the-multiverse-of-madness-20qjl/1-full",
        movieLink: "https://www.youtube.com/embed/aWzlQ2N6qqg",
        mobileLink:
          "https://fmovies.co/film/doctor-strange-in-the-multiverse-of-madness-1630853347?play=1",
      },
    ]);
    const goMarvel = (title, caption, link, movieLink, mobileLink) => {
      marvelList.value.title = title;
      marvelList.value.caption = caption;
      marvelList.value.link = link;
      marvelList.value.movieLink = movieLink;
      marvelList.value.mobileLink = mobileLink;
      marvelView.value = true;
    };
    return {
      marvelList,
      goMarvel,
      marvelView,
    };
  },
});
</script>
