<template>
  <div>
    <h1>Resume</h1>

    <div class="paragraph">
      I'm a Belgian developer with a background in game development and a
      passion for <strong>low-level systems</strong>. I especially enjoy
      <strong>gameplay AI</strong>, like
      <strong>behaviors and pathfinding</strong>, and
      <strong>building tools</strong>, both in engine and outside of it. At
      Myron Games I worked on <strong>Underworld Overseer</strong>, released on
      Steam, and I'm now building
      <strong>production software in Python at Quatra</strong>.
      <br />
      <br />I'm <strong>open to remote roles</strong> in game, tool or embedded
      development. Feel free to
      <router-link to="/contact">contact me</router-link>.
      <br />

      <div style="margin-top: 20px; margin-bottom: 20px">
        <a class="download-link" href="d/Aaron_Frans-Resume.pdf" target="_blank"
          ><i class="fa fa-download fa-lg fa-fw"></i> Download as PDF</a
        >
        <a class="download-link" href="d/Aaron_Frans-CV.pdf" target="_blank"
          ><i class="fa fa-download fa-lg fa-fw"></i> Downloaden als PDF</a
        >
        <div style="clear: both"></div>
      </div>
    </div>
    <div class="photo">
      <img :src="`/img/resume-photo.png`" alt="Photo of Aaron" />
    </div>

    <div style="clear: both"></div>

    <div class="full-content">
      <h2>Work experience</h2>

      <h3>Junior Odoo Software Developer</h3>
      <h4>Quatra | Feb 2025 - Present</h4>
      <ul>
        <li>
          <strong>Develop and maintain custom Odoo 18 modules in Python</strong>
        </li>
        <li><strong>Work on the internal Android app for the drivers</strong></li>
        <li>
          <strong>Work with Git pull requests, code reviews and tests</strong>
        </li>
      </ul>

      <h3>Junior Game Developer (Internship)</h3>
      <h4>Myron Games | Feb 2024 - Jul 2024</h4>
      <ul>
        <li>
          <strong>Built creature AI, a new spell and traps in Unity (C#)</strong>
        </li>
        <li>
          <strong>Stayed on after the internship; game released on Steam</strong>
        </li>
      </ul>

      <h3>Full-Stack Developer (Internship)</h3>
      <h4>Innovatus | Feb 2021 - Jun 2021</h4>
      <ul>
        <li>
          <strong
            >Built the front and back end of an Angular jobs admin site</strong
          >
        </li>
        <li><strong>Worked in a team with weekly Scrum meetings</strong></li>
      </ul>

      <h2>Educational History</h2>

      <h3>Bachelor's Degree - Howest, Belgium</h3>
      <h4>Digital Arts & Entertainment | Sep 2021 - Jul 2024</h4>
      <ul>
        <li>
          <strong>Game programming in C++ and C#, engines and gameplay AI</strong>
        </li>
        <li>
          <strong>Research project: code-injected aimbot in C++</strong>
        </li>
      </ul>

      <h3>Associate Degree - HoGent, Belgium</h3>
      <h4>Computer Programming | Oct 2019 - Jun 2021</h4>
      <ul>
        <li>
          <strong>Full-stack development for Android, web and Windows apps</strong>
        </li>
      </ul>

      <h2>Skills</h2>

      <div v-for="group in skillGroups" :key="group.name" class="skill-group">
        <h3>{{ group.name }}</h3>
        <ul class="tags">
          <li v-for="skill in group.skills" :key="skill" class="tag">
            {{ skill }}
          </li>
        </ul>
      </div>
      <div style="clear: both" />
      <h2>Special Diplomas</h2>
      <div>Finished the Oracle Database course. (2020)</div>
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent } from "vue";

export default defineComponent({
  name: "Resume",
  data() {
    return {
      skillGroups: [
        {
          name: "Languages",
          skills: ["C", "C++", "C#", "Python", "JavaScript", "SQL"],
        },
        {
          name: "Engines & frameworks",
          skills: ["Unity", "Odoo", "Angular", "SDL2"],
        },
        {
          name: "Tools",
          skills: [
            "Git",
            "CMake",
            "Visual Studio",
            "VS Code",
            "PyCharm",
            "Android Studio",
          ],
        },
        {
          name: "Spoken",
          skills: ["English (fluent)", "Dutch (native)"],
        },
      ],
    };
  },
});
</script>

<style scoped>
h2 {
  font-weight: 100;
  font-size: 2em;
  margin: 0px;
  padding: 0px;
  padding-top: 50px;
}
h3 {
  font-weight: 100;
  font-size: 1.6em;
  margin: 0px;
  padding: 0px;
  padding-top: 30px;
}
h4 {
  font-weight: 100;
  font-size: 1.3em;
  margin: 0px;
  padding: 0px;
  padding-top: 15px;
  font-style: italic;
}

.paragraph {
  max-width: 700px;
}

.download-link {
  float: left;
  margin-right: 50px;
}

.full-content div {
  max-width: 800px;
}

.skill-group h3 {
  font-size: 1.3em;
  padding-top: 20px;
  padding-bottom: 10px;
}

.tags {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.tag {
  padding: 4px 12px;
  border: 1px solid rgba(255, 255, 255, 0.35);
  border-radius: 14px;
  white-space: nowrap;
}

.photo img {
  height: 300px;
  width: 300px;
}

.tech-stack {
  font-style: italic;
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
    padding: 30px;
    padding-left: 80px;
  }

}
</style>
