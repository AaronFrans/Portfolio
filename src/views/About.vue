<template>
  <div style="margin-bottom: 80px">
    <h1>Hi There!</h1>

    <div class="paragraph">
      <div>
        I'm <strong>Aaron Frans</strong>, a developer from Belgium who got into
        programming through games.
      </div>

      <div style="margin-top: 20px">
        What I enjoy most is figuring out how things work under the hood: making
        game characters behave in believable ways, building tools that save
        other developers time, and lately writing a
        <strong>Game Boy emulator</strong> to learn how old hardware works. You
        can find these and more on my
        <router-link to="/">projects page</router-link>.
      </div>

      <div style="margin-top: 40px">
        Want to work together or just talk about games? Reach me at
        <a href="mailto:aaronfrans@hotmail.com">aaronfrans@hotmail.com</a> or
        <router-link to="/contact">through here</router-link>.
      </div>
    </div>

    <div class="photo">
      <img :src="`/img/avatar.png`" alt="Avatar of Aaron Frans" />
    </div>

    <div style="clear: both"></div>
  </div>
</template>

<style scoped>
.paragraph {
  max-width: 700px;
  margin-bottom: 20px;
}

.photo {
  margin-top: 50px;
  text-align: center;
}

@media only screen and (min-width: 620px) {
  .paragraph {
    float: left;
  }

  .photo {
    float: left;
    padding: 10px;
    padding-left: 80px;
  }
}
</style>
