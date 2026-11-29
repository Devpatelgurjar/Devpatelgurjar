name: Profile 3D + Snake

on:
  schedule:
    - cron: "0 18 * * *"   # daily
  workflow_dispatch:        # allows manual run

permissions:
  contents: write

jobs:
  profile-3d:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: yoshi389111/github-profile-3d-contrib@0.7.1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          USERNAME: ${{ github.repository_owner }}
      - name: Commit generated files
        run: |<h1 align="center">Hi 👋, I'm Dev Gurjar</h1>
<h3 align="center">Software Developer | Tech Enthusiast</h3>

<img align="right" alt="Coding" width="300" src="https://media.giphy.com/media/qgQUggAC3Pfv687qPC/giphy.gif">

- 🔥 I specialize in **React.js, JavaScript, Node.js, Express.js**
- 🔭 I’m working across **Frontend | Backend | Full-Stack **
- 💬 Ask me about: **Web Dev*
- 📫 Reach me at: **devpatelgurjar1@gmail.com**
- 🎮 Hobbies: Tech, Writing, Anime

---

### 🚀 Languages and Tools:

<p align="left">
<!--   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="40"/> -->
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" width="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" width="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/express/express-original.svg" width="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mongodb/mongodb-original.svg" width="40"/>
<!--   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" width="40"/> -->
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" width="40"/>
</p>

---

### 📫 Connect with me:

<p align="left">
  <a href="https://twitter.com/DevGurjar677025" target="_blank">
    <img src="https://img.icons8.com/fluency/48/twitter.png" alt="Twitter" width="40" height="40"/>
  </a>
  <a href="[https://linkedin.com/in/yourprofile](https://www.linkedin.com/in/dev-gurjar-b82bb925b?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=android_app)" target="_blank">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linkedin/linkedin-original.svg" alt="LinkedIn" width="40" height="40"/>
  </a>
</p>

          git config user.name "github-actions"
          git config user.email "github-actions@github.com"
          git add -A .
          git commit -m "chore: update 3D contribution graph" || exit 0
          git push

  snake:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-snake.svg
            dist/github-snake-dark.svg?palette=github-dark
      - uses: crazy-max/ghaction-github-pages@v3.1.0
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
