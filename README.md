<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 300" width="900" height="300" xmlns:c2pa="http://c2pa.org/manifest">
  <defs>
    <radialGradient id="bg" cx="50%" cy="50%" r="75%">
      <stop offset="0%" stop-color="#06263a"/>
      <stop offset="100%" stop-color="#020b14"/>
    </radialGradient>
    <pattern id="grid" width="30" height="30" patternUnits="userSpaceOnUse">
      <path d="M30 0H0V30" fill="none" stroke="#00e5ff" stroke-opacity="0.08" stroke-width="1"/>
    </pattern>
    <filter id="glow" x="-50%" y="-50%" width="200%" height="200%">
      <feGaussianBlur stdDeviation="3" result="b"/>
      <feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
  </defs>

  <rect width="900" height="300" fill="url(#bg)"/>
  <rect width="900" height="300" fill="url(#grid)"/>

  <!-- scan line -->
  <rect x="0" y="0" width="900" height="2" fill="#00e5ff" opacity="0.35">
    <animate attributeName="y" from="0" to="300" dur="4s" repeatCount="indefinite"/>
  </rect>

  <!-- corner brackets -->
  <g stroke="#00e5ff" stroke-width="2" fill="none" filter="url(#glow)">
    <path d="M15 45V15H45"/><path d="M855 15H885V45"/>
    <path d="M15 255V285H45"/><path d="M885 255V285H855"/>
  </g>

  <!-- HUD rings (left) -->
  <g transform="translate(130 150)" filter="url(#glow)" fill="none" stroke="#00e5ff">
    <circle r="90" stroke-opacity="0.25" stroke-width="1"/>
    <circle r="75" stroke-width="3" stroke-dasharray="40 14 8 14" >
      <animateTransform attributeName="transform" type="rotate" from="0" to="360" dur="14s" repeatCount="indefinite"/>
    </circle>
    <circle r="58" stroke-width="2" stroke-dasharray="4 8">
      <animateTransform attributeName="transform" type="rotate" from="360" to="0" dur="9s" repeatCount="indefinite"/>
    </circle>
    <circle r="40" stroke-width="4" stroke-dasharray="25 10">
      <animateTransform attributeName="transform" type="rotate" from="0" to="360" dur="6s" repeatCount="indefinite"/>
    </circle>
    <circle r="22" fill="#00e5ff" fill-opacity="0.15">
      <animate attributeName="fill-opacity" values="0.1;0.45;0.1" dur="2.5s" repeatCount="indefinite"/>
    </circle>
    <circle r="8" fill="#e0fbff" stroke="none">
      <animate attributeName="r" values="7;10;7" dur="2.5s" repeatCount="indefinite"/>
    </circle>
  </g>

  <!-- title -->
  <g font-family="'Courier New', monospace" filter="url(#glow)">
    <text x="270" y="105" fill="#7df3ff" font-size="13" letter-spacing="4">// INITIALIZING PROFILE ...</text>
    <text x="270" y="150" fill="#00e5ff" font-size="36" font-weight="bold" letter-spacing="2">GIRIDHARI PRAKASH D K</text>
    <text x="270" y="185" fill="#bff7ff" font-size="16" letter-spacing="3">UI/UX DESIGNER  •  CLOUD COMPUTING</text>
    <text x="270" y="225" fill="#00e5ff" font-size="13" letter-spacing="3">
      STATUS: ONLINE
      <animate attributeName="opacity" values="1;0.35;1" dur="1.6s" repeatCount="indefinite"/>
    </text>
  </g>

  <!-- side readouts -->
  <g font-family="'Courier New', monospace" font-size="11" fill="#7df3ff" fill-opacity="0.8">
    <text x="760" y="60">HACKATHONS ... 10+</text>
    <text x="760" y="78">CERTS ......... 10+</text>
    <text x="760" y="96">PROJECTS ...... 10</text>
    <text x="760" y="114">LOCATION ...... IN</text>
  </g>
  <g fill="#00e5ff">
    <rect x="760" y="250" width="100" height="6" fill-opacity="0.2"/>
    <rect x="760" y="250" width="0" height="6">
      <animate attributeName="width" values="0;100;100;0" keyTimes="0;0.5;0.9;1" dur="5s" repeatCount="indefinite"/>
    </rect>
  </g>
<metadata><c2pa:manifest>AAAWgmp1bWIAAAAeanVtZGMycGEAEQAQgAAAqgA4m3EDYzJwYQAAABZcanVtYgAAAEdqdW1kYzJtYQARABCAAACqADibcQN1cm46YzJwYTo4Yjg4ZjgyMi1lNWJiLTQ5Y2UtODgyYi00N2M1Y2M1NTExY2MAAAADl2p1bWIAAAApanVtZGMyYXMAEQAQgAAAqgA4m3EDYzJwYS5hc3NlcnRpb25zAAAAALxqdW1iAAAARGp1bWRjYm9yABEAEIAAAKoAOJtxE2MycGEuaW5ncmVkaWVudC52MwAAAAAYYzJzaH4ADZFzoQgYCpccONqGuDAAAABwY2JvcqNpZGM6Zm9ybWF0bWltYWdlL3N2Zyt4bWxqaW5zdGFuY2VJRHgseG1wOmlpZDoxMzE4ZWFlYi1mYjhlLTRiNjAtOGFhNy1kMTY3YzhjMTQxMjFscmVsYXRpb25zaGlwaHBhcmVudE9mAAAB4mp1bWIAAABBanVtZGNib3IAEQAQgAAAqgA4m3ETYzJwYS5hY3Rpb25zLnYyAAAAABhjMnNouzuYAN1e36NGWsKQ4VxsGgAAAZljYm9yomdhY3Rpb25zgqJmYWN0aW9ua2MycGEub3BlbmVkanBhcmFtZXRlcnOha2luZ3JlZGllbnRzgaJjdXJseC1zZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmluZ3JlZGllbnQudjNkaGFzaFggwTyIsowl38qHuhE/zge97H10oRebEzo+cu0N5ZsZvvekZmFjdGlvbngdY29tLmFudGhyb3BpYy5jbGF1ZGUucHJvdmlkZWRqcGFyYW1ldGVyc6F4H2NvbS5hbnRocm9waWMub3JpZ2luLWNvbmZpZGVuY2VndW5rbm93bmtkZXNjcmlwdGlvbnhmQ2xhdWRlIHByb3ZpZGVkIHRoaXMgZmlsZSBhdCB0aGUgcmVxdWVzdCBvZiBhIHVzZXIgYW5kIG1heSBoYXZlIGNyZWF0ZWQgb3IgbW9kaWZpZWQgdGhlIGZpbGUgY29udGVudHMubXNvZnR3YXJlQWdlbnShZG5hbWVmQ2xhdWRlcmFsbEFjdGlvbnNJbmNsdWRlZPUAAADIanVtYgAAAEBqdW1kY2JvcgARABCAAACqADibcRNjMnBhLmhhc2guZGF0YQAAAAAYYzJzaPW/W2Z7KrrK1hDvdJe7nvAAAACAY2JvcqVjYWxnZnNoYTI1NmNwYWRMAAAAAAAAAAAAAAAAZGhhc2hYIM4BhfXgNEpIJNWSj7i77RrMZve6Hzyb7N+njaNcAu4cZG5hbWVuanVtYmYgbWFuaWZlc3RqZXhjbHVzaW9uc4GiZXN0YXJ0GQ4YZmxlbmd0aBkeBAAAAj5qdW1iAAAAJ2p1bWRjMmNsABEAEIAAAKoAOJtxA2MycGEuY2xhaW0udjIAAAACD2Nib3KlY2FsZ2ZzaGEyNTZpc2lnbmF0dXJleE1zZWxmI2p1bWJmPS9jMnBhL3VybjpjMnBhOjhiODhmODIyLWU1YmItNDljZS04ODJiLTQ3YzVjYzU1MTFjYy9jMnBhLnNpZ25hdHVyZWppbnN0YW5jZUlEeCx4bXA6aWlkOmRjOTFlY2U5LWU4YjAtNGZiMy1hZDliLWZlMmY5N2VlOTg3ZnJjcmVhdGVkX2Fzc2VydGlvbnODomN1cmx4LXNlbGYjanVtYmY9YzJwYS5hc3NlcnRpb25zL2MycGEuaW5ncmVkaWVudC52M2RoYXNoWCDBPIiyjCXfyoe6ET/OB73sfXShF5sTOj5y7Q3lmxm+96JjdXJseCpzZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmFjdGlvbnMudjJkaGFzaFggR6jMrWfP98r2fx734DAj1FVVN0/yUPYbLHc13HXqPHyiY3VybHgpc2VsZiNqdW1iZj1jMnBhLmFzc2VydGlvbnMvYzJwYS5oYXNoLmRhdGFkaGFzaFggpoFq4+aulz7VLhtf3E3M5Ugz/pMg9d5AUBJC1dCvOH90Y2xhaW1fZ2VuZXJhdG9yX2luZm+jZG5hbWVvQW50aHJvcGljIEZpbGVzZ3ZlcnNpb25lMS4wLjBrc3BlY1ZlcnNpb25lMi40LjAAABA4anVtYgAAAChqdW1kYzJjcwARABCAAACqADibcQNjMnBhLnNpZ25hdHVyZQAAABAIY2JvctKEWQISogEmGCFZAgowggIGMIIBjaADAgECAhRA5aAK7sI50L64g/oGQgU9Z1UTADAKBggqhkjOPQQDAzBJMRcwFQYDVQQKEw5BbnRocm9waWMsIFBCQzEuMCwGA1UEAxMlQW50aHJvcGljIENvbnRlbnQgQ3JlZGVudGlhbHMgUm9vdCBDQTAeFw0yNjA4MDcxODQzNTZaFw0yODA4MDYxOTQzNTZaMEQxFzAVBgNVBAoTDkFudGhyb3BpYywgUEJDMSkwJwYDVQQDEyBBbnRocm9waWMgQ2xhdWRlIENvbnRlbnQgU2lnbmluZzBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABJh6CmvLUBgFFNU0vUKlOVtE6djd17L5SuwX0LemFisBM3dkd/3cyjxFA3Qo5S46fX0/ihY0VZ7mfb9KF703t5OjWDBWMA4GA1UdDwEB/wQEAwIHgDAVBgNVHSUEDjAMBgorBgEEAYPoXgIBMAwGA1UdEwEB/wQCMAAwHwYDVR0jBBgwFoAUzlHiBIFOZFsj+OPEz5o+nMHXXMIwCgYIKoZIzj0EAwMDZwAwZAIwMXMdFJ4BetLLVY7ORuE9noqbbAZOZn/aArXyTwFAZfKrPzxF2vPoJNf1+UCdg1XGAjBwX1zd9WGqYkqmL5SFqw1QySjr1zJfpJM9+1rdDwSPLMOPOjKuiXjoU/pUUeG9RwmhY3BhZFkNngAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAPZYQPQ9dUljyJWCLsnJ+tShlk56636kxPZiwt6sQsSxjdnrBWim3ZH/bEwJC5k7qnkpkSuKlrreVIuhV30anF4a1qk=</c2pa:manifest></metadata></svg>
<div align="center">

<img src="assets/jarvis-header.svg" alt="Giridhari Prakash D K - HUD header" width="100%" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1000&color=00E5FF&center=true&vCenter=true&width=700&lines=%3E+Booting+portfolio+systems...;%3E+Loading+UI%2FUX+modules...;%3E+Connecting+to+cloud...;%3E+Welcome%2C+I%27m+Giridhari+Prakash+D+K" alt="Typing SVG" />
</a>

![Views](https://komarev.com/ghpvc/?username=giridhariprakashdk25bit019-sys&label=SYSTEM%20ACCESSES&color=00e5ff&style=for-the-badge&labelColor=020b14)
![Location](https://img.shields.io/badge/LOCATION-COIMBATORE%2C%20TN-00e5ff?style=for-the-badge&labelColor=020b14)

</div>

---

## `> SYSTEM_PROFILE`

```yaml
user:        Giridhari Prakash D K
designation: UI/UX Designer | Cloud Computing
education:   B.Sc. Information Technology @ Sri Krishna Arts and Science College
focus:       Wireframing, Prototyping, Responsive Design, User-friendly Digital Experiences
achievements: 10+ Hackathon Wins
learning:    German
traits:      Quick learner, problem solver, team player
mission:     Grow as a UI/UX Designer
status:      ONLINE
```

---

## `> EXPERIENCE_LOG`

| Role | Organization |
|------|--------------|
| 🌿 Intern | DSK Sustainability Tech LLP |
| 🏆 Hackathon Winner – *Cranial Remission* | AWS |
| 👥 Member | Google Developers Group, Sri Krishna Arts and Science College |

---

## `> INSTALLED_MODULES`

**🎨 Design**

![Figma](https://img.shields.io/badge/Figma-020b14?style=for-the-badge&logo=figma&logoColor=00e5ff)
![Canva](https://img.shields.io/badge/Canva-020b14?style=for-the-badge&logo=canva&logoColor=00e5ff)
![Photoshop](https://img.shields.io/badge/Photoshop-020b14?style=for-the-badge&logo=adobephotoshop&logoColor=00e5ff)
![UI](https://img.shields.io/badge/UI%20Design-020b14?style=for-the-badge&labelColor=020b14&color=00e5ff)
![UX](https://img.shields.io/badge/UX%20Design-020b14?style=for-the-badge&labelColor=020b14&color=00e5ff)
![Web Design](https://img.shields.io/badge/Web%20Design-020b14?style=for-the-badge&labelColor=020b14&color=00e5ff)

**💻 Frontend & Languages**

![React](https://img.shields.io/badge/React.js-020b14?style=for-the-badge&logo=react&logoColor=00e5ff)
![Tailwind](https://img.shields.io/badge/Tailwind-020b14?style=for-the-badge&logo=tailwindcss&logoColor=00e5ff)
![HTML5](https://img.shields.io/badge/HTML5-020b14?style=for-the-badge&logo=html5&logoColor=00e5ff)
![C++](https://img.shields.io/badge/C++-020b14?style=for-the-badge&logo=cplusplus&logoColor=00e5ff)
![Java](https://img.shields.io/badge/Java%20(Beginner)-020b14?style=for-the-badge&logo=openjdk&logoColor=00e5ff)

**☁️ Cloud & Databases**

![Firebase](https://img.shields.io/badge/Firebase-020b14?style=for-the-badge&logo=firebase&logoColor=00e5ff)
![AWS](https://img.shields.io/badge/AWS-020b14?style=for-the-badge&logo=amazonaws&logoColor=00e5ff)
![Vercel](https://img.shields.io/badge/Vercel-020b14?style=for-the-badge&logo=vercel&logoColor=00e5ff)
![MongoDB](https://img.shields.io/badge/MongoDB-020b14?style=for-the-badge&logo=mongodb&logoColor=00e5ff)
![MySQL](https://img.shields.io/badge/MySQL-020b14?style=for-the-badge&logo=mysql&logoColor=00e5ff)

**🧰 Dev Tools & AI**

![GitHub](https://img.shields.io/badge/GitHub-020b14?style=for-the-badge&logo=github&logoColor=00e5ff)
![VS Code](https://img.shields.io/badge/VS%20Code-020b14?style=for-the-badge&logo=visualstudiocode&logoColor=00e5ff)
![Eclipse](https://img.shields.io/badge/Eclipse-020b14?style=for-the-badge&logo=eclipseide&logoColor=00e5ff)
![Cursor](https://img.shields.io/badge/Cursor-020b14?style=for-the-badge&logo=cursor&logoColor=00e5ff)
![Claude](https://img.shields.io/badge/Claude-020b14?style=for-the-badge&logo=anthropic&logoColor=00e5ff)
![Gemini](https://img.shields.io/badge/Gemini-020b14?style=for-the-badge&logo=googlegemini&logoColor=00e5ff)
![OpenAI](https://img.shields.io/badge/OpenAI-020b14?style=for-the-badge&logo=openai&logoColor=00e5ff)

---

## `> ACTIVE_PROJECTS`

| Project | Description |
|---------|-------------|
| 🍔 **FoodZee – Online Food Ordering App** | All-in-one delivery app: Food, Dine-in, Intercity, Genie and Mart |
| 🛵 **FoodZee Console – Deliver Web App** | Web app for delivery partners to manage assigned orders |
| 🚨 **RedZone – Disaster Management App** | Emergency alerts and safety features |
| 🌍 **Sustain IQ** | AI-powered smart energy management and sustainability platform |
| 🧠 **AUREXIA – Mental Health Wellness** | Complete UI/UX for an AI-powered mental wellness app |
| 🛡️ **Suraksha – Women Safety App** | AI-powered app for instant emergency support |
| 📚 **SkilledIn** | AI-powered learning and career guidance |
| 🤖 **Nexora AI** | AI-powered platform bringing useful digital tools together |
| 🌏 **BhoomiRakshak** | Smart disaster management and emergency response platform |
| 🚀 **VyomX** | Space-tech platform inspired by ISRO and rocket technology |

---

## `> ACADEMIC_RECORDS`

- 🏫 **B.Sc. Information Technology** – Sri Krishna Arts and Science College (Sem 1: 7.8 | Sem 2: 7.7)
- 📘 **12th** – Nirmala Matha Convent Matric. Hr. Sec. School – 530/600
- 📗 **10th** – Nirmala Matha Convent Matric. Hr. Sec. School – 337/500

---

## `> CERTIFICATIONS`

<details>
<summary><b>Access certification database 🔓</b></summary>
<br/>

- ✅ Google UX Design
- ✅ Google AI Essentials
- ✅ Google AI
- ✅ UI/UX Design
- ✅ AI Foundations for Everyone
- ✅ IIT Bombay – CPP Training in C++
- ✅ IIT Bombay – CPP Training in Java
- ✅ Training in C++, Java & HTML
- ✅ MongoDB Skillathon Courses
- ✅ Full Stack Development
- 🏆 10+ Hackathon Winner

</details>

**🌐 Languages:** English · Tamil · Telugu · German *(learning)*

---

## `> GITHUB_ANALYTICS`

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=giridhariprakashdk25bit019-sys&show_icons=true&hide_border=true&bg_color=020b14&title_color=00e5ff&icon_color=00e5ff&text_color=bff7ff" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=giridhariprakashdk25bit019-sys&layout=compact&hide_border=true&bg_color=020b14&title_color=00e5ff&text_color=bff7ff" />

<br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=giridhariprakashdk25bit019-sys&hide_border=true&background=020b14&ring=00e5ff&fire=00e5ff&currStreakNum=00e5ff&currStreakLabel=00e5ff&sideNums=bff7ff&sideLabels=7df3ff&dates=7df3ff" />

</div>

---

## `> OPEN_COMMS_CHANNEL`

<div align="center">

<a href="https://www.linkedin.com/in/giridhariprakash-d-k-8679b1391"><img src="https://img.shields.io/badge/LinkedIn-020b14?style=for-the-badge&logo=linkedin&logoColor=00e5ff" /></a>
<a href="mailto:giridhariprakash12@gmail.com"><img src="https://img.shields.io/badge/Email-020b14?style=for-the-badge&logo=gmail&logoColor=00e5ff" /></a>
<a href="https://github.com/giridhariprakashdk25bit019-sys"><img src="https://img.shields.io/badge/GitHub-020b14?style=for-the-badge&logo=github&logoColor=00e5ff" /></a>

<br/><br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=14&color=7DF3FF&center=true&width=500&lines=%3E+All+systems+operational.;%3E+Ready+for+collaboration." />

</div>
