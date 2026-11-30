<template>
  <div class="row col-5">
    <!-- desktop -->
    <div class="row" v-if="$q.platform.is.desktop">
      <q-card
        v-for="link in upcomingList"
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
            label="Watch Here"
            style="background: #2f847c; margin-left: 28%"
            @click="
              goMarvel(link.title, link.links, link.caption, link.description)
            "
          />
          <!-- :href="link" -->
        </q-card-section>
      </q-card>
    </div>
    <!-- end -->
    <!-- mobile -->
    <div class="row" v-if="$q.platform.is.android">
      <q-card
        v-for="link in upcomingList"
        :key="link.title"
        v-bind="link"
        class="my-card q-mt-md"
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
              goMarvel(link.title, link.links, link.caption, link.description)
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
        v-for="link in upcomingList"
        :key="link.title"
        v-bind="link"
        class="my-card q-mt-md"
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
              goMarvel(link.title, link.links, link.caption, link.description)
            "
            style="background: #2f847c; font-size: 8px"
          />
        </q-card-section>
      </q-card>
    </div> -->
    <!-- end -->
  </div>
  <!-- desktop -->
  <q-dialog v-model="marvelView" full-height v-if="$q.platform.is.desktop">
    <q-card
      class="my-card"
      style="width: 50%; max-width: 80vw; height: 600px; max-height: 100vh"
    >
      <iframe
        width="100%"
        height="500"
        :src="upcomingList.caption"
        frameborder="10"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
        allowfullscreen
      ></iframe>

      <q-card-section class="q-mt-lg">
        <div class="column no-wrap">
          <div class="col text-h3 ellipsis">{{ upcomingList.title }}</div>
          <div class="col-auto text-h5-grey text-caption q-pt-md no-wrap">
            {{ upcomingList.links }}
          </div>
          <div class="col-auto text-h2-grey q-pt-md no-wrap">Description:</div>
          <div class="col-auto text-h3-grey q-pt-md no-wrap">
            {{ upcomingList.description }}
          </div>
        </div>
      </q-card-section>

      <q-separator />
    </q-card>
  </q-dialog>
  <!-- end -->

  <!-- mobile -->
  <q-dialog v-model="marvelView" v-if="$q.platform.is.android">
    <q-card class="my-card" style="width: 100%; max-width: 80vw; height: 75%">
      <iframe
        width="100%"
        height="50%"
        :src="upcomingList.caption"
        frameborder="10"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
        allowfullscreen
      ></iframe>

      <q-card-section class="">
        <div class="column no-wrap">
          <div class="col text-h7 ellipsis q-mt-xs">
            {{ upcomingList.title }}
          </div>
          <div class="col-auto text-h10-grey text-caption q-pt-md no-wrap">
            {{ upcomingList.links }}
          </div>
          <div class="col-auto text-h10-grey q-pt-md no-wrap">Description:</div>
          <div class="col-auto text-h11-grey q-pt-md no-wrap">
            {{ upcomingList.description }}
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
        :src="upcomingList.caption"
        frameborder="10"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
        allowfullscreen
      ></iframe>

      <q-card-section class="">
        <div class="column no-wrap">
          <div class="col text-h7 ellipsis q-mt-xs">
            {{ upcomingList.title }}
          </div>
          <div class="col-auto text-h10-grey text-caption q-pt-md no-wrap">
            {{ upcomingList.links }}
          </div>
          <div class="col-auto text-h10-grey q-pt-md no-wrap">Description:</div>
          <div class="col-auto text-h11-grey q-pt-md no-wrap">
            {{ upcomingList.description }}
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
    description: {
      type: String,
      default: "",
    },
  },
  setup() {
    const marvelView = ref(false);
    const upcomingList = ref([
      {
        title: "Thor: Love and Thunder",
        caption: "2022 ‧ Action/Fantasy ‧ 2h 13m",
        image:
          "https://m.media-amazon.com/images/M/MV5BYmMxZWRiMTgtZjM0Ny00NDQxLWIxYWQtZDdlNDNkOTEzYTdlXkEyXkFqcGdeQXVyMTkxNjUyNQ@@._V1_.jpg",
        links: "https://www.youtube.com/embed/Go8nTmfrQd8",
        description:
          "Premise. Following the events of Avengers: Endgame (2019), Thor attempts to find inner peace, but must return to action and recruit Valkyrie, Korg, and Jane Foster—who has become the Mighty Thor—to stop Gorr the God Butcher from eliminating all gods.",
      },
      {
        title: "Black Panther: Wakanda Forever",
        caption: "2022 ‧ Action/Adventure",
        image:
          "https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcRK2ckFnhSVPxHxFfCLl345EqPNM_4l0ehTOB3IN-qRlmCAk_ZX",
        links: "https://www.youtube.com/embed/43ydk0lgDc8",
        description:
          "Black Panther: Wakanda Forever is an upcoming American superhero film based on the Marvel Comics character Black Panther. Produced by Marvel Studios and distributed by Walt Disney Studios Motion Pictures, it is intended to be the sequel to Black Panther and the 30th film in the Marvel Cinematic Universe.",
      },
      {
        title: "Ms. Marvel",
        caption: "2022 ‧ Superhero ‧ 1 season",
        image:
          "https://m.media-amazon.com/images/M/MV5BYmRiMjZhOWItMDQwMi00ZmM1LTg3YzctODZhMzc3Nzk1NjU5XkEyXkFqcGdeQXVyMTM1MTE1NDMx._V1_.jpg",
        links: "https://www.youtube.com/embed/m9EX0f6V11Y",
        description:
          "Kamala is a superhero fan with an imagination, particularly when it comes to Captain Marvel; Kamala feels like she doesn't fit in at school and sometimes even at home, that is until she gets superpowers like the heroes she's looked up to.",
      },
      {
        title: "She-Hulk: Attorney at Law",
        caption: "2022 ‧ Superhero",
        image:
          "https://lumiere-a.akamaihd.net/v1/images/p_disneyplusoriginals_she-hulkattorneyatlaw_ticketnumbe_538c8531.jpeg?region=0%2C0%2C540%2C810",
        links: "https://www.youtube.com/embed/gim2kprjL50",
        description:
          "Following Jennifer Walters as she acquires Hulk-like qualities after a blood transfusion.",
      },
      {
        title: "The Guardians of the Galaxy Holiday Special",
        caption: "2022 ‧ Superhero",
        image: "https://pbs.twimg.com/media/Eo6kwFLWEAIWm9w.jpg:large",
        links: "https://www.youtube.com/embed/oGNvoDYzPgQ",
        description:
          "The Guardians of the Galaxy Holiday Special is an upcoming American television special created, written, and directed by James Gunn for the streaming service Disney+, based on the Marvel Comics superhero team Guardians of the Galaxy.",
      },
      {
        title: "The Marvels",
        caption: "2023 ‧ Sci-fi/Adventure",
        image:
          "https://encrypted-tbn2.gstatic.com/images?q=tbn:ANd9GcS5hOWdrTmmix9Hilx7p17xwCZDpK3JQAh24Tr8xsfiyf3VkS2M",
        links: "https://www.youtube.com/embed/P7sutku3-VA",
        description:
          "The Marvels is an upcoming American superhero film based on Marvel Comics featuring the characters Carol Danvers / Captain Marvel, Kamala Khan / Ms. Marvel, and Monica Rambeau.",
      },
      {
        title: "Guardians of the Galaxy Vol. 3",
        caption: "2023 ‧ Sci-fi/Adventure",
        image: "https://droidjournal.com/wp-content/uploads/2020/06/1-9.jpg",
        links: "https://www.youtube.com/embed/sP_DoDcniAY",
        description:
          "Guardians of the Galaxy Vol. 3 is an upcoming American superhero film based on the Marvel Comics superhero team Guardians of the Galaxy, produced by Marvel Studios and distributed by Walt Disney Studios Motion Pictures.",
      },
      {
        title: "Ant-Man and the Wasp: Quantumania",
        caption: "late 2023 and 2024",
        image:
          "https://i.pinimg.com/550x/5f/de/69/5fde6991e32c118be4c6fee80e61da5d.jpg",
        links: "https://www.youtube.com/embed/4SPDFaZde_4",
        description:
          "Ant-Man and the Wasp: Quantumania is an upcoming American superhero film based on Marvel Comics featuring the characters Scott Lang / Ant-Man and",
      },
      {
        title: "Blade",
        caption: "late 2023 and 2024",
        image:
          "https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcRVRILgp0FNVrSheDvCy_QUzOWxMIRa3rxNrTONU7IZ169AbaOJ",
        links: "https://www.youtube.com/embed/z8DeiU7lpLY",
        description:
          "The heroic vampire hunter will be joining the Marvel Cinematic Universe.",
      },
      {
        title: "Captain America 4",
        caption: "late 2023 and 2024",
        image: "https://posterspy.com/wp-content/uploads/2021/09/03-scaled.jpg",
        links: "https://www.youtube.com/embed/L4DZ-L9SwRY",
        description:
          "There are currently several unannounced Marvel movies set to be released by Disney in late 2023 and 2024, which now looks like including Captain America 4 along with titles that could possibly include the introduction of Blade and the Fantastic Four as well as sequels for Eternals and Shang-Chi",
      },
      {
        title: "Deadpool 3",
        caption: "late 2023 and 2024",
        image:
          "https://theglobalcoverage.com/wp-content/uploads/2020/06/373c38a1d8a5eb3de6e18d4177a4d8ce-696x994.jpg",
        links: "https://www.youtube.com/embed/BAQuDRpq2Ks",
        description:
          "Deadpool 3 will be a proud member of the MCU when it releases, and Feige confirmed that the script was being worked on earlier this year. Filming isn't set to start until 2022 at the earliest though, with Ryan Reynolds' busy schedule and the multitude of Marvel project currently in development being the culprit.",
      },
      {
        title: "Spider-Man 4",
        caption: "late 2024 and 2025",
        image:
          "https://i.pinimg.com/originals/11/b0/3d/11b03d2546e9a7beee496baf97bf378a.jpg",
        links: "https://www.youtube.com/embed/mc5dVcz52WI",
        description:
          "Seems so! According to a New York Times interview with longtime Spider-Man producers Kevin Feige and Amy Pascal, a fourth film is in the works.",
      },
      {
        title: "Fantastic Four",
        caption: "late 2022, 2023 and 2024",
        image:
          "https://www.cnet.com/a/img/resize/6608e24442d64895f5927321876961797c7cfda0/2021/05/03/151e1f11-7441-4899-b96b-8ae82e8daf95/fantastic-four.png?auto=webp&fit=crop&height=488&width=868",
        links: "https://www.youtube.com/embed/BMd8uPnqq0Y",
        description:
          "We've had a glimpse at one member of the group, but it probably won't be clobberin' time until 2023 or 2024 -- and director Jon Watts has left the movie.",
      },
      {
        title: "Shang-Chi #2",
        caption: "2024",
        image: "https://i.ytimg.com/vi/c2YnpxDJw_E/maxresdefault.jpg",
        links: "https://www.youtube.com/embed/jDZovFAO7ec",
        description:
          "There is no news of the release of the sequel of the movie Shang Chi 2 and The Legend of The Ten Rings as the movie's filming has not begun yet we cannot expect an early release of the film. According to the authorities, the shooting will start in late 2022, so we can estimate the Shang Chi 2 release sometime in 2024.",
      },
      {
        title: "Agatha: House of Harkness",
        caption: "TV series",
        image:
          "https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/11fae382-e99a-475a-9e3c-314aea101da4/deui6fq-3b25fb56-8df1-4ded-b9d3-f4283e613062.jpg/v1/fill/w_1280,h_1784,q_75,strp/agatha__house_of_harkness_poster_by_shathit_deui6fq-fullview.jpg?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7ImhlaWdodCI6Ijw9MTc4NCIsInBhdGgiOiJcL2ZcLzExZmFlMzgyLWU5OWEtNDc1YS05ZTNjLTMxNGFlYTEwMWRhNFwvZGV1aTZmcS0zYjI1ZmI1Ni04ZGYxLTRkZWQtYjlkMy1mNDI4M2U2MTMwNjIuanBnIiwid2lkdGgiOiI8PTEyODAifV1dLCJhdWQiOlsidXJuOnNlcnZpY2U6aW1hZ2Uub3BlcmF0aW9ucyJdfQ.pi_kYzZlL47sRL_0gCSCj5bwX8paAYdfEAkC6laXETo",
        links: "https://www.youtube.com/embed/nMXCTMN3ZgU",
        description:
          "Agatha: House of Harkness is an upcoming American web television series, based on the Marvel Comics supervillain of the same name. The series is a spin-off of WandaVision. It is the twenty-sixth television series in the Marvel Cinematic Universe, and an installment of Phase Four.",
      },
      {
        title: "Black Panther: Tales of Wakanda",
        caption: "Book",
        image: "https://images.penguinrandomhouse.com/cover/9781789095678",
        links: "https://www.youtube.com/embed/0KmUlFdoafo",
        description:
          "A ground-breaking anthology celebrating Marvel's beloved Black Panther and his home of Wakanda. Eighteen short stories penned by an all-star cast of authors such as Sheree Renée Thomas and Nikki Giovanni. T'Challa faces the gods of his parents. Vampires stalk Shuri and a Dora Milaje in voodoo-laced New Orleans.",
      },
      {
        title: "Ironheart",
        caption: "Fictional superhero",
        image:
          "https://m.media-amazon.com/images/M/MV5BMGZlNzY0YjQtZTY2ZC00ZjI0LTg0NDAtODNhNjM5YzM4OTdjXkEyXkFqcGdeQXVyNTE1NjY5Mg@@._V1_.jpg",
        links: "https://www.youtube.com/embed/Br7SjdRmXDI",
        description:
          "Ironheart is a fictional superhero appearing in American comic books published by Marvel Comics. The character was created in 2016 by writers Brian Michael Bendis, and artist Mike Deodato, and later redesigned by Eve Ewing and Kevin Libranda",
      },
      {
        title: "Echo",
        caption: "Comic book character",
        image: "https://cinebuzz.uol.com.br/media/uploads/echo-marvel.jpg",
        links: "https://www.youtube.com/embed/IAZG9pshG4c",
        description:
          "Echo is a superheroine character appearing in American comic books published by Marvel Comics. The adoptive daughter of the Kingpin, the character has been depicted as a supporting character of Daredevil.",
      },
      {
        title: "I Am Groot",
        caption: "Animated series",
        image:
          "https://upload.wikimedia.org/wikipedia/en/f/f7/I_Am_Groot_logo.jpeg",
        links: "https://www.youtube.com/embed/ARPK1oPfa5g",
        description:
          "I Am Groot is an upcoming American animated television series created by Ryan Little for the streaming service Disney+, based on the Marvel Comics character Groot. It features characters from the Marvel Cinematic Universe.",
      },
      {
        title: "Armor Wars",
        caption: "TV series",
        image:
          "https://upload.wikimedia.org/wikipedia/commons/thumb/1/13/Armor_Wars_Logo.jpg/800px-Armor_Wars_Logo.jpg",
        links: "https://www.youtube.com/embed/6tqkB7AzdOc",
        description:
          "Armor Wars is an upcoming American web television series, based on the Marvel Comics storyline of the same name. The series is a sequel to Avengers: Endgame. It is the twenty-fourth television series in the Marvel Cinematic Universe, and an installment of Phase Four.",
      },
      {
        title: "Secret Invasion",
        caption: "Television miniseries",
        image:
          "https://lumiere-a.akamaihd.net/v1/images/p_disneyplusoriginals_secretinvasion_v1_3506_d5a94c5d.jpeg",
        links: "https://www.youtube.com/embed/aI3SFY65hDc",
        description:
          "Secret Invasion is an upcoming American television miniseries created by Kyle Bradstreet for the streaming service Disney+, based on the Marvel Comics storyline of the same name.",
      },
      {
        title: "Marvel Zombies",
        caption: "December 2005 – April 2006 In Comics",
        image:
          "https://upload.wikimedia.org/wikipedia/en/0/0d/Marvel_Zombies_hardcover.jpg",
        links: "https://www.youtube.com/embed/js5q4kfC9lA",
        description:
          "Marvel Zombies is a five-issue limited series published from December 2005 to April 2006 by Marvel Comics. The series was written by Robert Kirkman with art by Sean Phillips and covers by Arthur Suydam. It was the first series in the Marvel Zombies series of related stories.",
      },
      {
        title: "Spider-Man: Freshman Year",
        caption: "None",
        image:
          "https://terrigen-cdn-dev.marvel.com/content/prod/1x/spidermanfreshmanyear_card.jpg",
        links: "https://www.youtube.com/embed/LoyvFP94gN8",
        description:
          "Spider-Man: Freshman Year is an upcoming animated American web television series, based on the Marvel Comics superhero of the same name. The series is a prequel to Captain America: Civil War and Spider-Man: Homecoming. It is the twenty-seventh television series as well as the third animated series in the Marvel Cinematic Universe, and an installment of Phase Four. The series is produced by Marvel Studios and will be released on Disney.",
      },
      {
        title: "What if...? season 2",
        caption: "None",
        image:
          "https://m.media-amazon.com/images/M/MV5BN2I1NGViZTEtMDc1MC00YTRjLWIwMjItYzcxN2I2NWViMjQ4XkEyXkFqcGdeQXVyNTE1NjY5Mg@@._V1_.jpg",
        links: "https://www.youtube.com/embed/GrCNSiQiRRI",
        description:
          "The Second Season of What If...? was announced in December 2019. It is scheduled to premiere on Disney+ in 2022 and will consist of nine episodes.",
      },
    ]);

    const goMarvel = (title, caption, links, description) => {
      upcomingList.value.title = title;
      upcomingList.value.caption = caption;
      upcomingList.value.links = links;
      upcomingList.value.description = description;
      marvelView.value = true;
      console.log("1st", title);
      console.log("2nd", caption);
      console.log("3rd", links);
    };

    return {
      upcomingList,
      goMarvel,
      marvelView,
    };
  },
  // methods: {
  //   marvelViews(title, caption, link) {
  //     this.marvelView = true;
  //     this.titles = title;
  //     this.captions = caption;
  //     this.links = link;
  //   },
  // },
});
</script>
